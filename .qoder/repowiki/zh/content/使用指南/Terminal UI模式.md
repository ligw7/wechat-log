# Terminal UI模式

<cite>
**本文档引用的文件**   
- [root.go](file://cmd/chatlog/root.go)
- [app.go](file://internal/chatlog/app.go)
- [menu.go](file://internal/ui/menu/menu.go)
- [submenu.go](file://internal/ui/menu/submenu.go)
- [infobar.go](file://internal/ui/infobar/infobar.go)
- [footer.go](file://internal/ui/footer/footer.go)
- [form.go](file://internal/ui/form/form.go)
- [tui.go](file://internal/chatlog/conf/tui.go)
</cite>

## 目录
1. [启动TUI界面](#启动tui界面)
2. [UI架构概述](#ui架构概述)
3. [主菜单结构与功能](#主菜单结构与功能)
4. [UI组件构成](#ui组件构成)
5. [用户操作指南](#用户操作指南)
6. [状态栏更新机制](#状态栏更新机制)
7. [模态框使用方式](#模态框使用方式)
8. [设置菜单动态生成](#设置菜单动态生成)

## 启动TUI界面

通过执行`chatlog`命令即可启动Terminal UI界面。该命令在`cmd/chatlog/root.go`文件中定义，其`Root`函数会创建一个新的`chatlog`实例并运行。TUI界面的入口点是`internal/chatlog/app.go`中的`NewApp`函数，该函数初始化应用程序上下文和管理器，并创建TUI应用实例。

**Section sources**
- [root.go](file://cmd/chatlog/root.go#L38-L42)
- [app.go](file://internal/chatlog/app.go#L68-L80)

## UI架构概述

TUI界面基于`tview`库构建，采用模块化设计。整个UI由多个组件组成，包括主应用、信息栏、页签页、菜单、帮助页和页脚等。`App`结构体作为核心容器，管理所有UI组件的生命周期和交互逻辑。UI架构采用分层设计，顶层是`Application`，中间层是`Pages`和`Flex`布局组件，底层是具体的UI元素如`Table`、`Modal`等。

```mermaid
graph TD
A[App] --> B[Application]
A --> C[mainPages]
A --> D[infoBar]
A --> E[tabPages]
A --> F[footer]
A --> G[menu]
A --> H[help]
C --> I[Flex]
I --> J[infoBar]
I --> K[tabPages]
I --> L[footer]
K --> M[menu]
K --> N[help]
```

**Diagram sources **
- [app.go](file://internal/chatlog/app.go#L24-L42)

**Section sources**
- [app.go](file://internal/chatlog/app.go#L24-L42)

## 主菜单结构与功能

主菜单包含以下菜单项：获取密钥、解密数据、HTTP服务、自动解密、设置、切换账号、退出。每个菜单项都有对应的索引、名称、描述和选择事件处理函数。菜单项通过`menu.Item`结构体定义，其中`Selected`字段是一个函数，用于处理用户选择该菜单项时的逻辑。

```mermaid
classDiagram
class Item {
+int Index
+string Key
+string Name
+string Description
+bool Hidden
+func Selected(i *Item)
}
class Menu {
+*tview.Box Box
+string title
+*tview.Table table
+[]*Item items
+func New(title string) *Menu
+func (m *Menu) AddItem(item *Item)
+func (m *Menu) SetItems(items []*Item)
+func (m *Menu) GetItems() []*Item
+func (m *Menu) refresh()
+func (m *Menu) Draw(screen tcell.Screen)
+func (m *Menu) Focus(delegate func(p tview.Primitive))
+func (m *Menu) HasFocus() bool
+func (m *Menu) InputHandler() func(event *tcell.EventKey, setFocus func(p tview.Primitive))
}
Menu "1" *-- "0..*" Item
```

**Diagram sources **
- [menu.go](file://internal/ui/menu/menu.go#L14-L25)

**Section sources**
- [menu.go](file://internal/ui/menu/menu.go#L14-L25)
- [app.go](file://internal/chatlog/app.go#L202-L393)

## UI组件构成

`App`结构体包含多个UI组件字段，每个字段都有特定的作用：

- `mainPages`：主页面容器，用于管理不同页面的切换
- `tabPages`：页签页面容器，用于管理菜单和帮助页的切换
- `infoBar`：信息栏，用于显示账号信息、进程状态、密钥、服务状态等数据
- `footer`：页脚，用于显示版权信息和操作帮助

这些组件在`NewApp`函数中初始化，并通过`initMenu`方法设置主菜单项。

```mermaid
classDiagram
class App {
+*tview.Application Application
+*ctx.Context ctx
+*Manager m
+chan struct{} stopRefresh
+*tview.Pages mainPages
+*infobar.InfoBar infoBar
+*tview.Pages tabPages
+*footer.Footer footer
+*menu.Menu menu
+*help.Help help
+int activeTab
+int tabCount
+func NewApp(ctx *ctx.Context, m *Manager) *App
+func (a *App) Run() error
+func (a *App) Stop()
+func (a *App) updateMenuItemsState()
+func (a *App) switchTab(step int)
+func (a *App) refresh()
+func (a *App) inputCapture(event *tcell.EventKey) *tcell.EventKey
+func (a *App) initMenu()
}
App --> mainPages : "contains"
App --> infoBar : "contains"
App --> tabPages : "contains"
App --> footer : "contains"
App --> menu : "contains"
App --> help : "contains"
```

**Diagram sources **
- [app.go](file://internal/chatlog/app.go#L24-L42)

**Section sources**
- [app.go](file://internal/chatlog/app.go#L24-L42)

## 用户操作指南

用户可以通过以下控制方式与TUI界面交互：

- 使用↑↓键在菜单项之间导航
- 按Enter键确认选择当前菜单项
- 按Esc键返回上一级菜单或关闭当前页面
- 按Ctrl+C退出应用程序

这些控制方式在`inputCapture`方法中实现，该方法捕获键盘事件并根据不同的按键执行相应的操作。例如，当用户按下Ctrl+C时，会调用`Stop`方法停止应用程序。

**Section sources**
- [app.go](file://internal/chatlog/app.go#L427-L444)
- [footer.go](file://internal/ui/footer/footer.go#L45-L55)

## 状态栏更新机制

状态栏（infobar）实时显示账号信息、进程状态、密钥、服务状态等数据。这些数据的更新机制由`refresh`方法实现，该方法在一个独立的goroutine中定期执行。`refresh`方法每秒更新一次状态栏的数据，包括账号、PID、版本、执行路径、状态、平台、会话、数据密钥、图片密钥、数据使用情况、工作目录使用情况、HTTP服务器状态和自动解密状态。

```mermaid
sequenceDiagram
participant App as App
participant InfoBar as InfoBar
participant Context as Context
loop 每秒执行一次
App->>App : tick.C
App->>Context : 获取最新状态
App->>InfoBar : UpdateAccount(account)
App->>InfoBar : UpdateBasicInfo(pid, version, exePath)
App->>InfoBar : UpdateStatus(status)
App->>InfoBar : UpdateDataKey(dataKey)
App->>InfoBar : UpdateImageKey(imgKey)
App->>InfoBar : UpdatePlatform(platform)
App->>InfoBar : UpdateDataUsageDir(dataUsage, dataDir)
App->>InfoBar : UpdateWorkUsageDir(workUsage, workDir)
App->>InfoBar : UpdateSession(session)
App->>InfoBar : UpdateHTTPServer(httpServer)
App->>InfoBar : UpdateAutoDecrypt(autoDecrypt)
App->>App : Draw()
end
```

**Diagram sources **
- [app.go](file://internal/chatlog/app.go#L395-L425)
- [infobar.go](file://internal/ui/infobar/infobar.go#L120-L220)

**Section sources**
- [app.go](file://internal/chatlog/app.go#L395-L425)
- [infobar.go](file://internal/ui/infobar/infobar.go#L120-L220)

## 模态框使用方式

模态框（modal）在执行耗时操作时使用，以提供用户反馈。例如，在获取密钥、解密数据、启动/停止HTTP服务、开启/停止自动解密等操作中，都会显示一个模态框告知用户操作正在进行。模态框的使用方式如下：

1. 创建一个`tview.Modal`实例
2. 设置模态框的文本内容
3. 将模态框添加到`mainPages`中
4. 在后台goroutine中执行耗时操作
5. 操作完成后，在主线程中更新模态框的内容和按钮
6. 设置模态框的完成函数，用于关闭模态框

这种模式确保了UI的响应性，同时提供了清晰的用户反馈。

```mermaid
sequenceDiagram
participant User as 用户
participant App as App
participant Modal as Modal
participant Background as 后台操作
User->>App : 选择菜单项
App->>Modal : 创建模态框
App->>Modal : 设置"操作中..."文本
App->>App : AddPage("modal", modal)
App->>App : SetFocus(modal)
App->>Background : go func()
Background->>Background : 执行耗时操作
Background->>App : QueueUpdateDraw
App->>Modal : 更新文本为"操作成功"
App->>Modal : 添加"OK"按钮
App->>Modal : 设置完成函数
User->>Modal : 点击"OK"
Modal->>App : 调用完成函数
App->>App : RemovePage("modal")
```

**Diagram sources **
- [app.go](file://internal/chatlog/app.go#L208-L393)

**Section sources**
- [app.go](file://internal/chatlog/app.go#L208-L393)

## 设置菜单动态生成

`settingSelected`方法中实现了子菜单的动态生成逻辑。该方法创建一个`SubMenu`实例，并根据预定义的设置项列表动态添加菜单项。每个设置项都有一个名称、描述和对应的动作函数。当用户选择某个设置项时，会执行相应的动作函数，如`settingDataDir`、`settingDataKey`、`settingImgKey`、`settingWorkDir`和`settingHTTPPort`。

```mermaid
flowchart TD
Start([settingSelected]) --> CreateSubMenu["创建 SubMenu 实例"]
CreateSubMenu --> DefineSettings["定义设置项列表"]
DefineSettings --> LoopSettings["遍历设置项列表"]
LoopSettings --> CreateItem["创建菜单项"]
CreateItem --> SetIndex["设置索引"]
CreateItem --> SetName["设置名称"]
CreateItem --> SetDescription["设置描述"]
CreateItem --> SetSelected["设置选择事件处理函数"]
SetSelected --> AddItem["将菜单项添加到 SubMenu"]
AddItem --> NextItem["下一个设置项"]
NextItem --> LoopSettings
LoopSettings --> |完成| AddPage["将 SubMenu 添加到 mainPages"]
AddPage --> SetFocus["设置焦点"]
SetFocus --> End([完成])
```

**Diagram sources **
- [app.go](file://internal/chatlog/app.go#L494-L544)

**Section sources**
- [app.go](file://internal/chatlog/app.go#L494-L544)
- [submenu.go](file://internal/ui/menu/submenu.go#L28-L45)
- [form.go](file://internal/ui/form/form.go#L28-L45)