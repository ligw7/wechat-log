# Webhook 功能详细文档

<cite>
**本文档中引用的文件**
- [internal/chatlog/conf/webhook.go](file://internal/chatlog/conf/webhook.go)
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go)
- [internal/chatlog/conf/tui.go](file://internal/chatlog/conf/tui.go)
- [internal/chatlog/conf/conf.go](file://internal/chatlog/conf/conf.go)
- [internal/chatlog/database/service.go](file://internal/chatlog/database/service.go)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [功能概述](#功能概述)
3. [配置方式](#配置方式)
4. [配置文件结构](#配置文件结构)
5. [核心组件分析](#核心组件分析)
6. [消息推送机制](#消息推送机制)
7. [HTTP回调请求示例](#http回调请求示例)
8. [延迟特性说明](#延迟特性说明)
9. [测试指南](#测试指南)
10. [故障排除](#故障排除)

## 简介

Webhook功能是Chatlog系统的重要特性之一，它允许用户在收到新消息时自动触发HTTP POST请求，将消息数据推送到用户配置的外部URL。该功能特别适用于自动化工作流、消息监控和实时通知场景。

## 功能概述

Webhook功能的核心作用是在开启自动解密功能的前提下，当系统检测到新的聊天消息时，自动将这些消息数据通过HTTP POST请求发送到用户指定的目标URL。这种设计使得用户能够轻松地将微信消息数据集成到其他应用程序和服务中。

### 主要特性

- **自动触发**：基于文件系统监控，实时检测新消息
- **灵活过滤**：支持按对话对象、发送者和关键词进行消息过滤
- **异步处理**：采用异步队列机制，确保不影响主流程性能
- **延迟控制**：可配置的消息处理延迟，避免过于频繁的请求
- **多目标支持**：支持多个不同的Webhook目标

## 配置方式

Webhook功能支持两种主要的配置方式：通过TUI界面配置和通过环境变量配置。

### TUI模式配置

在TUI（文本用户界面）模式下，Webhook配置存储在`$HOME/.chatlog/chatlog.json`配置文件中。

**Windows用户路径**：`%USERPROFILE%\.chatlog\chatlog.json`

#### 配置示例

```json
{
  "history": [],
  "last_account": "wxuser_x",
  "webhook": {
    "host": "localhost:5030",
    "items": [
      {
        "url": "http://localhost:8080/webhook",
        "talker": "wxid_123",
        "sender": "",
        "keyword": ""
      }
    ]
  }
}
```

### 环境变量配置

在server模式下，可以通过以下两种方式设置Webhook配置：

#### 方案一：完整JSON格式

```bash
CHATLOG_WEBHOOK='{"host":"localhost:5030","items":[{"url":"http://localhost:8080/proxy","talker":"wxid_123","sender":"","keyword":""}]}'
```

#### 方案二：分拆格式

```bash
CHATLOG_WEBHOOK_HOST="localhost:5030"
CHATLOG_WEBHOOK_ITEMS='[{"url":"http://localhost:8080/proxy","talker":"wxid_123","sender":"","keyword":""}]'
```

**段落来源**
- [README.md](file://README.md#L213-L252)

## 配置文件结构

Webhook配置采用层次化的结构设计，包含全局设置和具体的Webhook项目列表。

### Webhook结构定义

```mermaid
classDiagram
class Webhook {
+string Host
+int64 DelayMs
+[]WebhookItem Items
}
class WebhookItem {
+string Type
+string URL
+string Talker
+string Sender
+string Keyword
+bool Disabled
}
Webhook --> WebhookItem : "包含多个"
```

**图表来源**
- [internal/chatlog/conf/webhook.go](file://internal/chatlog/conf/webhook.go#L3-L15)

### 字段详细说明

| 字段名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `host` | string | 是 | - | 消息中图片、文件等资源的URL主机地址 |
| `delay_ms` | int64 | 否 | 0 | 消息处理延迟时间（毫秒），用于控制请求频率 |
| `items` | []WebhookItem | 是 | [] | Webhook项目列表 |

| 字段名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `type` | string | 否 | "message" | Webhook类型，目前仅支持"message" |
| `url` | string | 是 | - | Webhook目标URL，必须是有效的HTTP(S)地址 |
| `talker` | string | 是 | - | 监控的对话对象ID（私聊或群聊ID） |
| `sender` | string | 否 | "" | 指定的消息发送者ID，空字符串表示不限制 |
| `keyword` | string | 否 | "" | 关键词过滤，空字符串表示不限制 |
| `disabled` | bool | 否 | false | 是否禁用该Webhook项 |

**段落来源**
- [internal/chatlog/conf/webhook.go](file://internal/chatlog/conf/webhook.go#L3-L15)

## 核心组件分析

Webhook功能由多个核心组件协同工作，形成了一个完整的消息处理和推送系统。

### 组件架构图

```mermaid
graph TB
subgraph "配置层"
Config[配置管理器]
TUIConfig[TUI配置]
EnvConfig[环境变量配置]
end
subgraph "服务层"
WebhookService[Webhook服务]
MessageWebhook[消息Webhook]
Group[Webhook组]
end
subgraph "数据库层"
Database[微信数据库]
FileMonitor[文件监控]
end
subgraph "网络层"
HTTPClient[HTTP客户端]
TargetServer[目标服务器]
end
Config --> WebhookService
TUIConfig --> Config
EnvConfig --> Config
WebhookService --> MessageWebhook
WebhookService --> Group
Database --> FileMonitor
FileMonitor --> Group
Group --> MessageWebhook
MessageWebhook --> HTTPClient
HTTPClient --> TargetServer
```

**图表来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L18-L45)
- [internal/chatlog/database/service.go](file://internal/chatlog/database/service.go#L25-L35)

### 核心接口定义

Webhook系统采用了清晰的接口设计，主要包含以下接口：

```mermaid
classDiagram
class Config {
<<interface>>
+GetWebhook() *Webhook
}
class Webhook {
<<interface>>
+Do(event fsnotify.Event)
}
class Service {
-config *Webhook
-hooks map[string][]*WebhookItem
+New(config Config) *Service
+GetHooks(ctx Context, db *DB) []*Group
}
class MessageWebhook {
-host string
-conf *WebhookItem
-client *http.Client
-db *DB
-lastTime time.Time
+Do(event fsnotify.Event)
}
Config --> Service : "提供配置"
Webhook <|-- MessageWebhook : "实现"
Service --> Webhook : "管理多个"
```

**图表来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L15-L25)

### 初始化流程

Webhook服务的初始化过程遵循以下步骤：

1. **配置加载**：从TUI配置或环境变量中读取Webhook配置
2. **服务创建**：实例化Webhook服务并解析配置项
3. **钩子注册**：根据配置创建相应的Webhook处理器
4. **回调设置**：将Webhook组注册到数据库监控系统

**段落来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L27-L55)
- [internal/chatlog/database/service.go](file://internal/chatlog/database/service.go#L110-L135)

## 消息推送机制

Webhook的消息推送机制是一个异步处理流程，确保不会影响主系统的正常运行。

### 处理流程图

```mermaid
sequenceDiagram
participant FS as 文件系统监控
participant Group as Webhook组
participant Queue as 异步队列
participant Handler as 消息处理器
participant DB as 微信数据库
participant HTTP as HTTP客户端
participant Target as 目标服务器
FS->>Group : 文件创建事件
Group->>Queue : 添加到处理队列
Queue->>Handler : 延迟处理
Handler->>DB : 查询新消息
DB-->>Handler : 返回消息列表
Handler->>Handler : 构建请求数据
Handler->>HTTP : 发送POST请求
HTTP->>Target : 推送消息数据
Target-->>HTTP : 响应状态码
HTTP-->>Handler : 处理结果
```

**图表来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L85-L136)

### 关键处理逻辑

#### 1. 事件过滤
Webhook组只处理文件创建事件，忽略删除和其他类型的文件操作。

#### 2. 延迟控制
系统支持可配置的延迟时间，通过`DelayMs`参数控制消息处理的等待时间。

#### 3. 消息查询
使用微信数据库的`GetMessages`方法查询符合条件的新消息，支持多种过滤条件。

#### 4. 数据构建
将查询到的消息数据构建成标准的JSON格式，包含必要的元数据信息。

**段落来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L85-L136)

## HTTP回调请求示例

当Webhook触发时，系统会向配置的目标URL发送HTTP POST请求，以下是完整的请求示例：

### 请求头信息

```
POST /webhook HTTP/1.1
Host: localhost:8080
Accept-Encoding: gzip
Content-Length: 386
Content-Type: application/json
User-Agent: Go-http-client/1.1
```

### JSON Body结构

```json
{
  "keyword": "",
  "lastTime": "2025-08-27 00:00:00",
  "length": 1,
  "messages": [
    {
      "seq": 1756225000000,
      "time": "2025-08-27T00:00:00+08:00",
      "talker": "wxid_123",
      "talkerName": "",
      "isChatRoom": false,
      "sender": "wxid_123",
      "senderName": "Name",
      "isSelf": false,
      "type": 1,
      "subType": 0,
      "content": "测试消息",
      "contents": {
        "host": "localhost:5030"
      }
    }
  ],
  "sender": "",
  "talker": "wxid_123"
}
```

### 响应处理

系统会检查HTTP响应的状态码：
- **200 OK**：表示成功接收
- **其他状态码**：记录错误日志但不会重试

**段落来源**
- [README.md](file://README.md#L253-L316)

## 延迟特性说明

Webhook功能具有明显的延迟特性，这是为了平衡实时性和系统性能而设计的。

### 延迟对比表

| 场景 | 延迟时间 | 说明 |
|------|----------|------|
| 本地服务 | 约13秒 | 同一台机器上的服务响应时间 |
| 远程同步 | 约45秒 | 跨网络的服务响应时间 |

### 延迟原因分析

1. **文件系统监控**：系统依赖文件系统监控来检测新消息，这本身存在一定的延迟
2. **异步处理**：消息处理采用异步队列机制，避免阻塞主流程
3. **批量处理**：系统会收集一定时间内的消息一起处理，提高效率
4. **网络开销**：远程服务的网络传输时间

### 性能优化建议

- 对于高实时性需求，建议将目标服务部署在本地
- 合理设置`delay_ms`参数，避免过于频繁的请求
- 使用批量处理机制减少网络开销

## 测试指南

为了验证Webhook功能是否正常工作，可以使用简单的本地服务器进行测试。

### 测试服务器示例

以下是一个使用Python的简单测试服务器示例：

```python
from flask import Flask, request, jsonify
import logging

app = Flask(__name__)

# 设置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.route('/webhook', methods=['POST'])
def webhook():
    """处理Webhook请求"""
    try:
        data = request.get_json()
        logger.info(f"收到Webhook请求: {data}")
        
        # 打印请求头
        logger.info(f"请求头: {dict(request.headers)}")
        
        # 返回成功响应
        return jsonify({"status": "success", "received": True}), 200
        
    except Exception as e:
        logger.error(f"处理Webhook失败: {str(e)}")
        return jsonify({"status": "error", "message": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080, debug=True)
```

### 测试步骤

1. **启动测试服务器**
   ```bash
   python test_webhook.py
   ```

2. **配置Webhook**
   在`chatlog.json`中添加测试配置：
   ```json
   {
     "webhook": {
       "host": "localhost:5030",
       "items": [
         {
           "url": "http://localhost:8080/webhook",
           "talker": "test_talker_id",
           "sender": "",
           "keyword": ""
         }
       ]
     }
   }
   ```

3. **启动Chatlog**
   ```bash
   ./chatlog server --auto-decrypt
   ```

4. **观察日志输出**
   - Chatlog日志：确认Webhook配置已加载
   - 测试服务器日志：确认收到Webhook请求

### 调试技巧

- **检查网络连接**：确保目标服务器可访问
- **验证URL格式**：确认URL以`http://`或`https://`开头
- **监控端口占用**：确保目标端口未被其他程序占用
- **查看防火墙设置**：确认防火墙允许相关端口通信

## 故障排除

### 常见问题及解决方案

#### 1. Webhook未触发

**可能原因**：
- 自动解密功能未开启
- 文件监控未正确初始化
- 配置文件路径错误

**解决方法**：
- 确认使用`--auto-decrypt`参数启动
- 检查配置文件是否存在且格式正确
- 查看系统日志确认初始化过程

#### 2. HTTP请求失败

**可能原因**：
- 目标URL不可达
- 网络连接问题
- 目标服务器返回错误

**解决方法**：
- 使用curl命令测试URL连通性
- 检查网络防火墙设置
- 查看目标服务器日志

#### 3. 消息过滤不准确

**可能原因**：
- `talker`参数设置错误
- `sender`或`keyword`过滤条件过严

**解决方法**：
- 确认对话对象ID的准确性
- 检查消息内容是否符合预期
- 调整过滤条件的严格程度

### 日志分析

Webhook功能的日志信息包含以下关键信息：

- **配置加载**：确认Webhook配置已正确加载
- **事件处理**：显示文件监控事件的处理情况
- **HTTP请求**：记录HTTP请求的状态和响应
- **错误信息**：详细的错误堆栈和原因说明

**段落来源**
- [internal/chatlog/webhook/webhook.go](file://internal/chatlog/webhook/webhook.go#L130-L145)

### 性能监控

建议监控以下指标以评估Webhook性能：

- **消息处理延迟**：从消息产生到Webhook触发的时间
- **请求成功率**：HTTP请求的成功比例
- **队列积压**：待处理消息的数量
- **错误率**：各类错误的发生频率

通过合理的监控和调优，可以确保Webhook功能在生产环境中稳定可靠地运行。