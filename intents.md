# Intent

## 概述

Intent 是 Android 允许应用程序相互通信和共享数据的主要方法。Intent 面向高级用户。本文档不旨在解释 Intent 的工作原理，而是解释如何使用 Tasker 的 Intent 工具。

## 发送 Intent

您可以在 Android SDK [参考网站](https://developer.android.com/reference/android/content/Intent.html) 上找到有关 Intent 和几个内置 Android Intent 详情的 information。

Tasker 允许使用 **Misc** 类别中的 **发送 Intent** 操作发送任意 Intent。当您知道特定形式的 Intent 是设计用来响应时，这允许您在其他应用中引起特定行为。

### 发送 Intent 参数

请注意，除 Extras 外，任何指定的参数都会减少 Intent 的可能接收者集。

### Action

发送者希望接收者对数据执行的操作。

**示例**：`android.intent.action.VIEW`

### Cat

提供关于操作的额外信息。

### Mime-Type

来自开发者参考："用于创建仅指定类型而不指定数据的 Intent，例如指示要返回的数据类型。"

不能与 Data 规范一起使用。

### Data

以 URI 形式的主要数据规范。

不能与 Mime-Type 规范一起使用。

### Extras

随 Intent 发送的任何额外数据。

Extras 必须采用单个 **冒号分隔** 的键和值形式。如果值可以解析为整数、长整数（以 L 结尾的整数）、浮点数、双精度数（以 D 结尾的浮点数）或布尔值（true/false），则它将被视为其中之一，否则视为字符串。

**示例**：`have_flowers:true`
**示例**：`this.is.an.integer.example:34`

如果值可以解析为整数、长整数（以 L 结尾的整数）、浮点数、双精度数（以 D 结尾的浮点数）或布尔值（true/false），则它将被视为其中之一。

该值也可以通过强制转换强制为简单类型（长整数等）或 `Uri`。

也可以使用通过 Java Function 操作创建的 `Parcelable` 类型的 Java 对象的名称（例如 `Bundle`）。

如果以上都不适用，则该值将被视为 `String`。

**示例**：

- `have_flowers:true` (`boolean`)
- `this.is.an.integer.example:34` (`int`)
- `this.is.a.double.example:34D` (`double`)
- `address: (Uri) http://a.b` (`Uri`)
- `bunchofvalues:mybundle`（其中 mybundle 是 Bundle 类型的 Java 对象的名称）(`Parcelable`)
- `simple.string.example:hello there!` (`String`)

### Package, Class

允许指定特定包和/或包内的类以限制广播范围。

### Target

应接收 Intent 的 Android 组件类型。

## 查找应用 Intent

应用侦听的许多 Intent 在其包清单（称为 AndroidManifest.xml）中声明。您可以使用 Android SDK 自带的 `aapt` 工具查看这些 Intent 的详情，方法如下：

```
aapt dump xmltree example.apk AndroidManifest.xml
```

查找 Intent Filter 元素。

动态确定应用侦听哪些 Intent（即应用运行时）并不（容易）可能。

## 接收 Intent

Tasker 允许使用 **System** 类别中的 **Intent Received** 事件接收由应用或系统发送的大量 Intent。

对于您创建的每个事件，Tasker 都会设置一个相应的 [Intent Filter](https://developer.android.com/reference/android/content/IntentFilter.html) 对象。

### 限制

- Tasker 只能接收发送到 **广播接收者** 组件的 Intent，而不能接收活动或服务。
- 某些 Intent 发送者要求在静态位置（即在 Android Manifest 中）指定相应的 Intent 过滤器。这些 Intent 无法接收。
- 使用特定包组件规范广播的 Intent 无法接收。

### 接收 Intent 参数

### Action

如果指定，则接收的 Intent 必须也指定该操作。

### Cat

接收 Intent 中指定的任何类别也必须在 Tasker 事件中指定。请注意，这在逻辑上与 Action 参数的情况不同。

### Scheme

如果过滤器中包含任何方案，则 Intent 的数据必须是这些方案之一或匹配的数据类型。如果没有包含方案，则 Intent 仅在包含无数据时才会匹配。

### Mime Type

如果指定了类型，则 Intent 的数据必须相同或匹配 Scheme 参数。如果未指定 Mime Type，则 Intent 仅在指定无数据时才会匹配。

### Priority

如果 Intent 是 **有序广播** 的一部分，则此处指定的优先级将影响此事件是在其他侦听器之前还是之后接收 Intent。

### Stop Event

如果 Intent 是 **有序广播** 的一部分，则指定 Stop Event 将防止它在此之后传递给其他侦听器。

## 访问 Intent 数据

当 Intent 触发 Intent Received 事件时，执行的任务可以通过局部变量访问 Intent 的许多详细信息（如相关且存在）：

- **%intent_data**：数据
- **%evtprm1**：操作
- **%evtprm2**：第一个类别
- **%evtprm3**：第二个类别
- **%evtprm4**：URI 方案
- **%evtprm5**：MIME 类型

此外，附加到 Intent 的任何 **extras** 都可以在其名称下访问，但需进行以下修改以使其成为有效的变量名：

- 所有字母都将转换为小写
- 长度小于 3 的名称将添加 **var_** 前缀
- 非字母或数字字符将转换为 _
- 不以字母开头的名称将添加 **a** 前缀
- 不以字母或数字结尾的名称将添加 **a** 后缀
- 如果结果与另一个 extra 的名称相同，则添加 **_dup** 直到不再相同

例如，键为 **%SOUND_ON** 的 extra 将可用作 **%sound_on**，而键为 **package.SOUND_ON!** 的 extra 将通过局部变量 **%package_sound_on_a** 访问。

以下额外类型在 Tasker 中作为局部数组呈现：
`String []、Integer []、ArrayList<String>、ArrayList<Integer>`

**示例**：一个名为 'fruits'、值为 'pear' 和 'apple' 的字符串数组 extra 将产生局部变量 %fruits1 (=pear) 和 %fruits2 (=apple)。
