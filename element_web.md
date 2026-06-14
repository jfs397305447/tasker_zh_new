# 场景元素：网页

## 关于

*网页*元素就像一个浏览器窗口。

## 参数：模式/来源

这些参数决定如何获取 WebView 的内容。

- **URI**：*来源*参数引用一个 URI（例如 http://），WebView 应从该 URI 检索内容。
- **文件**：*来源*参数包含本地文件路径，WebView 应从该路径检索内容。
- **直接**：*来源*参数直接指定要加载的 HTML 和/或 JavaScript 内容。

## 参数：允许电话访问

如果选中，WebView 中的内容被允许访问本地设备文件、数据存储，并可以运行 JavaScript，包括 Tasker 的 [JavaScript 接口函数](javascript.md)。

这是一个非常强大的功能，因为它允许 WebView 呈现复杂且功能强大的界面，但只应在您完全信任指定内容来源的情况下启用。

请注意，对本地文件的引用必须是绝对路径（包含目录），即使 WebView 来源指定为文件，例如 `/sdcard/myfiles/scripts.js`。

## 参数：自我处理链接

如果选中，链接将由 WebView 本身处理，否则将传递给系统处理（例如由默认 Web 浏览器处理）。

## 参数：支持弹出窗口

如果此参数**未**选中，则生成弹出窗口的 HTML 元素（例如表单中的选择元素）在激活时会崩溃场景。

如果此参数**已**选中，当场景被隐藏并重新显示时，其某些状态将丢失，例如正在显示的页面部分、缩放级别。

## 事件

- [链接点击](activity_elementedit.md#linktap)
- [页面加载](activity_elementedit.md#pageloaded)

## 相关操作

- [Element Web Control](help/ah_scene_element_web_control.md)
- [Element Focus](help/ah_scene_element_focus.md)
- [Element Position](help/ah_scene_element_position.md)
- [Element Size](help/ah_scene_element_size.md)
- [Element Visibility](help/ah_scene_element_visibility.md)
- [Element Depth](help/ah_scene_element_depth.md)
- [Test Element](help/ah_scene_element_test.md)

## 另请参见

[元素编辑器](activity_elementedit.md) 屏幕。
