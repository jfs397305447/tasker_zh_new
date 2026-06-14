# 图标

## 概述

Tasker 可以使用四类图标：

**应用图标**、**内建图标**、**图标集** 和 **用户安装的图标**。

在某些地方，也可以使用存储在本地媒体上的任何图像作为图标。

## 应用图标

这些取自设备上安装的应用程序。

次要说明：如果应用程序的图标发生变化，可以通过使用新图标创建一个小工具然后重新启动来强制更新先前创建的小工具/快捷方式。

## 内建图标

这些随 Tasker 一起提供，保存在设备的内存中。

## 图标集

[Ipack](http://ipack.dinglisch.net) 是一种免费的开放格式，用于在 Android 应用程序之间共享图标集。图标集可以从 [Play Store](http://market.android.com/search?q=ipack) 或 [Ipack 网站](http://ipack.dinglisch.net/download.html) 安装。

设置图标时，您会注意到一个标有 **下载更多图标** 的项目。点击它将根据您拥有的 Tasker 版本使用适当的来源。

## 用户安装的图标

您也可以将自己的图标直接安装到 Tasker 的图标目录 **/sdcard/Tasker/.icn/**。确保图标在子目录中。子目录也应该只有一层深度（没有子子目录）。

图标必须为 PNG 格式。

**示例**：一个名为 **Christmas** 的双图标集会将两个文件放在以下位置：

```
/sdcard/Tasker/.icn/Christmas/santa.png
/sdcard/Tasker/.icn/Christmas/snowman.png
```
