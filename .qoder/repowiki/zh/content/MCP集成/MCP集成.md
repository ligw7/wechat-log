# MCP集成指南

<cite>
**本文档中引用的文件**
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go)
- [internal/mcp/jsonrpc.go](file://internal/mcp/jsonrpc.go)
- [internal/mcp/sse.go](file://internal/mcp/sse.go)
- [internal/mcp/session.go](file://internal/mcp/session.go)
- [internal/mcp/resource.go](file://internal/mcp/resource.go)
- [internal/mcp/tool.go](file://internal/mcp/tool.go)
- [internal/mcp/prompt.go](file://internal/mcp/prompt.go)
- [internal/mcp/error.go](file://internal/mcp/error.go)
- [internal/mcp/initialize.go](file://internal/mcp/initialize.go)
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go)
- [internal/chatlog/http/mcp.go](file://internal/chatlog/http/mcp.go)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [MCP协议概述](#mcp协议概述)
3. [服务架构](#服务架构)
4. [核心组件分析](#核心组件分析)
5. [快速集成方法](#快速集成方法)
6. [平台配置指南](#平台配置指南)
7. [JSON-RPC通信机制](#json-rpc通信机制)
8. [错误处理与安全](#错误处理与安全)
9. [最佳实践](#最佳实践)
10. [故障排除](#故障排除)

## 简介

MCP（Model Context Protocol）是一种标准化协议，允许AI助手与各种数据源和服务进行无缝集成。Chatlog作为微信聊天记录管理工具，通过MCP协议实现了与多种AI助手的集成能力，使AI能够访问和分析用户的聊天数据。

本指南将详细介绍如何配置和使用Chatlog的MCP集成功能，包括支持的客户端、配置步骤以及最佳实践。

## MCP协议概述

### 协议目标

MCP协议的核心目标是：
- **标准化接口**：为AI助手提供统一的数据访问接口
- **实时通信**：支持流式数据传输和实时交互
- **跨平台兼容**：兼容多种AI助手和开发环境
- **安全性保障**：确保数据传输的安全性和隐私保护

### 支持的功能特性

Chatlog MCP服务支持以下核心功能：

| 功能类别 | 方法名称 | 描述 |
|---------|---------|------|
| 初始化 | `initialize` | 建立与AI助手的连接 |
| Ping检测 | `ping` | 心跳检测和连接状态验证 |
| 工具调用 | `tools/call` | 执行具体的数据查询操作 |
| 资源读取 | `resources/read` | 获取特定资源内容 |
| 提示词管理 | `prompts/list` | 列出可用的提示词模板 |
| 资源订阅 | `resources/subscribe` | 订阅资源变化通知 |

**章节来源**
- [internal/mcp/initialize.go](file://internal/mcp/initialize.go#L1-L79)
- [internal/mcp/tool.go](file://internal/mcp/tool.go#L1-L144)
- [internal/mcp/resource.go](file://internal/mcp/resource.go#L1-L75)

## 服务架构

### 整体架构图

```mermaid
graph TB
subgraph "客户端层"
CW[ChatWise]
CS[Cherry Studio]
CD[Claude Desktop]
MC[Monica Code]
end
subgraph "代理层"
MP[mcp-proxy]
Config[配置文件]
end
subgraph "Chatlog服务"
HTTP[HTTP服务]
MCP[MCP处理器]
SSE[SSE服务器]
API[API路由器]
end
subgraph "数据层"
DB[数据库]
WS[微信数据]
end
CW --> HTTP
CS --> HTTP
CD --> MP
MC --> MP
MP --> HTTP
HTTP --> MCP
HTTP --> SSE
HTTP --> API
MCP --> DB
API --> WS
```

**图表来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L30-L45)
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go#L1-L108)

### 核心服务组件

Chatlog MCP服务包含以下核心组件：

1. **MCP处理器** (`MCP`)：负责处理JSON-RPC请求和会话管理
2. **SSE服务器**：提供服务器发送事件的实时通信能力
3. **HTTP路由器**：处理不同类型的MCP端点请求
4. **工具系统**：提供具体的查询和分析功能
5. **资源管理器**：管理可访问的数据资源

**章节来源**
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go#L15-L30)

## 核心组件分析

### MCP处理器

MCP处理器是整个MCP服务的核心，负责：

```mermaid
classDiagram
class MCP {
+map[string]*Session sessions
+sync.Mutex sessionMu
+chan ProcessCtx ProcessChan
+NewMCP() *MCP
+HandleSSE(*gin.Context)
+GetSession(string) *Session
+HandleMessages(*gin.Context)
+Close()
}
class Session {
+string id
+io.Writer w
+*ClientInfo c
+NewSession(*gin.Context, string) *Session
+Write([]byte) (int, error)
+WriteError(*Request, error)
+WriteResponse(*Request, interface{}) error
+SaveClientInfo(*ClientInfo)
}
class ProcessCtx {
+*Session Session
+*Request Request
}
MCP --> Session : "管理"
MCP --> ProcessCtx : "处理"
```

**图表来源**
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go#L15-L30)
- [internal/mcp/session.go](file://internal/mcp/session.go#L10-L25)

### JSON-RPC通信模型

MCP服务采用标准的JSON-RPC 2.0协议：

```mermaid
sequenceDiagram
participant Client as AI助手
participant MCP as MCP处理器
participant Session as 会话管理
participant DB as 数据库
Client->>MCP : initialize请求
MCP->>Session : 创建新会话
Session-->>MCP : 会话ID
MCP-->>Client : 初始化响应
Client->>MCP : tools/call请求
MCP->>Session : 验证会话
Session->>DB : 查询数据
DB-->>Session : 返回结果
Session-->>MCP : 处理结果
MCP-->>Client : 工具调用响应
```

**图表来源**
- [internal/mcp/jsonrpc.go](file://internal/mcp/jsonrpc.go#L10-L40)
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go#L65-L95)

### 会话管理系统

每个MCP连接都维护独立的会话状态：

| 属性 | 类型 | 描述 |
|------|------|------|
| 会话ID | string | 唯一标识符，用于区分不同连接 |
| 写入器 | io.Writer | 用于发送响应数据 |
| 客户端信息 | ClientInfo | 记录客户端的名称和版本 |
| 事件通道 | map[string]chan | 管理异步事件处理 |

**章节来源**
- [internal/mcp/session.go](file://internal/mcp/session.go#L10-L49)

## 快速集成方法

### Streamable HTTP客户端

对于直接支持Streamable HTTP的客户端，配置最为简单：

#### ChatWise配置
1. 打开ChatWise工具设置
2. 导航到MCP工具配置页面
3. 添加新的MCP服务器
4. 输入地址：`http://127.0.0.1:5030/mcp`
5. 保存配置并重启ChatWise

#### Cherry Studio配置
1. 打开Cherry Studio设置
2. 导航到MCP服务器配置
3. 添加新服务器
4. 地址：`http://127.0.0.1:5030/mcp`
5. 应用配置更改

### 不支持Streamable HTTP的客户端

对于不直接支持Streamable HTTP的客户端，需要使用mcp-proxy进行转发：

#### Claude Desktop配置

1. **安装mcp-proxy**
```bash
npm install -g @sparfenyuk/mcp-proxy
```

2. **配置claude_desktop_config.json**
```json
{
  "mcpServers": {
    "chatlog": {
      "command": "mcp-proxy",
      "args": ["--target", "http://127.0.0.1:5030/mcp"],
      "env": {}
    }
  }
}
```

3. **启动Chatlog服务**
```bash
# 默认端口5030
./chatlog --port=5030
```

#### Monica Code配置

1. **安装VSCode插件**
   - 在VSCode扩展市场搜索"MCP"
   - 安装支持MCP的插件

2. **配置插件设置**
```json
{
  "mcp.servers": {
    "chatlog": {
      "command": "mcp-proxy",
      "args": ["--target", "http://127.0.0.1:5030/mcp"]
    }
  }
}
```

**章节来源**
- [README.md](file://README.md#L280-L295)

## 平台配置指南

### 端点配置详解

Chatlog MCP服务提供多个端点供不同用途：

| 端点路径 | 协议类型 | 用途 | 访问方式 |
|---------|---------|------|---------|
| `/mcp` | Streamable HTTP | 主要MCP入口 | GET请求 |
| `/sse` | Server-Sent Events | 实时事件推送 | GET请求 |
| `/message` | SSE消息 | JSON-RPC消息传输 | POST请求 |

### 客户端兼容性矩阵

| 客户端 | Streamable HTTP | SSE支持 | 配置复杂度 | 推荐度 |
|--------|----------------|---------|-----------|--------|
| ChatWise | ✅ 直接支持 | ✅ 支持 | 低 | ⭐⭐⭐⭐⭐ |
| Cherry Studio | ✅ 直接支持 | ✅ 支持 | 低 | ⭐⭐⭐⭐⭐ |
| Claude Desktop | ❌ 不支持 | ✅ 支持 | 中 | ⭐⭐⭐⭐ |
| Monica Code | ❌ 不支持 | ✅ 支持 | 中 | ⭐⭐⭐⭐ |
| 其他客户端 | ❌ 不支持 | ❌ 不支持 | 高 | ⭐⭐ |

### 配置验证步骤

1. **检查服务状态**
```bash
curl -X GET http://127.0.0.1:5030/mcp
```

2. **验证SSE连接**
```bash
curl -X GET http://127.0.0.1:5030/sse
```

3. **测试工具调用**
```bash
curl -X POST http://127.0.0.1:5030/message \
  -H "Content-Type: application/json" \
  -d '{"method":"tools/list","jsonrpc":"2.0","id":1}'
```

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L35-L45)

## JSON-RPC通信机制

### 请求结构规范

MCP服务遵循标准的JSON-RPC 2.0规范：

```mermaid
flowchart TD
Request["JSON-RPC请求"] --> Validation["请求验证"]
Validation --> MethodCheck{"方法检查"}
MethodCheck --> |有效| Process["处理请求"]
MethodCheck --> |无效| ErrorResp["错误响应"]
Process --> Response["JSON-RPC响应"]
Response --> Send["发送响应"]
ErrorResp --> Send
```

**图表来源**
- [internal/mcp/jsonrpc.go](file://internal/mcp/jsonrpc.go#L10-L40)

### 核心消息类型

#### 初始化请求
```json
{
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "sampling": {},
      "roots": {
        "listChanged": true
      }
    },
    "clientInfo": {
      "name": "mcp-inspector",
      "version": "0.0.1"
    }
  },
  "jsonrpc": "2.0",
  "id": 0
}
```

#### 工具调用请求
```json
{
  "method": "tools/call",
  "params": {
    "name": "chatlog",
    "arguments": {
      "start": "2006-11-12",
      "end": "2020-11-20",
      "limit": "50",
      "offset": "6"
    }
  },
  "jsonrpc": "2.0",
  "id": 3
}
```

### 错误处理机制

MCP服务实现了完善的错误处理：

| 错误代码 | 错误类型 | 描述 | 处理方式 |
|---------|---------|------|---------|
| -32700 | ParseError | 解析错误 | 返回格式化错误信息 |
| -32600 | InvalidRequest | 无效请求 | 验证请求结构 |
| -32601 | MethodNotFound | 方法未找到 | 检查可用方法列表 |
| -32602 | InvalidParams | 参数无效 | 验证参数格式 |
| 400 | InvalidSessionID | 会话ID无效 | 重新建立连接 |
| 404 | SessionNotFound | 会话不存在 | 清理会话状态 |
| 429 | TooManyRequests | 请求过多 | 实施速率限制 |

**章节来源**
- [internal/mcp/error.go](file://internal/mcp/error.go#L15-L35)

## 错误处理与安全

### 数据安全策略

Chatlog在MCP集成中实施了多重安全措施：

1. **本地数据处理**：所有数据处理都在本地完成，不上传到任何外部服务器
2. **访问控制**：只允许授权的客户端访问数据
3. **会话隔离**：每个客户端连接维护独立的会话状态
4. **输入验证**：严格验证所有传入的请求参数

### 安全配置建议

#### 网络安全
- 使用防火墙限制访问范围
- 考虑启用HTTPS加密传输
- 定期更新安全补丁

#### 访问控制
- 限制IP访问范围
- 使用认证机制
- 监控异常访问行为

#### 数据保护
- 定期备份重要数据
- 加密敏感信息存储
- 实施数据脱敏处理

### 隐私保护原则

在使用MCP服务时，请遵循以下隐私保护原则：

1. **最小权限原则**：只授予必要的数据访问权限
2. **透明度原则**：明确告知用户数据使用方式
3. **用户同意原则**：获得用户明确同意后再使用数据
4. **数据最小化原则**：只收集和处理必需的数据

**章节来源**
- [README.md](file://README.md#L300-L320)

## 最佳实践

### 性能优化建议

1. **合理设置缓冲区大小**
   - ProcessChan容量：根据并发需求调整
   - SSE消息缓冲：避免过大消息阻塞连接

2. **连接管理**
   - 及时清理断开的连接
   - 实施连接超时机制
   - 监控连接池状态

3. **资源管理**
   - 限制单次查询的数据量
   - 实施查询频率限制
   - 使用分页处理大量数据

### 监控和日志

```mermaid
graph LR
Monitor[监控系统] --> Metrics[性能指标]
Monitor --> Logs[日志记录]
Monitor --> Alerts[告警通知]
Metrics --> ResponseTime[响应时间]
Metrics --> Throughput[吞吐量]
Metrics --> ErrorRate[错误率]
Logs --> AccessLog[访问日志]
Logs --> ErrorLog[错误日志]
Logs --> DebugLog[调试日志]
```

### 故障恢复策略

1. **自动重试机制**
   - 实现指数退避算法
   - 设置最大重试次数
   - 区分临时和永久错误

2. **降级服务**
   - 提供基本功能保证
   - 限制高负载操作
   - 缓存常用数据

3. **健康检查**
   - 定期检查服务状态
   - 监控依赖服务可用性
   - 自动故障转移

## 故障排除

### 常见问题及解决方案

#### 连接问题

**问题**：无法连接到MCP服务
**原因**：
- 服务未启动
- 端口被占用
- 防火墙阻止

**解决方案**：
```bash
# 检查服务状态
ps aux | grep chatlog

# 检查端口占用
netstat -tlnp | grep 5030

# 测试连接
curl -I http://127.0.0.1:5030/mcp
```

#### 认证问题

**问题**：认证失败或会话无效
**原因**：
- 会话ID格式错误
- 会话已过期
- 客户端信息不匹配

**解决方案**：
1. 检查会话ID格式
2. 重新初始化连接
3. 验证客户端信息

#### 性能问题

**问题**：响应缓慢或超时
**原因**：
- 数据库查询慢
- 并发请求过多
- 系统资源不足

**解决方案**：
1. 优化查询语句
2. 实施请求限流
3. 增加系统资源

### 调试工具和技巧

#### 日志分析
```bash
# 启用详细日志
export LOG_LEVEL=debug

# 查看MCP相关日志
tail -f chatlog.log | grep -i mcp
```

#### 网络诊断
```bash
# 检查网络连通性
telnet 127.0.0.1 5030

# 抓包分析
tcpdump -i lo -p tcp port 5030
```

#### 性能监控
```bash
# 监控系统资源
htop

# 监控网络连接
ss -tuln | grep 5030
```

### 社区支持

如果遇到无法解决的问题，可以：

1. 查看官方文档和FAQ
2. 在GitHub Issues提交问题
3. 参与社区讨论
4. 贡献代码改进

**章节来源**
- [internal/mcp/mcp.go](file://internal/mcp/mcp.go#L65-L95)
- [internal/mcp/error.go](file://internal/mcp/error.go#L40-L56)

## 结论

Chatlog的MCP集成为用户提供了强大的AI助手集成能力，通过标准化的协议接口，实现了与多种AI工具的无缝连接。本指南详细介绍了MCP协议的工作原理、配置方法和最佳实践，帮助用户充分利用这一功能。

在使用过程中，请始终关注数据安全和隐私保护，遵循相关法律法规和道德准则。随着MCP协议的不断发展和完善，Chatlog将继续提供更加强大和便捷的集成体验。