# Docker Compose部署指南

<cite>
**本文档引用的文件**
- [docker-compose.yml](file://docker-compose.yml)
- [Dockerfile](file://Dockerfile)
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh)
- [README.md](file://README.md)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go)
- [internal/chatlog/conf/tui.go](file://internal/chatlog/conf/tui.go)
- [cmd/chatlog/cmd_server.go](file://cmd/chatlog/cmd_server.go)
</cite>

## 目录
1. [简介](#简介)
2. [Docker Compose版本选择](#docker-compose版本选择)
3. [服务配置详解](#服务配置详解)
4. [环境变量配置](#环境变量配置)
5. [存储卷配置](#存储卷配置)
6. [完整部署示例](#完整部署示例)
7. [配置优化建议](#配置优化建议)
8. [故障排除指南](#故障排除指南)

## 简介

本指南详细介绍了如何使用Docker Compose部署WeChat日志处理服务（chatlog）。chatlog是一个强大的聊天记录处理工具，支持从本地数据库文件中获取聊天数据，兼容Windows和macOS系统，支持微信3.x/4.x版本，并提供HTTP API服务、终端UI界面等多种使用方式。

## Docker Compose版本选择

### 版本3.8的重要性

```yaml
version: '3.8'
```

**选择原因：**
- **兼容性**：3.8版本提供了稳定的特性集，确保与大多数Docker环境兼容
- **功能支持**：包含所需的网络、存储卷和健康检查功能
- **性能优化**：相比早期版本，3.8提供了更好的资源管理和性能优化
- **社区支持**：广泛采用的版本，拥有丰富的文档和社区支持

**版本对比：**
- **3.7**：缺少某些高级功能
- **3.8**：推荐版本，平衡了功能和兼容性
- **3.9+**：可能在某些老旧环境中不兼容

## 服务配置详解

### chatlog服务配置

```yaml
services:
  chatlog:
    image: sjzar/chatlog:latest
    restart: unless-stopped
    ports:
      - "5030:5030"
```

#### image镜像配置

**镜像来源：**
- 默认使用官方镜像：`sjzar/chatlog:latest`
- 可选镜像源：`ghcr.io/sjzar/chatlog:latest`（GitHub Container Registry）

**镜像特点：**
- 基于Debian 12 Slim，体积小且安全
- 包含必要的依赖和工具
- 支持多架构（amd64、arm64等）

#### restart重启策略

```yaml
restart: unless-stopped
```

**策略说明：**
- **unless-stopped**：容器在意外停止时自动重启，但在Docker守护进程重启时保持停止状态
- **优势**：提供高可用性，同时避免在系统重启时自动启动
- **适用场景**：生产环境部署的理想选择

#### 端口映射配置

```yaml
ports:
  - "5030:5030"
```

**端口映射机制：**
- **主机端口：容器端口**格式
- **5030端口**：默认HTTP服务端口
- **灵活性**：可根据需要修改为主机上的其他端口

**端口配置示例：**
```yaml
ports:
  - "8080:5030"  # 将主机8080端口映射到容器5030端口
  - "5031:5030"  # 多个端口映射
```

## 环境变量配置

### 核心环境变量

```yaml
environment:
  - TZ=Asia/Shanghai
  - CHATLOG_DATA_DIR=/app/data
  - CHATLOG_WORK_DIR=/app/work
```

#### 时区设置（TZ）

**配置值：** `TZ=Asia/Shanghai`
**作用：**
- 确保容器内的时间与宿主机一致
- 影响日志时间和API响应时间戳
- 支持全球时区设置

#### 数据目录配置

**变量：** `CHATLOG_DATA_DIR=/app/data`
**用途：**
- 指定微信本地数据目录的挂载点
- 容器内默认路径为`/app/data`
- 用于存放解密后的数据库文件

#### 工作目录配置

**变量：** `CHATLOG_WORK_DIR=/app/work`
**用途：**
- 存储已解密的数据库文件
- 缓存和临时文件存储
- 持久化配置文件保存

### 可选环境变量

```yaml
# # 微信平台类型，可选：windows, darwin
# - CHATLOG_PLATFORM=${CHATLOG_PLATFORM}
# # 微信版本，可选：3, 4
# - CHATLOG_VERSION=${CHATLOG_VERSION}
# # 微信数据密钥
# - CHATLOG_DATA_KEY=${CHATLOG_DATA_KEY}
# # 微信图片密钥
# - CHATLOG_IMG_KEY=${CHATLOG_IMG_KEY}
# # 服务地址
# - CHATLOG_HTTP_ADDR=${CHATLOG_HTTP_ADDR}
# # 是否自动解密
# - CHATLOG_AUTO_DECRYPT=${CHATLOG_AUTO_DECRYPT}
```

**使用说明：**
- 注释掉的变量需要根据实际情况取消注释
- 使用环境变量可以避免硬编码敏感信息
- 支持动态配置，便于CI/CD部署

## 存储卷配置

### 数据目录挂载

```yaml
volumes:
  - "/path/to/your/wechat/data:/app/data"
```

**挂载机制：**
- **宿主机路径：容器路径**格式
- **数据持久化**：确保解密数据不会随容器删除而丢失
- **跨平台支持**：适用于Windows、macOS和Linux系统

**平台特定路径示例：**

**Windows系统：**
```yaml
volumes:
  - "C:\\Users\\Username\\Documents\\WeChat Files:/app/data"
```

**macOS系统：**
```yaml
volumes:
  - "/Users/username/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files:/app/data"
```

**Linux系统：**
```yaml
volumes:
  - "/home/username/.local/share/WeChatFiles:/app/data"
```

### 工作目录命名卷

```yaml
volumes:
  - "work-dir:/app/work"
```

**命名卷优势：**
- **数据持久化**：即使删除容器，数据仍然保留
- **跨容器共享**：多个容器可以共享同一个命名卷
- **易于管理**：通过`docker volume ls`查看和管理

### 顶级卷配置

```yaml
volumes:
  work-dir:
    driver: local
```

**本地驱动说明：**
- **driver: local**：使用Docker本地存储驱动
- **性能**：提供最佳I/O性能
- **兼容性**：与所有Docker环境兼容
- **管理**：通过Docker命令进行生命周期管理

## 完整部署示例

### 基础配置示例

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

### 生产环境配置示例

```yaml
version: '3.8'

services:
  chatlog:
    image: sjzar/chatlog:latest
    restart: unless-stopped
    ports:
      - "8080:5030"
    environment:
      - TZ=Asia/Shanghai
      - CHATLOG_DATA_DIR=/app/data
      - CHATLOG_WORK_DIR=/app/work
      - CHATLOG_PLATFORM=windows
      - CHATLOG_VERSION=4
      - CHATLOG_DATA_KEY=${CHATLOG_DATA_KEY}
      - CHATLOG_IMG_KEY=${CHATLOG_IMG_KEY}
      - CHATLOG_AUTO_DECRYPT=true
    volumes:
      - "/mnt/wechat-data:/app/data"
      - "chatlog-work:/app/work"
    networks:
      - chatlog-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5030/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - chatlog
    networks:
      - chatlog-network

volumes:
  chatlog-work:
    driver: local
  nginx-cache:
    driver: local

networks:
  chatlog-network:
    driver: bridge
```

### Docker Compose命令

```bash
# 启动服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f chatlog

# 停止服务
docker-compose down

# 更新服务
docker-compose pull
docker-compose up -d
```

## 配置优化建议

### 性能优化

1. **CPU和内存限制**
```yaml
services:
  chatlog:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '1.0'
          memory: 1G
```

2. **存储优化**
```yaml
volumes:
  work-dir:
    driver: local
    driver_opts:
      type: tmpfs
      device: tmpfs
      o: size=1g
```

### 安全配置

1. **用户权限**
```yaml
services:
  chatlog:
    user: "1000:1000"
    read_only: true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
```

2. **网络隔离**
```yaml
networks:
  default:
    driver: bridge
    internal: true
```

### 监控配置

```yaml
services:
  chatlog:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:5030/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

## 故障排除指南

### 常见问题及解决方案

#### 1. 端口冲突

**问题症状：**
```
Error response from daemon: driver failed programming external connectivity on endpoint chatlog
```

**解决方案：**
```bash
# 检查端口占用
netstat -tulpn | grep 5030

# 修改docker-compose.yml中的端口映射
ports:
  - "8080:5030"  # 使用不同的主机端口
```

#### 2. 权限问题

**问题症状：**
```
Permission denied: '/app/data'
```

**解决方案：**
```bash
# 检查目录权限
ls -la /path/to/your/wechat/data

# 修改权限（临时解决方案）
chmod -R 755 /path/to/your/wechat/data

# 永久解决方案（在docker-compose.yml中）
services:
  chatlog:
    user: "1000:1000"
```

#### 3. 数据卷问题

**问题症状：**
```
Cannot start service chatlog: Mounts denied
```

**解决方案：**
```bash
# 检查Docker Desktop设置（Windows/macOS）
# 确保共享驱动器已启用

# 重新创建命名卷
docker volume rm work-dir
docker volume create work-dir

# 清理并重建
docker-compose down -v
docker-compose up -d
```

#### 4. 密钥获取失败

**问题症状：**
```
Failed to get decryption keys
```

**解决方案：**
```bash
# 在宿主机上先获取密钥
docker run --rm -it \
  -v /path/to/your/wechat/data:/app/data \
  sjzar/chatlog:latest key

# 然后使用获取的密钥启动服务
docker run --rm -d \
  -p 5030:5030 \
  -v /path/to/your/wechat/data:/app/data \
  -e CHATLOG_DATA_KEY=your_data_key \
  -e CHATLOG_IMG_KEY=your_img_key \
  sjzar/chatlog:latest
```

### 日志诊断

```bash
# 查看容器日志
docker-compose logs chatlog

# 实时跟踪日志
docker-compose logs -f chatlog

# 检查容器状态
docker-compose ps

# 进入容器调试
docker-compose exec chatlog bash
```

### 健康检查

```bash
# 检查服务健康状态
curl http://localhost:5030/health

# 查看Docker健康检查状态
docker inspect --format='{{.State.Health}}' chatlog_container_name
```

## 结论

本Docker Compose部署指南提供了完整的chatlog服务部署方案，涵盖了从基础配置到高级优化的各个方面。通过合理配置环境变量、存储卷和网络设置，可以构建一个稳定、安全、高性能的聊天记录处理服务。

**关键要点：**
- 使用版本3.8确保兼容性和稳定性
- 正确配置数据和工作目录挂载
- 根据实际需求调整环境变量
- 实施适当的监控和日志记录
- 定期更新镜像和配置

遵循本指南的最佳实践，您可以成功部署并维护一个可靠的chatlog服务，为您的聊天数据分析需求提供强有力的支持。