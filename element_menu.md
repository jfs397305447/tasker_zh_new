# 场景元素：菜单

## 关于

菜单显示可变数量的项目，可以为列表中的每个项目定义单独的操作、文本和图标。

## 参数：来源

项目可以手动填充或来自变量数组。如果是数组，列表显示从第一个索引开始的所有项目；%var(1) %var(2) 等。

如果是手动指定，请点击元素编辑器中的*项目*选项卡来指定项目。

## 参数：选择模式

有三种选择模式：

- single：点击一个项目会取消选择任何其他已选项目
- multi：可以同时选择多个项目
- none：点击项目永远不会选中它

选中的项目会高亮显示。有两种方法可以找出选中的项目：

- 在*项目点击*元素事件选项卡下分配任务。每次点击项目时，选中的项目可在局部变量 *%select_indices* 中获取
- 使用操作 `Element Get Value` 随时查询选中的项目

## 参数：项目布局

指定列表中每个项目的显示方式。每个项目具有完全相同的布局。点击它可以更改布局。每个菜单元素都有自己独特的项目布局。

有两个预定义的布局可供选择（点击放大镜图标）。"图标和文本"是默认值。

## 事件

- [项目点击，项目长按](activity_elementedit.md#tap)

## 相关操作

- [Menu](help/ah_menu.md) - 允许轻松显示带有标题和单个菜单元素的对话框。使用菜单操作时，项目在操作本身中配置，而不是在菜单元素中。
- [Element Position](help/ah_scene_element_position.md)
- [Element Size](help/ah_scene_element_size.md)
- [Element Visibility](help/ah_scene_element_visibility.md)
- [Element Depth](help/ah_scene_element_depth.md)
- [Test Element](help/ah_scene_element_test.md)
