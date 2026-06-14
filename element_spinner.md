# 场景元素：微调器

## 关于

微调器允许从菜单中选择单个项目。只显示当前选中的项目。点击时显示菜单，选择项目后菜单再次隐藏。

## 参数：来源

项目可以手动填充或来自变量数组。如果是数组，列表显示从第一个索引开始的所有项目；%var(1) %var(2) 等。

如果是手动指定，请点击元素编辑器中的*项目*选项卡来指定项目。默认（最初显示的项目）可通过左侧的复选框选择。

请注意，默认情况下，微调器仅显示文本。要同时显示图标，请长按项目布局中的图标元素（见下文）并选择*显示*。

## 参数：项目布局

指定列表中每个项目的显示方式。每个项目具有完全相同的布局。点击它可以更改布局。每个微调器元素都有自己独特的项目布局。

## 参数：弹出窗口背景颜色

指定点击微调器时显示可能的选择值窗口的背景颜色。

## 事件

- [项目选择](activity_elementedit.md#itemselect)

## 相关操作

- [Element Focus](help/ah_scene_element_focus.md)
- [Element Position](help/ah_scene_element_position.md)
- [Element Size](help/ah_scene_element_size.md)
- [Element Visibility](help/ah_scene_element_visibility.md)
- [Element Depth](help/ah_scene_element_depth.md)
- [Element Value](help/ah_scene_element_value.md)
- [Test Element](help/ah_scene_element_test.md)
