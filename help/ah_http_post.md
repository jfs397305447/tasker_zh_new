# HTTP Post

向Web服务器发送HTTP POST请求。

响应码存储在%HTTPR中。响应码为-1表示发出请求时出现问题。如果内容类型是基于文本的（最大4K），则任何返回的数据都存储在变量%HTTPD中。

返回的header字段存储在局部变量数组%header中（%header1、%header2等）。

示例：向脚本发送一些数据

Server:Port www.small.com [未指定端口，使用端口80]
Path: cgi-bin/grinder.pl
Data:
name=Fred
hair=Blond
Timeout: 30 [30秒后读取超时]
Content-Type: [默认为：x-www-form-urlencoded，如果未指定则使用服务器值]
File: results.html [可选：将返回的数据存储在/sdcard/results.html]

如果Content-Type是x-www-form-urlencoded，则数据必须按示例中的格式设置，键和值将自动编码。

Server:Port可以以a) https://开头，以要求安全可信的连接；b) username:password@开头，以向请求添加Basic Authorization header字段。

Cookies参数的格式为：

name1=valuu1;name2=value2

忽略SSL锚点错误：仅适用于https连接，忽略此类错误会使连接受到中间人攻击。
