# Java 支持

## 简介

Android 有数以万计的函数可供应用使用。Tasker 不可能向用户展示所有这些函数，因此 Tasker 允许高级用户直接调用这些 Java 函数并使用 Java 对象本身。

它**不允许**您"编写 Java 代码"……但 Tasker 的逻辑和流程控制与直接访问 Android API 的结合足以满足大多数自动化目的。

本页假设您对 Java 的*对象*和*类*概念有基本的了解。

有关 Android API 的开发者信息可从 [Google](http://developer.google.com/develop) 获取。

### 示例

```
1. Variable Set, %service, wifi
2. Java Function, wiman = CONTEXT.getSystemService( %service )
3. Java Function, %enabled = wiman.isWifiEnabled()
4. Java Function, wiman.setEnabled( true ), If %enabled eq false
```

此示例任务在 WiFi 未启用时将其开启。

操作 2 演示了 Tasker 变量可以在 Java 函数调用中使用。*wiman* 是由函数调用产生的 Java 对象，由 Tasker 存储以供后续操作使用。*CONTEXT* 也是一个这样的变量，但是内置的，始终可供 `Java Function` 访问。

操作 3 演示了 `Java Function` 的结果也可以分配给 Tasker 变量。由于所有 Tasker 变量都是字符串，因此需要根据 Java 函数返回的对象类型进行一些转换。在这种情况下，它是一个布尔值，因此 %enabled 将是 **true** 或 **false**。

操作 4 演示了基于先前 Java 函数调用的结果做出决定。

## Java Function 操作

### 使用操作

1. 在第一个参数中输入对象或类（用于访问静态函数）。
   放大镜图标将显示最新 Android API 中已知类的类选择器。某些可能以红色显示，因为并非所有类在所有设备上都可用。
   咖啡杯图标允许快速选择已知的 Java 对象
   问号图标将尝试链接到对象或类的相关 Android 参考页面。

2. 点击 *Function* 参数旁边的放大镜类，选择要执行的功能（相对于步骤 1 中的对象或类）。

   在大多数情况下，如果不能，Tasker 将能够猜出对象是哪个类，因此有哪些函数可用，请参见下面的[类型转换](#casting)。

   以红色显示的函数是私有的，这意味着它们可以使用，但作者并不打算这样做。

3. 如果函数返回值，您可以输入 Java [对象名称](objects) 来分配它，或输入 Tasker 变量，请参见下面的[返回值](#return)。

4. 输入函数所需的任何参数，请参见下面的[参数](#params)。函数期望的参数类型显示在文本输入字段上方。放大镜将列出与文本框中当前条目关联的任何字段（如果可能）。

### 参数

如果您不为参数输入值，则在调用函数时将为该参数使用 `null`。

如果您输入变量数组的名称，Tasker 将尝试将数组值转换为函数期望的对象类型（数组或集合）。

其他 Tasker 变量将以常规方式替换。

这里也可以输入 Java 对象或其字段，无论是内置的还是由先前对 `Java Function` 的调用创建的（例如 `wiman` 或 `arr[0].length`）。

### 返回值

当 Java 函数返回值时，可以将其放入 Tasker 变量或 Java 对象中（或忽略）。

如果将其放入 Tasker 变量中，它会被转换为一段文本，对象本身将丢失，不再可访问。请注意，如果 Java 对象是数组或列表，它将以常规方式分配给多个 Tasker 变量，例如 %val1、%val2...

当返回值被放入 Java 对象时，您可以在稍后的另一个 `Java Function` 和其他操作中访问该对象。

请注意，返回值类是从函数推断的，因此对象名称在不同时间可以引用不同的类。但是，不建议以这种方式重复使用名称！

## 对象

### 创建对象

可以通过填写类名、点击函数选择器并选择名为 `new` 的函数来创建大多数类型的新对象。

值得注意的是，Android API 中的许多类都有特殊的静态函数来获取该类的新实例，例如 `getInstance` 或类似函数。

可以通过在类名后添加 `[]` 来创建数组（也可以是多维的）（或例如 `[][]`）。

这是一个创建 3x5 字符串数组的示例：

```
1. Java Function, arr = new String[][]( 3 )
2. For, %rowno, 0:2
3. Java Function, arr[%rowno] = new String[]( 5 )
```

也可以通过类 `Array` 中的 `newInstance` 函数在本地创建数组。

数组组件可以像普通 Java 一样访问（`arr[0][1]`），无论在哪里支持 Java 对象。

### 对象命名、本地和全局

对象名称可以由任何大小写字母和下划线的组合构成，与 Tasker 变量名不同，名称可以以下划线开头。第一个字母不能是大写，因为这是用于区分对象和类的约定。

类似于 Tasker 变量，如果对象名称全为小写，则 Java 对象在当前任务中是局部的；如果名称中有任何大写字符，则 Java 对象是全局的（可供任何其他任务使用）。全大写名称表示最终（固定）全局对象，无法修改。

关于全局 Java 对象，有三点重要事项需要记住：

- 重要的是在不再需要时删除它们，因为它们可能占用大量内存。
- 与全局 Tasker 变量不同，当 Tasker 被杀死时（例如设备重启），它们会丢失
- 它们的名称只能包含大写或小写字母或下划线。

### 内置对象

- **Android Context**（类 `Context`）- `CONTEXT` - Android 中的许多函数需要上下文对象，这是 Tasker 应用上下文。
- **Image Buffer**（类 `Bitmap`）- `IBUFFER` - 由 Tasker *Image* 操作类别中的函数操作的对象。

### 赋值

在编写 Java 代码时，要使一个名称引用与另一个名称相同的对象，您可以使用以下内容：

```
String a = "hello";
String b = a;
```

现在 a 和 b 都引用同一个对象。

要在 Tasker 中实现此目的，您可以在选择要分配的对象后使用特殊的 `assignTo` 函数。

```
Java Function, a, "hello", assign（或 a = "hello".assign()）
Java Function, b, a, assign（或 b = a.assign()）
```

### 支持对象的 其他操作

**If**

Java 对象可以直接在条件中引用。空值对象被替换为文本表示 `null`。

示例：

```
If, arr[0][0] eq 45
If, arr[0].length > 3
If, lightlevel Equals null
```

您不能进行函数调用，例如 str.charAt( 5 )

**For**

For 操作中的 *Value* 参数可以包括 Java 对象引用，如同 *If* 一样。

```
For, %value, arr
```

将为数组 *arr* 中的每个值重复一次。这也适用于字符串列表和简单对象（布尔等）。

## 其他主题

### 类型转换

Tasker 中的*类型转换*仅用于告诉 Tasker 特定对象的类型。这可能很有用，例如 Tasker 可以显示适合它的函数。

在页面顶部的示例中，`getSystemService` 函数返回一个对象：

```
Java Function, wiman = CONTEXT.getSystemService( %service )
```

由于对象可能是多种管理器之一，Tasker 无法在任务中创建下一个 `Java Function` 操作时轻松选择 WifiManager 函数。

您可以通过在名称前添加类型转换来告诉 Tasker 实际类型：

```
Java Function, (WifiManager) wiman = CONTEXT.getSystemService( %service )
```

### 常量

Tasker 支持 Java 常量的通常命名约定：

- **L** 长整数，例如 `300L`
- **F** 浮点数，例如 `45.6D`
- **D** 双精度浮点数，例如 `45.6D`
- **双引号** 表示字符串，例如 `"hello"`，尽管在许多情况下 Tasker 会推断出意图是字符串
- **单引号** 表示字符，例如 `'x'`

Tasker 将尝试按以下顺序将没有后缀的数字转换为 Java 类型：`int, long, float, double`。

### 泛型类

Tasker 仅完全支持以下泛型类：

- ArrayList\<String>
- ArrayList\<View>
- ArrayList\<Bundle>
- ArrayList\<Integer>
- ArrayList\<Long>
- ArrayList\<Double>
- ArrayList\<Float>

通过在类选择器中选择类，点击函数选择器，然后点击 *new* 来创建它们。

与数组混合的泛型类不能被 Tasker 处理，尽管您可以在函数之间传递此类对象。

### 权限

对于某些函数调用，Android 要求调用应用已声明权限，否则调用将失败。这意味着如果权限不是 Tasker 预先声明的权限之一，则 Java Function 调用将失败。

不幸的是，Android 不允许动态添加权限，因此如果您希望使用需要 Tasker 没有的权限的函数，唯一的选项是生成一个子应用来运行函数（参见 [App Creation](appcreation.md)）。在子配置屏幕中，您可以将 Java Function 调用所需的任何权限添加到子应用中。

### 服务线程

Java 代码由服务以非 UI 线程执行。

一些含义：

- 需要活动的东西将无法工作，例如显示对话框
- 发送意图在某些情况下需要标志 `Intent.FLAG_FROM_BACKGROUND`，也可能需要 `Intent.FLAG_ACTIVITY_NEW_TASK`

### 静态字段

Tasker 目前不支持静态字段（例如 `ContentResolver.EXTRA_SIZE`）。

解决方法是使用反射来获取（或设置）值：

```
res = CONTEXT.getContentResolver();
cls = res.getClass();
fld = cls.getField( EXTRA_SIZE );
%val = fld.get( null );
```
