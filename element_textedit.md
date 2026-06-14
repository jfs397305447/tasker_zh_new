# 场景元素：文本编辑

## 关于

标准 Android 文本输入框。

TextEdit 元素不能出现在叠加层场景中。

## 参数：文本

这是要在元素中显示的**初始**文本，任何变量都已替换。

请注意，如果*文本*包含变量，一旦显示了元素，变量值的更改将**不会**反映在文本框的可见内容中。此限制的原因是用户可以随时通过输入更改文本框内容，因此无法追踪变量内容应该在哪里，甚至无法追踪它们是否仍然存在。

## 参数：位置

文本在其框内的放置位置

## 参数：文本宽度缩放

水平缩放因子，用于压缩（负值）或拉伸（正值）文本。

## 事件

- [文本更改](activity_elementedit.md#text)
- [焦点](activity_elementedit.md#focus)

## 相关操作

- [Element Text](help/ah_scene_element_text.md)
- [Element Text Colour](help/ah_scene_element_text_colour.md)
- [Element Border](help/ah_scene_element_border.md)
- [Element Back Colour](help/ah_scene_element_background_colour.md)
- [Element Focus](help/ah_scene_element_focus.md)
- [Element Position](help/ah_scene_element_position.md)
- [Element Size](help/ah_scene_element_size.md)
- [Element Visibility](help/ah_scene_element_visibility.md)
- [Element Depth](help/ah_scene_element_depth.md)
- [Test Element](help/ah_scene_element_test.md)

## 另请参见

[元素编辑器](activity_elementedit.md) 屏幕。
