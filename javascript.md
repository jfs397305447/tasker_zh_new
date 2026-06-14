# JavaScript 支持

## 简介

Tasker 支持在任务或 [WebView](element_web.md) 场景元素中运行 JavaScript 代码。大多数 Tasker 操作可以直接从 JavaScript 访问。JSON 和 XMLHTTPRequest 也可以直接从 JavaScript 代码中使用。

### 任务中的 JavaScript

JavaScript 可以通过 *JavaScriptlet*（直接指定要运行的 JavaScript）或 *JavaScript*（从文件加载脚本）操作嵌入到任务中。

在这两种情况下，JavaScript 都与任务中的其他操作按顺序执行，变量会透明转换，因此 JavaScript 可以贯穿整个任务。

### 嵌入 HTML

WebView 元素允许指定混合 HTML 和 JS 的元素内容。

```html
<H1 onClick="setWifi( false )">点击关闭WiFi</H1>
```

这允许单个 WebView 呈现完整的用户界面。

## 局部变量

在 `JavaScript(let)` 操作中，局部变量（全是小写，例如 `%myvar`）可以直接在 JavaScript 中访问，无需 % 符号（例如 `myvar`）。如果脚本更改了值，新值将透明地用于任务中的后续操作。

在嵌入 HTML 的 JavaScript 中，必须使用 [local()](#local) 和 [setLocal()](#setLocal) 函数来访问托管 WebView 的场景的局部变量。

## 全局变量

Tasker 全局变量需要通过 [global()](#global) 访问，通过 [setGlobal()](#setGlobal) 设置。

## 数组

局部 Tasker 数组在 `Javascript(let)` 中透明可用，反之亦然。它们在 WebView 中不可用。

未转换为现有 Tasker 数组的数组必须在 JS 中声明为数组，即在这种情况下，*arr* 将不会对任务的其余部分可见：

```javascript
var arr = getSomeArray();
```

而在这种情况下会可见：

```javascript
var arr = [];
arr = getSomeArray();
```

请注意：

- JavaScript 数组索引从 0 开始，而 Tasker 数组索引从 1 开始
- JavaScript 使用 `[]`，而 Tasker 使用 `()`

例如，`%arr(1)` (Tasker) 等同于 `arr[0]` (JavaScript)。

## 设置

与普通 Tasker 操作不同，在配置文件的进入任务中通过 JavaScript 更改的设置在配置文件退出时**不会**恢复。

## 执行

### 执行实例

一次只能执行一个脚本。一旦一段 JavaScript 正在执行，它就不能被另一段中断。

### 设备外工作

您可能希望在工作区外（例如 PC 上）开发长且/或复杂的任务。有两种策略：

**1. JavaScript 操作**

对于设备外测试，使用 `菜单 / 更多 / 开发者 / 保存 JS 库模板` 获取内置函数的虚拟定义。在 PC 上开发时包含该文件。

要检查您的 JavaScript 代码是否在设备上，可以使用：

```javascript
var onAndroid = ( global( 'sdk' ) > 0 );
```

**2. 使用 WebView**

如果您将网站 URL 指定为 WebView 的内容，则在目标设备上测试代码只需将新版本推送到您的 Web 服务器并重新加载设备上的 WebView。

### 内置函数执行

对大多数 Tasker 内置函数的调用作为普通单操作任务执行，因此可能会被其他正在执行的任务阻塞。

它们以执行 JavaScript 的任务的优先级**加二**执行。

### JavaScript(let)：Alert,Confirm,Prompt

使用这些函数的脚本需要"用户界面"，可能会干扰当前运行的应用（尽管在大多数情况下不会）。

### JavaScript(let)：自动退出

默认情况下，当主执行序列完成时，`JavaScript(let)` 操作将结束。

如果您使用异步代码（例如通过 `setTimeout()` 或其他回调），则应取消选择*自动退出*。然后您有责任通过调用 `exit()` 告诉 Tasker 继续任务。

无论哪种情况，执行都会在达到为操作配置的超时时停止。

### JavaScript(let)：库

您可以在*库*参数中指定任意数量的库，以换行分隔。

几个流行的库是预选的。

您可能希望手动将它们下载到本地存储并将 *http* URL 更改为 *file* URL，这样运行脚本时不需要互联网。

重要提示：如果您使用的是在 Windows 上开发的自己的库，可能需要将 CRLF 样式的行尾转换为 Unix 样式的 LF。

## 内置函数

Tasker 通过可直接通过名称调用的函数提供大多数操作，这些函数可在 `JavaScript(let)` 操作和 WebView 元素中使用。

异常：在 WebView 内容中，当模式设置为 **URL** 时，函数必须以 **tk** 为前缀，例如 `tk.flash('Woo!')`。

### 常用函数速查

以下函数可直接通过名称调用（完整列表请参考英文原版）：

**音量控制**
- `alarmVol(level, display, sound)` - 设置闹钟音量
- `mediaVol(level, display, sound)` - 设置媒体音量
- `ringerVol(level, display, sound)` - 设置铃声音量
- `notificationVol(level, display, sound)` - 设置通知音量

**通话控制**
- `call(number, autoDial)` - 拨打电话
- `endCall()` - 结束通话
- `takeCall()` - 接听来电
- `callBlock(numMatch, showInfo)` - 阻止来电
- `callDivert(fromMatch, to, showInfo)` - 来电转移
- `callRevert(numMatch)` - 取消阻止/转移

**设备控制**
- `setWifi(on)` - WiFi 开关
- `setBT(on)` - 蓝牙开关
- `setAirplaneMode(on)` - 飞行模式开关
- `mobileData(on)` - 移动数据开关
- `displayAutoBright(on)` - 自动亮度
- `displayAutoRotate(on)` - 自动旋转
- `displayTimeout(hours, minutes, seconds)` - 屏幕超时

**场景操作**
- `createScene(sceneName)` - 创建场景
- `showScene(sceneName)` - 显示场景
- `hideScene(sceneName)` - 隐藏场景
- `destroyScene(sceneName)` - 销毁场景

**变量操作**
- `global(name)` - 获取全局变量
- `setGlobal(name, value)` - 设置全局变量
- `local(name)` - 获取局部变量
- `setLocal(name, value)` - 设置局部变量

**文件操作**
- `readFile(path, type)` - 读取文件
- `writeFile(path, content, append)` - 写入文件
- `deleteFile(path, shredTimes)` - 删除文件
- `createDir(path, createParent)` - 创建目录
- `deleteDir(path, recurse)` - 删除目录

**其他常用函数**
- `flash(message)` - 显示 toast 消息
- `popup(title, text)` - 弹出对话框
- `sendSMS(number, message)` - 发送短信
- `sendIntent(action, extras)` - 发送意图
- `loadImage(path)` - 加载图像
- `saveImage(path)` - 保存图像
- `camera(front)` - 拍照
- `takePhoto()` - 拍照
- `vibrate(pattern)` - 振动
- `exit()` - 退出脚本

**注意**：完整函数列表和详细参数说明，请参考英文原版文档。
