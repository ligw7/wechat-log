# Docker部署指南

<cite>
**本文档中引用的文件**
- [README.md](file://README.md)
- [Dockerfile](file://Dockerfile)
- [docker-compose.yml](file://docker-compose.yml)
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh)
- [cmd/chatlog/cmd_key.go](file://cmd/chatlog/cmd_key.go)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go)
- [internal/chatlog/conf/conf.go](file://internal/chatlog/conf/conf.go)
</cite>

## 目录
1. [简介](#简介)
2. [Docker部署限制](#docker部署限制)
3. [镜像获取](#镜像获取)
4. [Docker运行命令详解](#docker运行命令详解)
5. [Docker Compose配置](#docker-compose配置)
6. [环境变量配置](#环境变量配置)
7. [容器架构分析](#容器架构分析)
8. [健康检查机制](#健康检查机制)
9. [故障排除指南](#故障排除指南)
10. [最佳实践建议](#最佳实践建议)

## 简介

本指南详细介绍了如何使用Docker部署微信聊天记录解析工具chatlog。由于Docker容器的隔离特性，部署过程中需要特别注意密钥获取和数据挂载等关键配置。

## Docker部署限制

### 密钥获取限制

由于Docker容器与宿主机环境隔离，无法直接获取微信密钥。必须在宿主机上预先获取密钥信息。

```bash
# 在宿主机上获取密钥信息
chatlog key
```

**输出示例：**
```
Data Key: [c0163e***ac3dc6]
Image Key: [38636***653361]
```

### 关键配置要求

- 必须提前获取Data Key和Image Key
- 需要正确挂载微信数据目录
- 容器内无法直接访问宿主机的微信进程

**节来源**
- [README.md](file://README.md#L85-L105)
- [cmd/chatlog/cmd_key.go](file://cmd/chatlog/cmd_key.go#L20-L36)

## 镜像获取

### Docker Hub镜像

推荐使用官方Docker Hub镜像：

```bash
# 拉取最新版本
docker pull sjzar/chatlog:latest

# 查看可用标签
docker images sjzar/chatlog
```

### GitHub Container Registry镜像

也可以使用GitHub提供的容器镜像：

```bash
# 拉取最新版本
docker pull ghcr.io/sjzar/chatlog:latest
```

### 镜像特点

- 基于debian:12-slim构建
- 包含gosu用于权限管理
- 集成ffmpeg用于语音转码
- 最小化体积优化

**节来源**
- [README.md](file://README.md#L106-L120)
- [Dockerfile](file://Dockerfile#L1-L45)

## Docker运行命令详解

### 基本运行命令

```bash
docker run -d \
  --name chatlog \
  -p 5030:5030 \
  -v /path/to/your/wechat/data:/app/data \
  sjzar/chatlog:latest
```

### 参数详细说明

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `-d` | 后台运行模式 | - |
| `--name chatlog` | 容器名称 | chatlog |
| `-p 5030:5030` | 端口映射 | 主机端口:容器端口 |
| `-v /path/to/your/wechat/data:/app/data` | 数据卷挂载 | 微信数据目录映射 |
| `sjzar/chatlog:latest` | 使用的镜像 | 镜像名称和标签 |

### 端口映射说明

- **容器端口**: 5030（HTTP服务端口）
- **主机端口**: 可自定义，如8080
- **访问地址**: `http://localhost:5030`

### 卷挂载重要性

数据卷挂载确保：
- 微信原始数据文件持久化存储
- 容器重启后数据不丢失
- 支持跨容器数据共享

**节来源**
- [README.md](file://README.md#L121-L135)
- [Dockerfile](file://Dockerfile#L35-L37)

## Docker Compose配置

### 完整配置文件

```yaml
version: '3.8'

services:
  chatlog:
    image: sjzar/chatlog:latest
    restart: unless-stopped
    ports:
      - "5030:5030"
    environment:
      - TZ=Asia/Shanghai
      - CHATLOG_DATA_DIR=/app/data
      - CHATLOG_WORK_DIR=/app/work
    volumes:
      - "/path/to/your/wechat/data:/app/data"
      - "work-dir:/app/work"

volumes:
  work-dir:
    driver: local
```

### 服务配置详解

#### 基础服务配置
- **image**: 使用官方镜像
- **restart**: 异常退出时自动重启
- **ports**: 端口映射配置

#### 环境变量配置

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `TZ` | Asia/Shanghai | 时区设置 |
| `CHATLOG_DATA_DIR` | /app/data | 数据目录路径 |
| `CHATLOG_WORK_DIR` | /app/work | 工作目录路径 |

#### 卷配置说明

- **数据卷**: `/path/to/your/wechat/data:/app/data`
- **命名卷**: `work-dir:/app/work`
- **驱动类型**: local（本地存储）

**节来源**
- [docker-compose.yml](file://docker-compose.yml#L1-L39)
- [Dockerfile](file://Dockerfile#L35-L37)

## 环境变量配置

### 核心环境变量

#### 基础配置变量

```bash
# 时区设置
TZ=Asia/Shanghai

# 数据目录（必需）
CHATLOG_DATA_DIR=/app/data

# 工作目录（必需）
CHATLOG_WORK_DIR=/app/work
```

#### 可选配置变量

```bash
# 平台类型（可选：windows, darwin）
CHATLOG_PLATFORM=windows

# 微信版本（可选：3, 4）
CHATLOG_VERSION=4

# 微信数据密钥（必需）
CHATLOG_DATA_KEY=c0163e***ac3dc6

# 微信图片密钥（必需）
CHATLOG_IMG_KEY=38636***653361

# 服务地址（可选）
CHATLOG_HTTP_ADDR=0.0.0.0:5030

# 自动解密开关（可选）
CHATLOG_AUTO_DECRYPT=true
```

### 环境变量优先级

1. 命令行参数
2. 环境变量
3. 配置文件
4. 默认值

**节来源**
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go#L8-L20)
- [internal/chatlog/conf/conf.go](file://internal/chatlog/conf/conf.go#L15-L25)

## 容器架构分析

### 镜像基础层

```mermaid
graph TB
subgraph "Docker镜像架构"
A[debian:12-slim] --> B[gosu权限管理]
B --> C[ffmpeg语音转码]
C --> D[chatlog主程序]
D --> E[HTTP服务]
end
subgraph "容器运行环境"
F[用户: chatlog:chatlog]
G[工作目录: /app]
H[数据目录: /app/data]
I[工作目录: /app/work]
end
A --> F
G --> H
G --> I
```

**图表来源**
- [Dockerfile](file://Dockerfile#L1-L25)

### 权限管理机制

容器使用gosu实现安全的权限管理：

```mermaid
sequenceDiagram
participant Entrypoint as docker-entrypoint.sh
participant Gosu as gosu命令
participant Container as 容器进程
Entrypoint->>Entrypoint : 检查当前用户ID
Entrypoint->>Gosu : 判断是否为root用户
alt 当前为root用户
Entrypoint->>Gosu : 设置PUID=1000, PGID=1000
Entrypoint->>Gosu : 修改目录所有权
Gosu->>Container : 以chatlog用户身份运行
else 非root用户
Entrypoint->>Container : 直接运行
end
```

**图表来源**
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh#L6-L20)

### 文件系统结构

```mermaid
graph LR
subgraph "容器内部文件结构"
A[/app] --> B[data目录]
A --> C[work目录]
A --> D[chatlog二进制]
A --> E[ffmpeg可执行文件]
B --> F[微信原始数据]
C --> G[解密后的数据库]
D --> H[HTTP API服务]
E --> I[语音转码功能]
end
```

**图表来源**
- [Dockerfile](file://Dockerfile#L18-L25)

**节来源**
- [Dockerfile](file://Dockerfile#L1-L45)
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh#L1-L21)

## 健康检查机制

### 健康检查配置

Dockerfile中定义了完整的健康检查机制：

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:5030/health || exit 1
```

### 健康检查参数说明

| 参数 | 值 | 说明 |
|------|-----|------|
| `--interval` | 30s | 检查间隔时间 |
| `--timeout` | 5s | 检查超时时间 |
| `--start-period` | 10s | 启动后等待时间 |
| `--retries` | 3 | 失败重试次数 |

### 健康检查流程

```mermaid
flowchart TD
A[容器启动] --> B[等待10秒启动期]
B --> C[首次健康检查]
C --> D{检查成功?}
D --> |是| E[标记为健康]
D --> |否| F[等待30秒]
F --> G{重试次数<3?}
G --> |是| C
G --> |否| H[标记为不健康]
E --> I[每30秒定期检查]
I --> C
```

### 健康检查端点

- **检查地址**: `http://localhost:5030/health`
- **检查方式**: HTTP GET请求
- **期望响应**: 成功状态码（200+）

**节来源**
- [Dockerfile](file://Dockerfile#L40-L42)

## 故障排除指南

### 常见问题及解决方案

#### 1. 密钥获取失败

**问题症状**: 容器启动但无法解密数据
**解决方案**:
- 确保在宿主机上正确获取密钥
- 验证密钥格式和有效性
- 检查环境变量配置

#### 2. 数据目录挂载错误

**问题症状**: 容器内无法访问微信数据
**解决方案**:
```bash
# 检查宿主机数据目录权限
ls -la /path/to/your/wechat/data

# 确保目录存在且可读
mkdir -p /path/to/your/wechat/data
chmod 755 /path/to/your/wechat/data
```

#### 3. 端口冲突

**问题症状**: 容器启动失败，端口被占用
**解决方案**:
```bash
# 查找占用端口的进程
netstat -tulpn | grep :5030

# 修改docker run命令中的主机端口
docker run -p 8080:5030 ...
```

#### 4. 权限问题

**问题症状**: 容器内文件写入失败
**解决方案**:
```bash
# 检查容器用户权限
docker exec chatlog id

# 检查数据目录权限
docker exec chatlog ls -la /app/data
```

### 调试命令

```bash
# 查看容器日志
docker logs chatlog

# 进入容器调试
docker exec -it chatlog bash

# 检查容器健康状态
docker inspect --format='{{.State.Health}}' chatlog
```

## 最佳实践建议

### 安全配置

1. **使用非root用户运行**
   - 容器自动使用chatlog用户
   - 避免特权模式运行

2. **最小化权限原则**
   - 只挂载必要的数据目录
   - 避免暴露敏感端口

### 性能优化

1. **资源限制**
```yaml
services:
  chatlog:
    mem_limit: 512m
    cpu_quota: 100000
    cpu_period: 100000
```

2. **存储优化**
   - 使用SSD存储微信数据
   - 定期清理临时文件

### 监控和维护

1. **健康检查监控**
   - 定期检查容器健康状态
   - 设置告警机制

2. **日志管理**
```bash
# 设置日志轮转
docker update --log-opt max-size=10m --log-opt max-file=3 chatlog
```

3. **备份策略**
   - 定期备份微信数据目录
   - 备份解密后的数据库文件

### 生产环境部署

```yaml
version: '3.8'
services:
  chatlog:
    image: sjzar/chatlog:latest
    restart: unless-stopped
    ports:
      - "5030:5030"
    environment:
      - TZ=Asia/Shanghai
      - CHATLOG_DATA_DIR=/app/data
      - CHATLOG_WORK_DIR=/app/work
      - CHATLOG_AUTO_DECRYPT=true
    volumes:
      - "/path/to/your/wechat/data:/app/data"
      - "work-dir:/app/work"
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5030/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

通过遵循这些最佳实践，可以确保chatlog容器在生产环境中稳定、安全地运行。