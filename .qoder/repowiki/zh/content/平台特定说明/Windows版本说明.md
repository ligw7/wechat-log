# Windows版本说明

<cite>
**本文档中引用的文件**
- [detector_windows.go](file://internal/wechat/process/windows/detector_windows.go)
- [detector.go](file://internal/wechat/process/windows/detector.go)
- [process.go](file://internal/wechat/model/process.go)
- [style_windows.go](file://internal/ui/style/style_windows.go)
- [style.go](file://internal/ui/style/style.go)
- [cmd_server.go](file://cmd/chatlog/cmd_server.go)
- [v3_windows.go](file://internal/wechat/key/windows/v3_windows.go)
- [v4_windows.go](file://internal/wechat/key/windows/v4_windows.go)
- [os_windows.go](file://pkg/util/os_windows.go)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [Windows终端推荐](#windows终端推荐)
3. [核心架构概述](#核心架构概述)
4. [进程检测机制](#进程检测机制)
5. [Windows特有实现](#windows特有实现)
6. [环境准备指南](#环境准备指南)
7. [故障排除](#故障排除)
8. [最佳实践](#最佳实践)

## 简介

本项目是一个跨平台的微信聊天记录分析工具，专门为Windows平台提供了优化的实现方案。Windows平台具有独特的系统特性，包括文件路径前缀、进程访问权限限制以及终端显示问题等挑战。本文档将详细介绍如何在Windows环境下正确使用本工具，并深入分析其核心实现原理。

## Windows终端推荐

### 为什么推荐使用Windows Terminal

在Windows平台上运行TUI（文本用户界面）应用程序时，传统命令提示符（CMD）经常会出现花屏、乱码或字符显示异常的问题。这是由于Windows Terminal采用了现代化的渲染引擎和更好的Unicode支持。

#### 主要优势对比

| 特性 | Windows Terminal | 传统CMD | PowerShell |
|------|------------------|---------|------------|
| Unicode支持 | 完整支持 | 有限支持 | 中等支持 |
| 字体渲染 | 高质量渲染 | 低质量渲染 | 中等质量 |
| 性能 | 优秀 | 较差 | 中等 |
| 颜色支持 | 完整24位色 | 有限色深 | 中等色深 |
| 终端兼容性 | 最佳 | 差 | 中等 |

#### 推荐配置

1. **安装Windows Terminal**
   - 从Microsoft Store安装最新版本
   - 或通过PowerShell安装：`winget install Microsoft.WindowsTerminal`

2. **字体配置**
   - 推荐使用等宽字体：Cascadia Code、Consolas、Fira Code
   - 在设置中启用"Use font ligatures"

3. **颜色主题**
   - 选择支持高对比度的主题
   - 确保背景色与前景色有足够的对比度

**节来源**
- [README.md](file://README.md#L85-L87)

## 核心架构概述

```mermaid
graph TB
subgraph "Windows平台架构"
UI[TUI界面层]
Process[进程检测器]
Key[密钥提取器]
Database[数据库访问]
end
subgraph "核心组件"
Detector[Windows检测器]
Style[样式管理器]
Util[工具函数]
end
subgraph "系统接口"
Gopsutil[gopsutil库]
WinAPI[Windows API]
FileSystem[文件系统]
end
UI --> Process
Process --> Key
Key --> Database
Process --> Detector
UI --> Style
Detector --> Util
Detector --> Gopsutil
Key --> WinAPI
Process --> FileSystem
```

**图表来源**
- [detector.go](file://internal/wechat/process/windows/detector.go#L1-L102)
- [style_windows.go](file://internal/ui/style/style_windows.go#L1-L82)

## 进程检测机制

### initializeProcessInfo函数详解

Windows平台的进程检测是整个系统的核心功能之一。`initializeProcessInfo`函数通过gopsutil库枚举微信进程的打开文件，根据数据库文件路径反向推导出用户数据目录和账号名称。

#### 函数工作流程

```mermaid
flowchart TD
Start([开始进程信息初始化]) --> GetFiles["获取进程打开文件列表"]
GetFiles --> CheckVersion{"检查微信版本"}
CheckVersion --> |V3| SetV3Path["设置V3数据库路径"]
CheckVersion --> |V4| SetV4Path["设置V4数据库路径"]
SetV3Path --> LoopFiles["遍历文件列表"]
SetV4Path --> LoopFiles
LoopFiles --> CheckSuffix{"检查文件路径后缀"}
CheckSuffix --> |匹配| RemovePrefix["移除\\?\\前缀"]
CheckSuffix --> |不匹配| NextFile["下一个文件"]
RemovePrefix --> SplitPath["分割路径"]
SplitPath --> ValidateParts{"验证路径部件数量"}
ValidateParts --> |有效| ExtractInfo["提取数据目录和账号"]
ValidateParts --> |无效| LogDebug["记录调试日志"]
ExtractInfo --> SetStatus["设置进程状态为在线"]
LogDebug --> NextFile
SetStatus --> Return([返回成功])
NextFile --> MoreFiles{"还有文件?"}
MoreFiles --> |是| LoopFiles
MoreFiles --> |否| Return
```

**图表来源**
- [detector_windows.go](file://internal/wechat/process/windows/detector_windows.go#L12-L47)

#### 关键实现细节

1. **Windows路径前缀处理**
   - 微软文件系统使用`\\?\`前缀表示长路径
   - 函数通过`filePath[4:]`移除前缀，获得实际路径

2. **版本差异处理**
   - **微信V3**: 数据库文件路径为`Msg\Misc.db`
   - **微信V4**: 数据库文件路径为`db_storage\session\session.db`

3. **路径解析逻辑**
   - V3版本：`parts[len(parts)-3]`提取账号名
   - V4版本：`parts[len(parts)-4]`提取账号名
   - 数据目录通过路径拼接获得

**节来源**
- [detector_windows.go](file://internal/wechat/process/windows/detector_windows.go#L12-L47)

## Windows特有实现

### 样式系统差异

Windows平台实现了专门的样式系统，与Unix/Linux系统形成对比。

#### 样式常量定义

| 组件类型 | Windows值 | Unix值 | 说明 |
|----------|-----------|--------|------|
| 对勾符号 | `[green::]●[-::]` | `✅` | 绿色圆点符号 |
| 错误符号 | `[red::]●[-::]` | `❌` | 红色圆点符号 |
| 进度条 | `▉` | `█` | 实心块字符 |
| 背景色 | `tview.Styles.PrimitiveBackgroundColor` | `tcell.NewRGBColor(5,5,5)` | 不同的颜色系统 |

#### 颜色方案对比

```mermaid
graph LR
subgraph "Windows颜色方案"
WGreen[SpringGreen]
WGray[Gray]
WRed[Red]
WLime[Lime]
end
subgraph "Unix颜色方案"
UGreen[MediumSeaGreen]
USilver[Silver]
URed[DarkRed]
ULime[95,215,0]
end
WGreen --> UGreen
WGray --> USilver
WRed --> URed
WLime --> ULime
```

**图表来源**
- [style_windows.go](file://internal/ui/style/style_windows.go#L15-L43)
- [style.go](file://internal/ui/style/style.go#L15-L42)

### 内存访问权限

Windows平台的内存访问需要特殊的权限处理：

#### 权限要求

1. **进程访问权限**
   - `PROCESS_QUERY_INFORMATION`: 查询进程信息
   - `PROCESS_VM_READ`: 读取虚拟内存
   - `PROCESS_VM_WRITE`: 写入虚拟内存（密钥提取）

2. **管理员权限**
   - 某些场景需要管理员权限
   - 用于访问受保护的进程内存

**节来源**
- [v3_windows.go](file://internal/wechat/key/windows/v3_windows.go#L30-L35)
- [v4_windows.go](file://internal/wechat/key/windows/v4_windows.go#L25-L30)

## 环境准备指南

### 系统要求

1. **操作系统**
   - Windows 10 Version 1809或更高版本
   - Windows 11（推荐）
   - 支持WSL 2（可选）

2. **硬件要求**
   - 至少4GB RAM
   - 2GB可用磁盘空间
   - 支持64位或32位架构

### 安装步骤

#### 1. 安装Windows Terminal

```powershell
# 从Microsoft Store安装
winget install Microsoft.WindowsTerminal

# 或手动下载安装包
```

#### 2. 配置环境变量

```powershell
# 添加到PATH环境变量
$env:PATH += ";C:\path\to\chatlog"

# 永久设置
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\path\to\chatlog", "User")
```

#### 3. 权限配置

```powershell
# 以管理员身份运行PowerShell
Start-Process powershell -Verb RunAs

# 设置执行策略（如果需要）
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 启动服务前的准备

#### 1. 检查微信进程状态

```powershell
# 检查微信是否正在运行
Get-Process WeChat -ErrorAction SilentlyContinue
Get-Process Weixin -ErrorAction SilentlyContinue
```

#### 2. 验证文件访问权限

```powershell
# 检查数据目录权限
$dataDir = "$env:APPDATA\WeChat Files"
Test-Path $dataDir
Get-Acl $dataDir
```

#### 3. 网络配置

```powershell
# 检查防火墙设置
netsh advfirewall firewall show rule name=all | Select-String -Pattern "chatlog"

# 配置防火墙规则（如需要）
netsh advfirewall firewall add rule name="chatlog" dir=in action=allow program="C:\path\to\chatlog.exe"
```

**节来源**
- [cmd_server.go](file://cmd/chatlog/cmd_server.go#L1-L79)

## 故障排除

### 常见问题及解决方案

#### 1. TUI界面显示问题

**症状**: 花屏、乱码、字符显示异常

**原因**: 传统命令提示符不支持现代Unicode字符

**解决方案**:
```powershell
# 使用Windows Terminal
wt.exe chatlog

# 或设置正确的控制台模式
chcp 65001  # UTF-8编码
```

#### 2. 进程访问被拒绝

**症状**: `获取进程信息失败`错误

**原因**: 权限不足或防病毒软件阻止

**解决方案**:
```powershell
# 以管理员身份运行
Start-Process chatlog -Verb RunAs

# 暂时禁用防病毒软件（谨慎操作）
```

#### 3. 密钥提取失败

**症状**: 无法获取数据密钥

**原因**: 微信版本更新导致算法变化

**解决方案**:
```powershell
# 检查微信版本
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\WeChat" -ErrorAction SilentlyContinue

# 更新到最新版本
```

#### 4. 数据库连接失败

**症状**: 无法连接到微信数据库

**原因**: 数据库文件被锁定或损坏

**解决方案**:
```powershell
# 关闭微信再尝试
Stop-Process -Name WeChat -Force
Stop-Process -Name Weixin -Force

# 检查文件权限
icacls "$env:APPDATA\WeChat Files" /grant "%USERNAME%:(OI)(CI)F"
```

### 调试信息收集

#### 启用详细日志

```powershell
# 设置环境变量
$env:DEBUG = "true"
$env:LOG_LEVEL = "debug"

# 运行程序
chatlog --debug
```

#### 系统信息收集

```powershell
# 收集系统信息
[System.Environment]::OSVersion
[System.Environment]::ProcessorCount
[System.Environment]::Is64BitOperatingSystem

# 收集微信信息
Get-Process WeChat | Select-Object Id,Name,MainWindowTitle,Path
Get-Process Weixin | Select-Object Id,Name,MainWindowTitle,Path
```

## 最佳实践

### 性能优化

#### 1. 内存使用优化

```powershell
# 监控内存使用
Get-Process chatlog | Select-Object Id,WorkingSet,VirtualMemorySize

# 设置内存限制（如果需要）
$env:GOMEMLIMIT = "2GB"
```

#### 2. CPU使用优化

```powershell
# 设置CPU亲和性
Start-Process chatlog -ArgumentList "-cpu-affinity 0-3"

# 调整线程池大小
$env:GOMAXPROCS = "4"
```

### 安全建议

#### 1. 文件权限管理

```powershell
# 设置安全的文件权限
$acl = Get-Acl "C:\path\to\data"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("Everyone","Read","Deny")
$acl.SetAccessRule($rule)
Set-Acl "C:\path\to\data" $acl
```

#### 2. 网络安全

```powershell
# 配置HTTPS证书
New-SelfSignedCertificate -DnsName "localhost" -CertStoreLocation "cert:\LocalMachine\My"

# 配置SSL/TLS
$env:TLS_CERT = "C:\path\to\cert.pem"
$env:TLS_KEY = "C:\path\to\key.pem"
```

### 自动化部署

#### 1. 服务化部署

```powershell
# 创建Windows服务
sc.exe create ChatlogService binPath= "C:\path\to\chatlog.exe server" start= "auto"

# 启动服务
Start-Service ChatlogService

# 设置服务依赖
sc.exe config ChatlogService depend= "Tcpip/Dhcp"
```

#### 2. 定时任务

```powershell
# 创建定时任务
$action = New-ScheduledTaskAction -Execute "C:\path\to\chatlog.exe" -Argument "decrypt"
$trigger = New-ScheduledTaskTrigger -Daily -At "02:00"
Register-ScheduledTask -TaskName "ChatlogDecrypt" -Action $action -Trigger $trigger
```

### 监控和维护

#### 1. 日志轮转

```powershell
# 配置日志轮转
$logRotate = @{
    Path = "C:\logs\chatlog.log"
    MaximumSize = 10MB
    Keep = 10
}
```

#### 2. 健康检查

```powershell
# 健康检查脚本
function Test-ChatlogHealth {
    try {
        $response = Invoke-WebRequest -Uri "http://localhost:5030/api/v1/status" -TimeoutSec 5
        return $response.StatusCode -eq 200
    } catch {
        return $false
    }
}
```

通过遵循这些最佳实践，可以在Windows平台上获得最佳的性能和稳定性体验。定期维护和监控将确保系统的长期稳定运行。