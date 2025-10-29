# Docker运行命令指南

<cite>
**本文档中引用的文件**
- [README.md](file://README.md)
- [Dockerfile](file://Dockerfile)
- [docker-compose.yml](file://docker-compose.yml)
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh)
- [cmd/chatlog/cmd_key.go](file://cmd/chatlog/cmd_key.go)
- [internal/chatlog/conf/conf.go](file://internal/chatlog/conf/conf.go)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go)
- [pkg/config/default.go](file://pkg/config/default.go)
- [pkg/config/types.go](file://pkg/config/types.go)
</cite>

## 目录
1. [概述](#概述)
2. [前置要求](#前置要求)
3. [基本Docker运行命令](#基本docker运行命令)
4. [详细参数解析](#详细参数解析)
5. [环境变量配置](#环境变量配置)
6. [卷挂载详解](#卷挂载详解)
7. [用户权限管理](#用户权限管理)
8. [运行命令变体](#运行命令变体)
9. [故障排除](#故障排除)
10. [最佳实践](#最佳实践)

## 概述

由于Docker容器的隔离特性，微信日志处理工具（chatlog）在容器环境中无法直接获取微信数据密钥。因此，在使用Docker部署之前，必须在宿主机上预先获取Data Key和Image Key，并通过环境变量或配置文件传递给容器。

本指南将详细介绍如何正确配置和运行chatlog的Docker容器，包括完整的`docker run`命令模板、参数说明、环境变量配置以及各种使用场景下的运行命令变体。

## 前置要求

### 密钥获取

在开始Docker部署之前，必须在宿主机上获取必要的密钥信息：

```bash
# 在宿主机上运行获取密钥
chatlog key
```

该命令将输出类似以下内容：
```
Data Key: [c0163e***ac3dc6]
Image Key: [38636***653361]
```

### 镜像准备

chatlog提供了两个镜像源，您可以选择其中一个：

**Docker Hub**:
```bash
docker pull sjzar/chatlog:latest
```

**GitHub Container Registry (ghcr)**:
```bash
docker pull ghcr.io/sjzar/chatlog:latest
```

## 基本Docker运行命令

### 最简运行命令

```bash
docker run -d \
  --name chatlog \
  -p 5030:5030 \
  -v /path/to/your/wechat/data:/app/data \
  sjzar/chatlog:latest
```

### 完整运行命令模板

```bash
docker run -d \
  --name chatlog \
  -p 5030:5030 \
  -v /path/to/your/wechat/data:/app/data \
  -v work-dir:/app/work \
  -e TZ=Asia/Shanghai \
  -e CHATLOG_DATA_KEY=your_data_key \
  -e CHATLOG_IMG_KEY=your_image_key \
  -e CHATLOG_DATA_DIR=/app/data \
  -e CHATLOG_WORK_DIR=/app/work \
  sjzar/chatlog:latest
```

**节来源**
- [README.md](file://README.md#L85-L105)
- [Dockerfile](file://Dockerfile#L1-L45)

## 详细参数解析

### 容器运行模式参数

#### `-d` 后台运行模式
- **作用**: 以后台模式运行容器，使容器在后台持续运行
- **原理**: 将容器进程与当前终端分离，允许用户断开连接后容器继续运行
- **优势**: 便于长期稳定运行服务，避免终端占用

#### `--name chatlog` 指定容器名称
- **作用**: 为容器指定一个易于识别的名称
- **优势**: 
  - 方便后续管理操作（如`docker stop chatlog`）
  - 提高命令可读性
  - 便于与其他容器区分

### 端口映射参数

#### `-p 5030:5030` 端口映射
```bash
-p 主机端口:容器端口
```

- **原理**: 实现宿主机与容器之间的网络通信
- **具体说明**:
  - `5030` 是容器内部HTTP服务的监听端口
  - 第一个`5030`是宿主机端口，可以自定义（如`8080:5030`）
  - 端口映射允许外部访问容器内的HTTP服务
- **可自定义性**: 可以将宿主机端口改为任意可用端口，如`8080:5030`、`5031:5030`

### 卷挂载参数

#### `-v /path/to/your/wechat/data:/app/data` 数据卷挂载
- **关键作用**: 将宿主机的微信数据目录挂载到容器内
- **映射关系**: `/path/to/your/wechat/data` (宿主机) ↔ `/app/data` (容器内)
- **必要性**: 这是访问微信聊天数据的唯一途径
- **数据持久化**: 容器停止后数据仍然保留在宿主机

#### `-v work-dir:/app/work` 工作目录挂载
- **作用**: 挂载工作目录用于保存解密后的数据库文件
- **默认位置**: `/app/work` (容器内)
- **数据持久化**: 避免重复解密过程

**节来源**
- [Dockerfile](file://Dockerfile#L35-L40)
- [docker-compose.yml](file://docker-compose.yml#L25-L35)

## 环境变量配置

### 时区设置 (`TZ`)

```bash
-e TZ=Asia/Shanghai
```

- **作用**: 设置容器内的时区
- **默认值**: 容器内默认时区可能与宿主机不同
- **推荐值**: 根据您的地理位置设置合适的时区
- **常见选项**:
  - `Asia/Shanghai` (中国标准时间)
  - `UTC` (协调世界时)
  - `Europe/London` (英国时间)
  - `America/New_York` (美国东部时间)

### 数据密钥环境变量

#### `CHATLOG_DATA_KEY`
```bash
-e CHATLOG_DATA_KEY=c0163e***ac3dc6
```
- **作用**: 设置微信数据解密密钥
- **获取方式**: 通过`chatlog key`命令获取
- **必需性**: 必须设置，否则无法解密微信数据

#### `CHATLOG_IMG_KEY`
```bash
-e CHATLOG_IMG_KEY=38636***653361
```
- **作用**: 设置微信图片解密密钥
- **获取方式**: 通过`chatlog key`命令获取
- **必需性**: 必须设置，否则无法解密图片数据

### 目录配置环境变量

#### `CHATLOG_DATA_DIR`
```bash
-e CHATLOG_DATA_DIR=/app/data
```
- **默认值**: `/app/data`
- **作用**: 指定数据目录位置
- **可覆盖性**: 可以修改为其他路径，但需要同步更新卷挂载

#### `CHATLOG_WORK_DIR`
```bash
-e CHATLOG_WORK_DIR=/app/work
```
- **默认值**: `/app/work`
- **作用**: 指定工作目录位置
- **可覆盖性**: 可以修改为其他路径，但需要同步更新卷挂载

### 服务配置环境变量

#### `CHATLOG_HTTP_ADDR`
```bash
-e CHATLOG_HTTP_ADDR=0.0.0.0:5030
```
- **默认值**: `0.0.0.0:5030`
- **作用**: 设置HTTP服务监听地址和端口
- **可覆盖性**: 可以修改为其他地址和端口组合

**节来源**
- [Dockerfile](file://Dockerfile#L35-L40)
- [internal/chatlog/conf/server.go](file://internal/chatlog/conf/server.go#L8-L20)

## 卷挂载详解

### 数据目录挂载 (`/path/to/your/wechat/data:/app/data`)

#### 映射关系
- **宿主机路径**: `/path/to/your/wechat/data`
- **容器内路径**: `/app/data`
- **映射原理**: 文件系统级别的直接映射

#### 挂载的重要性
1. **数据访问**: 容器无法直接访问宿主机文件系统，必须通过挂载访问
2. **数据持久化**: 容器停止后数据仍然保留在宿主机
3. **性能优化**: 直接文件系统访问，避免数据传输开销

#### 路径配置建议
- **Windows系统**: `C:\Users\YourName\AppData\Roaming\Tencent\WeChat\`
- **macOS系统**: `~/Library/Containers/com.tencent.xinWeChat/Data/Documents/`
- **Linux系统**: `~/.local/share/Tencent/WeChat/`

### 工作目录挂载 (`work-dir:/app/work`)

#### 用途说明
- **解密缓存**: 存储解密后的数据库文件
- **性能提升**: 避免重复解密相同数据
- **临时文件**: 存放处理过程中的临时文件

#### 挂载策略
- **命名卷**: 使用`work-dir`命名卷实现数据持久化
- **自动清理**: 容器停止时不会删除卷中的数据
- **跨容器共享**: 可以被多个容器共享使用

**节来源**
- [Dockerfile](file://Dockerfile#L35-L40)
- [docker-compose.yml](file://docker-compose.yml#L25-L35)

## 用户权限管理

### 容器内用户机制

Dockerfile中定义了专门的用户组和用户：

```dockerfile
ENV PUID=1000 PGID=1000
RUN groupadd -r -g ${PGID} chatlog && \
    useradd -r -u ${PUID} -g chatlog -m -d /home/chatlog chatlog
```

#### 用户组和用户信息
- **用户组**: `chatlog` (GID=1000)
- **用户**: `chatlog` (UID=1000)
- **主目录**: `/home/chatlog`

### 权限管理脚本

入口点脚本实现了自动权限调整：

```bash
#!/bin/sh
if [ "$(id -u)" = '0' ]; then
  PUID=${PUID:-1000}
  PGID=${PGID:-1000}
  
  DATA_DIRS="/app /usr/local/bin"
  for DIR in ${DATA_DIRS}; do
    if [ -d "$DIR" ]; then
      chown -R "${PUID}:${PGID}" "$DIR" || true
    fi
  done
  
  exec gosu "${PUID}:${PGID}" "$@"
else
  exec "$@"
fi
```

#### 权限管理原理
1. **检测运行用户**: 判断是否以root用户运行
2. **设置默认UID/GID**: 默认为1000:1000
3. **递归更改所有权**: 将指定目录的所有权更改为容器用户
4. **切换用户执行**: 使用gosu切换到容器用户执行命令

### 自定义用户权限

#### 修改用户ID
```bash
docker run -d \
  --name chatlog \
  -e PUID=1001 \
  -e PGID=1001 \
  ...
```

#### 挂载权限保持
```bash
docker run -d \
  --name chatlog \
  -v /path/to/your/wechat/data:/app/data:ro \
  ...
```

**节来源**
- [Dockerfile](file://Dockerfile#L10-L15)
- [script/docker-entrypoint.sh](file://script/docker-entrypoint.sh#L1-L21)

## 运行命令变体

### 基础配置变体

#### 自定义端口映射
```bash
# 将宿主机的8080端口映射到容器的5030端口
docker run -d \
  --name chatlog \
  -p 8080:5030 \
  -v /path/to/your/wechat/data:/app/data \
  sjzar/chatlog:latest
```

#### 自定义数据目录
```bash
docker run -d \
  --name chatlog \
  -p 5030:5030 \
  -v /custom/wechat/path:/app/data \
  -e CHATLOG_DATA_DIR=/custom/wechat/path \
  sjzar/chatlog:latest
```

### 高级配置变体

#### 完整配置示例
```bash
docker run -d \
  --name chatlog \
  -p 5030:5030 \
  -v /path/to/your/wechat/data:/app/data \
  -v work-dir:/app/work \
  -e TZ=Asia/Shanghai \
  -e CHATLOG_DATA_KEY=c0163e***ac3dc6 \
  -e CHATLOG_IMG_KEY=38636***653361 \
  -e CHATLOG_DATA_DIR=/app/data \
  -e CHATLOG_WORK_DIR=/app/work \
  -e CHATLOG_HTTP_ADDR=0.0.0.0:5030 \
  sjzar/chatlog:latest
```

#### 生产环境配置
```bash
docker run -d \
  --name chatlog \
  --restart unless-stopped \
  -p 5030:5030 \
  -v /data/wechat:/app/data \
  -v chatlog-work:/app/work \
  -e TZ=Asia/Shanghai \
  -e CHATLOG_DATA_KEY=${WECHAT_DATA_KEY} \
  -e CHATLOG_IMG_KEY=${WECHAT_IMG_KEY} \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  sjzar/chatlog:latest
```

### Docker Compose配置

#### 基础compose配置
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
      - CHATLOG_DATA_KEY=${CHATLOG_DATA_KEY}
      - CHATLOG_IMG_KEY=${CHATLOG_IMG_KEY}
      - CHATLOG_DATA_DIR=/app/data
      - CHATLOG_WORK_DIR=/app/work
    volumes:
      - "/path/to/your/wechat/data:/app/data"
      - "work-dir:/app/work"
volumes:
  work-dir:
    driver: local
```

#### 高级compose配置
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
      - CHATLOG_DATA_KEY=${CHATLOG_DATA_KEY}
      - CHATLOG_IMG_KEY=${CHATLOG_IMG_KEY}
      - CHATLOG_DATA_DIR=/app/data
      - CHATLOG_WORK_DIR=/app/work
      - CHATLOG_HTTP_ADDR=0.0.0.0:5030
    volumes:
      - "/data/wechat:/app/data"
      - "chatlog-work:/app/work"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5030/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
volumes:
  chatlog-work:
    driver: local
```

**节来源**
- [docker-compose.yml](file://docker-compose.yml#L1-L39)
- [Dockerfile](file://Dockerfile#L35-L40)

## 故障排除

### 常见问题及解决方案

#### 1. 密钥获取失败
**问题**: 容器启动后无法获取微信数据
**原因**: 容器隔离导致无法访问微信进程
**解决方案**: 
- 在宿主机上运行`chatlog key`获取密钥
- 将密钥通过环境变量传递给容器

#### 2. 权限错误
**问题**: 容器无法访问微信数据目录
**原因**: 文件权限不足或用户ID不匹配
**解决方案**:
```bash
# 检查目录权限
ls -la /path/to/your/wechat/data

# 修改权限（在宿主机上执行）
chmod -R 755 /path/to/your/wechat/data
chown -R 1000:1000 /path/to/your/wechat/data
```

#### 3. 端口冲突
**问题**: 端口5030已被占用
**解决方案**:
```bash
# 使用其他端口
docker run -d \
  --name chatlog \
  -p 8080:5030 \
  ...
```

#### 4. 时区问题
**问题**: 时间显示不正确
**解决方案**:
```bash
# 设置正确的时区
docker run -d \
  --name chatlog \
  -e TZ=Asia/Shanghai \
  ...
```

### 调试命令

#### 查看容器日志
```bash
docker logs chatlog
```

#### 进入容器调试
```bash
docker exec -it chatlog /bin/bash
```

#### 检查容器状态
```bash
docker ps -a
docker inspect chatlog
```

## 最佳实践

### 安全考虑
1. **密钥管理**: 使用环境变量或密钥管理系统存储敏感信息
2. **网络隔离**: 考虑使用Docker网络限制容器访问
3. **定期更新**: 及时更新容器镜像以获得安全补丁

### 性能优化
1. **资源限制**: 为容器设置合理的CPU和内存限制
2. **存储优化**: 使用SSD存储微信数据目录
3. **缓存策略**: 合理配置工作目录挂载

### 监控和维护
1. **健康检查**: 配置健康检查确保服务正常运行
2. **日志管理**: 配置日志轮转防止磁盘空间耗尽
3. **备份策略**: 定期备份微信数据和配置文件

### 部署建议
1. **生产环境**: 使用Docker Compose管理复杂配置
2. **开发环境**: 使用简单命令快速启动测试
3. **监控集成**: 集成监控系统及时发现异常

通过遵循本指南，您可以成功部署和运行chatlog的Docker容器，充分利用其强大的微信数据处理能力。记住始终在宿主机上获取密钥，并正确配置卷挂载和环境变量，以确保容器能够正常访问和处理微信数据。