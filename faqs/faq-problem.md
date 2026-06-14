# FAQ: 使用问题

## 目录

- [为什么 Android 不允许我卸载 Tasker？](#0)
- [为什么 Kill App 操作在 Android 2.2 中不像以前那样工作了？](#a)
- [为什么 GPS 没有为我的 Time And GPS Location 配置文件触发？](#c)
- [为什么我不能选择 Tasker 作为应用程序上下文？](#d)
- [为什么我的 Wifi Near 状态退出需要这么长时间？](#e)
- [为什么 Tasker 检测不到我的位置上下文变化？](#f)
- [为什么当我为应用程序设置了 Application Context 时，Tasker 会扰乱应用启动？](#g)
- [为什么我的配置文件什么都不做？](#h)
- [为什么我的设置没有恢复？](#w)
- [为什么点击 Tasker 小部件时没有任何反应？](#i)
- [为什么当我尝试创建位置上下文时 Tasker 会崩溃？](#j)
- [为什么我在主屏幕小部件选择器中看不到任何 Tasker 小部件？](#k)
- [为什么我的重复 Time Context 不工作？](#l)
- [为什么我的退出任务/设置恢复没有在设备关机前执行？](#m)
- [为什么我的位置退出任务会触发多次？](#n)
- [为什么我的 Cell Near 状态一直变为非激活状态？](#o)
- [为什么 Notify LED 不工作？](#p)
- [为什么我的 Wildfire 设备重启后 Tasker 小部件会消失？](#q)
- [为什么我的 docking station 没有被检测到？](#r)
- [为什么我没有收到 Cell Near 状态的任何 cell 数据？](#s)
- [为什么主屏幕上的 On/Off 无线电按钮没有绿灯？](#t)
- [为什么 Display Brightness 操作会导致我的键盘或应用程序关闭？](#u)
- [为什么 Tasker 通知列表中的日期完全错误？](#v)
- [为什么 Tasker 无法安装到我的自定义 ROM？](#w)
- [为什么我的 `Perform Task` 操作在测试时不工作？](#x)
- [为什么我的 App Context 不工作？](#app)
- [为什么 Keyguard 操作不能正常工作？](#keyguard)
- [为什么 Tasker 认为我的设备没有 root？](#root)

---

## <a name="0"></a>为什么 Android 不允许我卸载 Tasker？

这很可能是因为您使用的某个操作需要 Tasker 的设备管理员功能（例如 `Display / System Lock`）。

您可以通过进入 `Android Settings / Location & Security / Device Administration` 来禁用它。

---

## <a name="a"></a>为什么 Kill App 操作在 Android 2.2 中不像以前那样工作了？

Google 认为该功能被滥用并且造成的问题多于它解决的问题，因此被削弱了。

从 Tasker 版本 1.0.21 开始，如果您有 root 设备，它会再次更有效。

---

## <a name="c"></a>为什么 GPS 没有为我的 Time And GPS Location 配置文件触发？

为了节省电量，Tasker 只在需要时才激活上下文检测。因此，除非 Time 上下文处于激活状态，否则它不会尝试定位您的 GPS 位置。

有关更多详细信息，请参阅用户指南的 [Power Usage](userguide/en/power.html) 部分。

---

## <a name="d"></a>为什么我不能选择 Tasker 作为应用程序上下文？

这被认为太危险了。一个错误很容易导致无法进入 Tasker，从而无法纠正错误。

---

## <a name="e"></a>为什么我的 Wifi Near 状态退出需要这么长时间？

Wifi Near 需要**两个**检查周期在看不到接入点后才能退出配置文件。这是为了避免在接入点短暂不可见时上下文反复激活和停用。

还要注意，设备开启和关闭时有不同的检查周期，默认情况下关闭周期比开启周期长得多。请参见 Menu / Preferences / Monitor / Display On/Off Timings。

---

## <a name="f"></a>为什么 Tasker 检测不到我的位置上下文变化？

您的半径可能太小了。

例如，如果您没有使用 GPS，您的定位精度大约在 += 2km，因此您的半径至少也应该设为 2km。

如果您**确实**在使用 GPS，在建筑物密集区域精度可能仍然只有 +-400m。

以下是创建位置上下文的好方法：

- 前往您想要创建上下文的位置
- 创建一个新的位置上下文
- 如果您不想使用 GPS，请取消选择 GPS
- 按下 Grab Fix 并等待完成

这将根据该位置的定位提供者精度设置您的半径。

如果仍然没有任何反应：

- 检查 Android 设置中 GPS 是否开启（如果您在使用 GPS）
- 检查您的设备是否有良好的天空视野（如果您在使用 GPS）
- 网络连接通常需要才能启动 GPS，而且对于 Net 位置上下文始终是必需的
- 请注意，当显示屏关闭时，位置默认每 10 分钟才检查一次（以节省电量）。您可以通过更改 `Menu / Prefs / Monitor / Display Off Timings / All Checks` 来更频繁地检查
- 尝试通用的"没有任何反应"的提示
- 查看[检测您的位置的其他可能性](userguide/en/loctears.html)

---

## <a name="g"></a>为什么当我为应用程序设置了 Application Context 时，Tasker 会扰乱应用启动？

有些应用程序就是这样敏感的。您可能只需要在 **Enter** 任务的第一个操作中添加 **Wait** 操作，并设置一个参数，例如 300ms。如果不起作用，请不断增加该值直到有效。

这给了应用程序时间来在操作屏幕亮度等之前完成初始化。

---

## <a name="w"></a>为什么我的设置没有恢复？

几种可能性：

- 如果您的配置文件将设置 x 设置为 **on**，那么如果 x 在配置文件激活时已经是 **on**，则在配置文件退出时它将保持在 **1**。您可以通过在 enter 任务中放置一个 Alert / Notify 操作来测试，以查看原始值是什么。
- 安装在系统上的其他一些应用程序可能导致 Tasker 被杀死，因此原始设置被遗忘，例如据报告这可能是 Titanium Backup 的问题。
- 同样，如果系统突然重启，某些设备在系统关闭前不够快来保存所有设置。

---

## <a name="h"></a>为什么我的配置文件什么都不做？

首先，如果您正在使用以下任何已报告会干扰的应用程序，请尝试禁用或临时卸载它们：

- Task Killers（任务杀手）
- Quick System Info
- Autostarts

之后：

- 配置文件是否已启用？它旁边应该有一个绿色的勾号。
- 您在离开 Tasker 之前是否点击了 [Profile List screen](userguide/en/activity_summary.html) 中的 **On** 按钮？它应该显示一个**绿灯**。
- 配置文件在状态栏下拉菜单中是否显示为激活状态？如果是，那可能是您的任务不工作。
- 确保 Monitor 服务在前台运行（请参见 `Menu / Prefs / Monitor`）
- 检查您的可用内存，参见 `Android Settings / Application / Running Services / Available Memory`。您是否收到了 Tasker 的低内存通知？

如果您的配置文件已激活但任务似乎什么都不做：

- 也许您使用的是盗版 Tasker？
- 尝试启用 **Menu / Prefs / More / Popup Warning/Errors** 来查看是否有任何错误发生（直到您返回 Tasker UI 才能看到）
- 查看 **Menu / More / Run Log** 来查看任务是否正在执行
- 尝试一个简单的任务，如 **Alert / Vibrate** 或 **Alert / Flash**
- 也许另一个配置文件在干扰：执行 **Menu / Data / Backup**，然后删除所有其他配置文件，只保留不工作的那个

---

## <a name="i"></a>为什么点击 Tasker 小部件时没有任何反应？

通常这是因为 Tasker 未被启用，请参见第一个 UI 屏幕中的 **On/Off** 按钮。

---

## <a name="j"></a>为什么当我尝试创建位置上下文时 Tasker 会崩溃？

可能的原因是您运行的是非标准 Android ROM，其中不包含正确的（或者可能根本没有）Google Maps 库。

---

## <a name="k"></a>为什么我在主屏幕小部件选择器中看不到任何 Tasker 小部件？

几乎总是因为您将 Tasker 安装在 SD 卡上，由于 Tasker 工作方式的几个原因，这根本是不可能的。

---

## <a name="l"></a>为什么我的重复 Time Context 不工作？

重要的是要理解重复时间上下文是一系列即时事件。

尝试将重复时间上下文与执行主动监控的其他上下文结合通常不起作用，例如：

```
Time: Repeating Every 5 Minutes
Task: Enable Wifi (no toggle)
```

```
State: Wifi Near
Task: XXX
```

Wifi Near 按静态计划检查。您目前无法动态更改计划，因此上述两个配置文件只会在 5 分钟重复恰好与 Tasker 执行 Wifi Near 检查的时间重合时才会执行 XXX。

---

## <a name="m"></a>为什么我的退出任务/设置恢复没有在设备关机前执行？

Android 在关机期间给应用程序执行清理的时间非常少，这在慢速设备上尤其成问题。

因此（从 1.0.9 起），Tasker 只在设备关机时尝试执行**Variable Set、Clear、Add 和 Subtract** 操作，因为这些操作只需相对较少的时间。

将来，Tasker 将有某种默认值的概念，在设备再次启动后将恢复这些默认值。

在 Android 1.5 设备上，Tasker 在关机时无法执行任何操作，因为系统不会发送通知。

---

## <a name="n"></a>为什么我的位置退出任务会触发多次？

很可能是因为 Android 报告的位置在您位置半径内的一点和半径外的一点之间跳动。这相对不常见，因为 Tasker 有一些内置机制来尝试防止它。

快速修复方法是为您的配置文件添加一个冷却时间。点击一个上下文，选择 Profile，然后选择 Properties，并将 Cooldown Time 滑动到 30 分钟。

然后配置文件被阻止每 30 分钟激活一次以上。

---

## <a name="o"></a>为什么我的 Cell Near 状态一直变为非激活状态？

即使您的手机不动，它仍然可能经常在不同的 cell 信号塔之间切换。在您家中的不同房间可能涉及完全不同的 cell 信号塔集。

当您注意到您的 Cell Near 状态在您的位置变为非激活状态时（假设您仍然有信号），启动 Tasker，点击 Cell Near 上下文并编辑它。点击 **Scan**，您应该立即看到一个新的 Cell 被添加到列表中。点击 **Done**，然后点击 **Apply**，您的上下文应该会再次激活。

有时新的 cell 可能只可见几秒钟，并且在您按下扫描时不会出现。在这种情况下，按下 **Recent** 按钮，然后从列表中手动选择它。

---

## <a name="p"></a>为什么 Notify LED 不工作？

从操作帮助中（提示提示）：

- 并非所有设备都支持所有颜色。许多设备只支持红色和绿色。一般来说，列表顶部的颜色更有可能被支持。
- 有些设备只有在收到通知时设备关闭的情况下才会闪烁 LED。

---

## <a name="q"></a>为什么我的 Wildfire 设备重启后 Tasker 小部件会消失？

这是某些 Wildfire 固件版本中的一个 bug。

Tasker 开发人员无法解决，但据报告在固件版本 1.25.405.1 中已修复。

---

## <a name="r"></a>为什么我的 docking station 没有被检测到？

有些 docking station 就是不能被识别为这样的设备（Android 不会指示 docking station 已连接）。

根据您将设备连接到的其他设备，您也许能够使用以下其中一种作为解决方法：

- State: USB connected
- State: Power
- State: BT Connected（如果是 BT dock）

---

## <a name="s"></a>为什么我没有收到 Cell Near 状态的任何 cell 数据？

据用户报告，可以按如下方式解决此问题：

```
I was able to fix this issue by going into the EPST menues using
##DATA# on the keypad and changing the EVDO Preferred mode from HDR to
Automatic.
```

您可能只能接收而不能拨打电话，这是此问题的另一个症状。

---

## <a name="t"></a>为什么主屏幕上的 On/Off 无线电按钮没有绿灯？

有用户发现，当 Android 版本的 DPI 值设置为特定值时会发生这种情况（例如 200、240 可以，220 灯消失）。

---

## <a name="u"></a>为什么 Display Brightness 操作会导致我的键盘或应用程序关闭？

通常 Android 不会立即影响亮度变化，所以 Tasker 必须使用一个技巧来实现。这可能会有副作用，例如某些对话框（如软键盘）可能会关闭。

为避免此问题，您可以在 Display Brightness 操作中取消选择 Immediate Effect 复选框。

---

## <a name="v"></a>为什么 Tasker 通知列表中的日期完全错误？

如果您在 `Menu / Prefs / Monitor` 中选择了一个透明的**通知图标**，但没有指定**自定义通知布局**，则会发生这种情况。

更改为非透明图标或自定义布局将修复问题。

---

## <a name="w"></a>为什么 Tasker 无法安装到我的自定义 ROM？

最可能的原因是您的设备上没有安装 Google Maps。在几个自定义 ROM 中，Google Maps 是作为单独的包提供的。

---

## <a name="x"></a>为什么我的 `Perform Task` 操作在测试时不工作？

当任务 (a) 运行一个 `Perform Task` 操作来启动任务 (b) 时，两个任务的执行顺序取决于它们的相对优先级。

Test 按钮的一个特点是，被测试的任务 (a) 以极高的优先级运行，以确保即使其他任务在后台运行时该任务也能执行。

因此，只有在实际使用中任务 (a) 总是具有比任务 (b) 更高的优先级，或者 `Perform Task` 操作指定了 **Stop** 时，使用 Test 按钮测试 `Perform Task` 才能按预期工作。

---

## <a name="app"></a>为什么我的 App Context 不工作？

如果您使用的是 Android 5.0+，请确保在 Android 设置（辅助功能部分）中启用了 Tasker 的辅助功能服务。

如果您使用的是 Nova Launcher，请将 `Settings / App & Widget Drawer / Advanced / Automatically Close` 设置为**关闭**。

有些应用程序（非常少）不会被 Tasker 检测到，通常是由于它们的内部结构。

某些自定义 Android ROM 也有特殊配置，会阻止 Tasker 的应用程序检测工作。

对于后者的问题，您可以尝试以下几件事：

- 在您的 ROM 中寻找与"将启动器保存在内存中"相关的特殊设置。它们应该被**禁用**。
- 更改构建属性文件。在 `/system/build.prop`（或可能是 `/system/local.prop` 或 `/data/local.prop`）中查找类似以下内容的行：

```
ro.HOME_APP_ADJ=-17
```

在终端程序中将其更改如下：

```
ro.HOME_APP_ADJ=1
```

如果您没有找到现有行，只需按上述方法添加新行即可。

注意：您首先需要使 `/system` 可写。例如，您可以使用 Tasker 的 `Remount` 操作来执行此操作。记住在完成更改后将其改回不可写。
- 尝试使用 `%WIN`（窗口标题）变量通过状态来检测应用程序；创建一个新状态

```
Variable Value, %WIN, Matches, TITLE
```

其中 TITLE 是您感兴趣的应用程序窗口的标题。要使此解决方案起作用，您还需要在 Android 设置中启用 Tasker 的辅助功能服务。

您可以使用以下配置文件检查 %WIN 为您感兴趣的应用程序显示的内容：

```
Event: Variable Set, %WIN
Alert / Flash, Win is now %WIN
```

---

## <a name="keyguard"></a>为什么 Keyguard 操作不能正常工作？

Android 官方不支持应用程序切换 Keyguard。Keyguard 操作是在 Tasker 早期版本中引入的，当时有一个可靠的变通方法是可行的。

在较新的 Android 版本中，由于 Android 内部的更改，变通方法不再那么可靠。如果 Keyguard 根本无法工作，可能会有令人不安的副作用。

Keyguard 操作在显示屏打开且 Keyguard 已经解锁时可能最可靠。

有些人在使用 [Secure Settings 插件](https://play.google.com/store/apps/details?id=com.intangibleobject.securesettings.plugin) 提供的相同功能时更幸运。安装后，您可以在 **Plugin** 操作类别中找到 Secure Settings 插件。请注意，使用 Secure Settings 的此部分**不需要**root 设备。

---

## <a name="root"></a>为什么 Tasker 认为我的设备没有 root？

Tasker 需要满足两个条件才能启用 root 功能：

1. `su` 程序必须在您的路径中
2. 必须找到以下**之一**：
   - 一个 superuser 包
   - 文件 `/system/build.prop` 中的某处有单词 `modversion`

如果您的设备上未检测到 root，但您确信 Tasker 可以使用 root，那么您可以通过添加一行来修复：

```
# modversion this line enables Tasker root support
```

到文件 `/system/build.prop` 的顶部。
