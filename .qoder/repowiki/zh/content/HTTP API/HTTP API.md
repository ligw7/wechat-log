# HTTP API 文档

<cite>
**本文档中引用的文件**
- [cmd/chatlog/cmd_server.go](file://cmd/chatlog/cmd_server.go)
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go)
- [internal/chatlog/http/service.go](file://internal/chatlog/http/service.go)
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go)
- [internal/chatlog/database/service.go](file://internal/chatlog/database/service.go)
- [internal/model/message.go](file://internal/model/message.go)
- [internal/model/contact.go](file://internal/model/contact.go)
- [internal/model/session.go](file://internal/model/session.go)
- [internal/model/chatroom.go](file://internal/model/chatroom.go)
- [internal/model/media.go](file://internal/model/media.go)
- [pkg/util/silk/silk.go](file://pkg/util/silk/silk.go)
- [internal/errors/http_errors.go](file://internal/errors/http_errors.go)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [服务启动](#服务启动)
3. [API架构概览](#api架构概览)
4. [核心API端点](#核心api端点)
5. [多媒体内容处理](#多媒体内容处理)
6. [错误处理](#错误处理)
7. [认证与安全](#认证与安全)
8. [性能考虑](#性能考虑)
9. [故障排除](#故障排除)
10. [总结](#总结)

## 简介

Chatlog HTTP API 是一个强大的RESTful API服务，专门设计用于查询和检索微信聊天记录数据。该API提供了完整的聊天记录查询、联系人管理、群聊管理和会话浏览功能，支持多种输出格式和多媒体内容处理。

### 主要特性
- **实时数据查询**：支持按时间范围、聊天对象、关键词等条件查询聊天记录
- **多格式输出**：支持JSON、CSV和纯文本三种输出格式
- **多媒体内容**：内置图片、视频、语音、文件的处理和转换功能
- **实时转码**：语音内容支持SILK到MP3的实时转码
- **CORS支持**：完整的跨域资源共享支持
- **状态检查**：数据库状态中间件确保服务稳定性

## 服务启动

### 默认配置

服务启动时使用以下默认配置：

```mermaid
flowchart TD
A["启动服务"] --> B["加载配置"]
B --> C["初始化路由器"]
C --> D["设置中间件"]
D --> E["启动HTTP服务器"]
E --> F["监听端口 5030"]
B --> B1["HTTP地址: 0.0.0.0:5030"]
B --> B2["数据目录: ./data"]
B --> B3["自动解密: false"]
B --> B4["保存解密媒体: true"]
```

**图表来源**
- [cmd/chatlog/cmd_server.go](file://cmd/chatlog/cmd_server.go#L30-L45)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go#L5-L10)

### 启动方式

服务可通过以下方式启动：

1. **命令行启动**：
   ```bash
   chatlog server
   ```

2. **自定义配置启动**：
   ```bash
   chatlog server --addr 127.0.0.1:5030 --data-dir ./wechat-data --data-key YOUR_KEY
   ```

3. **环境变量配置**：
   ```bash
   export CHATLOG_HTTP_ADDR="0.0.0.0:5030"
   export CHATLOG_DATA_DIR="./wechat-data"
   chatlog server
   ```

**章节来源**
- [cmd/chatlog/cmd_server.go](file://cmd/chatlog/cmd_server.go#L30-L45)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go#L5-L10)

## API架构概览

### 路由结构

```mermaid
graph TB
subgraph "HTTP服务器"
A["根路径 /"] --> B["静态资源"]
A --> C["健康检查 /health"]
A --> D["API路由组 /api/v1"]
A --> E["MCP路由 /mcp, /sse, /message"]
D --> D1["聊天记录 /chatlog"]
D --> D2["联系人列表 /contact"]
D --> D3["群聊列表 /chatroom"]
D --> D4["会话列表 /session"]
F["媒体路由"] --> F1["图片 /image/*key"]
F --> F2["视频 /video/*key"]
F --> F3["语音 /voice/*key"]
F --> F4["文件 /file/*key"]
F --> F5["数据 /data/*path"]
end
```

**图表来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L25-L55)

### 中间件栈

```mermaid
sequenceDiagram
participant Client as 客户端
participant CORS as CORS中间件
participant DB as 数据库状态检查
participant Auth as 认证中间件
participant Handler as 路由处理器
Client->>CORS : HTTP请求
CORS->>CORS : 设置CORS头
CORS->>DB : 数据库状态检查
DB->>DB : 验证数据库状态
DB->>Handler : 继续处理
Handler->>Client : 响应数据
```

**图表来源**
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go#L8-L45)

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L25-L55)
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go#L8-L45)

## 核心API端点

### 1. 聊天记录查询

**端点**: `GET /api/v1/chatlog`

**功能**: 查询指定时间段内的聊天记录，支持多种过滤条件和输出格式。

#### 参数说明

| 参数 | 类型 | 必需 | 描述 | 示例 |
|------|------|------|------|------|
| `time` | string | 否 | 时间范围，格式为 `YYYY-MM-DD` 或 `YYYY-MM-DD~YYYY-MM-DD` | `2023-01-01~2023-12-31` |
| `talker` | string | 否 | 聊天对象标识（支持 wxid、群聊 ID、备注名、昵称等） | `wxid_abc123` |
| `sender` | string | 否 | 消息发送者标识 | `wxid_self` |
| `keyword` | string | 否 | 关键词搜索 | `重要` |
| `limit` | int | 否 | 返回记录数量，默认值根据格式而定 | `100` |
| `offset` | int | 否 | 分页偏移量 | `0` |
| `format` | string | 否 | 输出格式：json、csv、plain | `json` |

#### 时间范围格式

- **单日查询**: `2023-01-01`
- **范围查询**: `2023-01-01~2023-12-31`
- **相对时间**: 支持相对日期计算

#### 输出格式详解

1. **JSON格式**（默认）
   ```json
   [
     {
       "seq": 1756225000000,
       "time": "2025-08-27T00:00:00+08:00",
       "talker": "wxid_123",
       "talkerName": "张三",
       "isChatRoom": false,
       "sender": "wxid_456",
       "senderName": "李四",
       "isSelf": false,
       "type": 1,
       "subType": 0,
       "content": "你好，这是文本消息",
       "contents": {}
     }
   ]
   ```

2. **CSV格式**
   - 自动下载文件
   - 文件名格式：`{talker}_{start}_{end}.csv`
   - 列字段：`Time,SenderName,Sender,TalkerName,Talker,Content`

3. **纯文本格式**
   - 人类可读的聊天记录格式
   - 包含时间戳、发送者信息和消息内容

#### 请求示例

```bash
# 基础查询
curl "http://127.0.0.1:5030/api/v1/chatlog?time=2023-01-01&talker=wxid_abc123"

# 带关键词搜索
curl "http://127.0.0.1:5030/api/v1/chatlog?time=2023-01-01~2023-12-31&keyword=重要&format=json"

# 分页查询
curl "http://127.0.0.1:5030/api/v1/chatlog?talker=wxid_abc123&limit=50&offset=100"
```

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L75-L130)

### 2. 联系人列表

**端点**: `GET /api/v1/contact`

**功能**: 获取联系人列表，支持关键词过滤和分页。

#### 参数说明

| 参数 | 类型 | 必需 | 描述 | 默认值 |
|------|------|------|------|--------|
| `keyword` | string | 否 | 联系人姓名关键词 | - |
| `limit` | int | 否 | 返回数量限制 | 100 |
| `offset` | int | 否 | 分页偏移量 | 0 |
| `format` | string | 否 | 输出格式：json、csv、plain | json |

#### 输出格式

1. **JSON格式**
   ```json
   {
     "items": [
       {
         "userName": "wxid_abc123",
         "alias": "zhangsan",
         "remark": "张三",
         "nickName": "张三的朋友",
         "isFriend": true
       }
     ],
     "total": 10
   }
   ```

2. **CSV格式**
   ```
   UserName,Alias,Remark,NickName
   wxid_abc123,zhangsan,张三,张三的朋友
   ```

3. **纯文本格式**
   ```
   wxid_abc123 (zhangsan) -> 张三 (张三的朋友)
   ```

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L132-L180)

### 3. 群聊列表

**端点**: `GET /api/v1/chatroom`

**功能**: 获取群聊列表，包含群成员信息。

#### 参数说明

| 参数 | 类型 | 必需 | 描述 | 默认值 |
|------|------|------|------|--------|
| `keyword` | string | 否 | 群聊名称关键词 | - |
| `limit` | int | 否 | 返回数量限制 | 100 |
| `offset` | int | 否 | 分页偏移量 | 0 |
| `format` | string | 否 | 输出格式：json、csv、plain | json |

#### 输出格式

1. **JSON格式**
   ```json
   {
     "items": [
       {
         "name": "微信群聊",
         "remark": "技术交流群",
         "nickName": "技术交流群",
         "owner": "wxid_owner",
         "users": [
           {
             "userName": "wxid_member1",
             "displayName": "成员1"
           }
         ]
       }
     ],
     "total": 5
   }
   ```

2. **CSV格式**
   ```
   Name,Remark,NickName,Owner,UserCount
   技术交流群,技术群,技术交流群,wxid_owner,10
   ```

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L182-L230)

### 4. 会话列表

**端点**: `GET /api/v1/session`

**功能**: 获取最近会话列表，显示最新的聊天摘要。

#### 参数说明

| 参数 | 类型 | 必需 | 描述 | 默认值 |
|------|------|------|------|--------|
| `keyword` | string | 否 | 会话关键词 | - |
| `limit` | int | 否 | 返回数量限制 | 100 |
| `offset` | int | 否 | 分页偏移量 | 0 |
| `format` | string | 否 | 输出格式：json、csv、plain | json |

#### 输出格式

1. **JSON格式**
   ```json
   {
     "items": [
       {
         "userName": "wxid_abc123",
         "nOrder": 1,
         "nickName": "张三",
         "content": "你好，这是最后一条消息",
         "nTime": "2025-08-27T00:00:00+08:00"
       }
     ],
     "total": 20
   }
   ```

2. **CSV格式**
   ```
   UserName,NOrder,NickName,Content,NTime
   wxid_abc123,1,张三,你好，这是最后一条消息,2025-08-27 00:00:00
   ```

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L232-L280)

## 多媒体内容处理

### 媒体路由架构

```mermaid
flowchart TD
A["媒体请求"] --> B{"请求类型"}
B --> |图片| C["/image/*key"]
B --> |视频| D["/video/*key"]
B --> |语音| E["/voice/*key"]
B --> |文件| F["/file/*key"]
B --> |数据| G["/data/*path"]
C --> H["查找媒体文件"]
D --> H
F --> H
H --> I{"找到文件?"}
I --> |是| J["302重定向到实际路径"]
I --> |否| K["查找绝对路径"]
K --> L{"找到绝对路径?"}
L --> |是| M["重定向到/data/路径"]
L --> |否| N["返回错误"]
E --> O["SILK解码"]
O --> P["MP3编码"]
P --> Q["直接返回MP3数据"]
```

**图表来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L35-L55)
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L350-L400)

### 媒体类型处理

#### 1. 图片处理

**路径**: `/image/<id>`

- **支持格式**: JPG、PNG、GIF、BMP
- **解密处理**: 自动解密 `.dat` 格式的加密图片
- **缓存机制**: 解密后的文件会保存到本地磁盘
- **缩略图**: 支持 `_t.dat` 缩略图格式

#### 2. 视频处理

**路径**: `/video/<id>`

- **支持格式**: MP4
- **缩略图**: 支持 `_thumb.jpg` 缩略图
- **直接传输**: 不进行解密处理，直接传输原始视频

#### 3. 语音处理

**路径**: `/voice/<id>`

**核心功能**: 实时SILK到MP3转码

```mermaid
sequenceDiagram
participant Client as 客户端
participant VoiceAPI as 语音API
participant SilkDecoder as SILK解码器
participant MP3Encoder as MP3编码器
Client->>VoiceAPI : GET /voice/<id>
VoiceAPI->>VoiceAPI : 读取SILK音频数据
VoiceAPI->>SilkDecoder : 解码SILK数据
SilkDecoder->>SilkDecoder : 转换为PCM数据
SilkDecoder->>MP3Encoder : PCM数据输入
MP3Encoder->>MP3Encoder : 编码为MP3
MP3Encoder->>VoiceAPI : 返回MP3数据
VoiceAPI->>Client : 直接返回MP3音频
```

**图表来源**
- [pkg/util/silk/silk.go](file://pkg/util/silk/silk.go#L8-L36)
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L450-L460)

#### 4. 文件处理

**路径**: `/file/<id>`

- **支持格式**: 各种文件格式
- **直接传输**: 不进行特殊处理，直接传输原始文件

#### 5. 数据访问

**路径**: `/data/<path>`

- **功能**: 直接访问数据目录中的文件
- **安全性**: 通过路径清理防止目录遍历攻击
- **支持格式**: 所有文件格式

### 媒体数据结构

```mermaid
classDiagram
class Media {
+string Type
+string Key
+string Path
+string Name
+int64 Size
+[]byte Data
+int64 ModifyTime
}
class MediaV3 {
+string Type
+string Key
+string Dir1
+string Dir2
+string Name
+int64 ModifyTime
+Wrap() Media
}
Media <-- MediaV3 : wraps
```

**图表来源**
- [internal/model/media.go](file://internal/model/media.go#L7-L25)

**章节来源**
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L35-L55)
- [internal/chatlog/http/route.go](file://internal/chatlog/http/route.go#L350-L450)
- [pkg/util/silk/silk.go](file://pkg/util/silk/silk.go#L8-L36)

## 错误处理

### 错误响应格式

所有API错误都遵循统一的JSON格式：

```json
{
  "error": "错误描述信息"
}
```

### 常见错误类型

| HTTP状态码 | 错误类型 | 描述 | 解决方案 |
|------------|----------|------|----------|
| 400 | Bad Request | 参数无效或缺失 | 检查请求参数格式和必需字段 |
| 404 | Not Found | 资源不存在 | 确认资源ID存在且可访问 |
| 500 | Internal Server Error | 服务器内部错误 | 检查服务器日志，联系管理员 |
| 503 | Service Unavailable | 服务不可用 | 数据库未就绪或正在解密中 |

### 数据库状态检查

```mermaid
flowchart TD
A["API请求"] --> B{"数据库状态"}
B --> |初始化| C["503: 数据库未就绪"]
B --> |解密中| D["503: 数据库正在解密"]
B --> |错误| E["503: 数据库错误"]
B --> |就绪| F["继续处理请求"]
C --> G["客户端重试"]
D --> G
E --> H["检查错误日志"]
```

**图表来源**
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go#L20-L45)

### 错误处理流程

```mermaid
sequenceDiagram
participant Client as 客户端
participant Middleware as 中间件
participant Handler as 处理器
participant Logger as 日志记录
Client->>Middleware : API请求
Middleware->>Middleware : 参数验证
Middleware->>Handler : 转发请求
Handler->>Handler : 业务逻辑处理
Handler-->>Middleware : 错误发生
Middleware->>Logger : 记录错误
Middleware->>Client : 返回错误响应
```

**章节来源**
- [internal/errors/http_errors.go](file://internal/errors/http_errors.go#L5-L11)
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go#L20-L45)

## 认证与安全

### CORS配置

服务启用了完整的CORS支持，允许跨域请求：

```javascript
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Accept, Authorization, Content-Type, X-CSRF-Token
```

### 安全中间件

1. **CORS中间件**: 处理跨域请求
2. **数据库状态检查**: 确保数据可用性
3. **错误恢复中间件**: 捕获和处理异常
4. **日志中间件**: 记录请求和错误信息

### 安全最佳实践

1. **本地访问**: 默认绑定到 `0.0.0.0`，建议仅在本地网络中使用
2. **数据隔离**: 所有数据处理都在本地完成，不上传到远程服务器
3. **路径安全**: 对文件路径进行清理，防止目录遍历攻击
4. **资源限制**: 通过 `limit` 参数控制返回数据量

### 部署建议

1. **防火墙配置**: 仅允许必要的IP访问
2. **反向代理**: 使用Nginx或Apache作为反向代理
3. **HTTPS**: 生产环境中启用HTTPS加密
4. **访问控制**: 考虑添加额外的身份验证层

## 性能考虑

### 数据库优化

1. **连接池**: 使用连接池管理数据库连接
2. **查询优化**: 支持索引查询和范围查询
3. **分页处理**: 通过 `limit` 和 `offset` 参数控制数据量
4. **缓存策略**: 解密后的媒体文件会缓存到本地

### 媒体处理优化

1. **流式传输**: 媒体文件采用流式传输，减少内存占用
2. **即时转码**: 语音内容实时转码，避免预处理大量文件
3. **压缩传输**: 支持gzip压缩传输
4. **CDN友好**: 媒体URL设计便于CDN缓存

### 并发处理

```mermaid
graph LR
A["客户端请求"] --> B["Gin路由器"]
B --> C["中间件栈"]
C --> D["并发处理器"]
D --> E["数据库查询"]
D --> F["文件系统访问"]
D --> G["媒体转码"]
E --> H["结果聚合"]
F --> H
G --> H
H --> I["响应客户端"]
```

**图表来源**
- [internal/chatlog/http/service.go](file://internal/chatlog/http/service.go#L40-L60)

### 性能监控

1. **健康检查**: `/health` 端点提供服务状态
2. **日志记录**: 详细的请求和错误日志
3. **响应时间**: 监控API响应时间
4. **资源使用**: 监控CPU和内存使用情况

## 故障排除

### 常见问题

#### 1. 服务无法启动

**症状**: 服务启动失败，端口被占用

**解决方案**:
```bash
# 检查端口占用
lsof -i :5030

# 更改端口
chatlog server --addr 127.0.0.1:5031
```

#### 2. 数据库未就绪

**症状**: 返回 `503 Service Unavailable` 错误

**解决方案**:
1. 等待数据库解密完成
2. 检查数据目录权限
3. 验证数据文件完整性

#### 3. 媒体文件无法访问

**症状**: 媒体URL返回404错误

**解决方案**:
1. 检查数据目录配置
2. 验证文件权限
3. 确认文件是否存在

#### 4. 语音转码失败

**症状**: 语音文件返回原始SILK格式

**解决方案**:
1. 检查SILK解码库依赖
2. 验证音频数据完整性
3. 查看服务器日志

### 调试技巧

1. **启用调试模式**:
   ```bash
   chatlog server --debug
   ```

2. **检查服务状态**:
   ```bash
   curl http://127.0.0.1:5030/health
   ```

3. **查看日志**:
   ```bash
   tail -f ~/.chatlog/logs/chatlog.log
   ```

### 性能调优

1. **增加并发数**: 调整Gin框架并发设置
2. **优化数据库**: 添加适当的索引
3. **缓存策略**: 启用媒体文件缓存
4. **硬件升级**: 增加内存和CPU资源

**章节来源**
- [internal/chatlog/http/service.go](file://internal/chatlog/http/service.go#L40-L60)
- [internal/chatlog/http/middleware.go](file://internal/chatlog/http/middleware.go#L20-L45)

## 总结

Chatlog HTTP API 提供了一个功能强大且易于使用的接口，用于查询和管理微信聊天记录数据。其主要优势包括：

### 核心优势

1. **完整的数据访问**: 支持聊天记录、联系人、群聊和会话的全面查询
2. **灵活的输出格式**: JSON、CSV和纯文本三种输出格式满足不同需求
3. **强大的多媒体处理**: 内置图片解密、语音转码和文件传输功能
4. **安全可靠**: 完善的错误处理和安全中间件
5. **高性能**: 优化的数据库查询和流式媒体传输

### 适用场景

- **数据分析**: 分析聊天记录中的模式和趋势
- **备份恢复**: 导出和备份聊天记录数据
- **AI集成**: 与AI助手集成，实现智能对话分析
- **个人助理**: 构建个性化的聊天记录管理系统

### 最佳实践

1. **合理使用分页**: 避免一次性查询过多数据
2. **选择合适的格式**: 根据使用场景选择最优输出格式
3. **定期维护**: 清理临时文件和缓存
4. **监控性能**: 关注API响应时间和资源使用情况

通过本文档的指导，开发者可以充分利用Chatlog HTTP API的强大功能，构建高效的数据处理和分析应用。