变量拆分
将给定变量的值拆分为多个子变量。

每次在变量值中遇到Splitter后，都会使用%VARX为名新建变量，其中"X"每次递增"1"。

如果选中了删除基数，则拆分后会删除原变量。

范例：%VAR包含"I;like;humus"。当操作Variable Split/%VAR/;/Yes后，%VAR会被三个变量所取代：%VAR1、%VAR2，及%VAR3，分别包含"I"、"like"，及"humus"。
