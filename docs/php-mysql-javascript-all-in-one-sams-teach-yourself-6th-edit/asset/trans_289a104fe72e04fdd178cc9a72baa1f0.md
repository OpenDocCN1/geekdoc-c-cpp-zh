

![](img/fd1a045802321d7c8ab685a617971216_639_0.png)

**图 C.1** 提取已下载的 Apache 存档。

![](img/fd1a045802321d7c8ab685a617971216_639_1.png)

**图 C.2** 提取的内容。

右键单击 Apache24 文件夹，并从上下文菜单中选择“剪切”。然后，在文件资源管理器的地址栏中键入 C:\\ 并按 Enter 键导航到 C 驱动器的根目录。在窗口的任何空白区域右键单击，并从上下文菜单中选择“粘贴”将其移动到该目录（参见图 C.3）。

![](img/fd1a045802321d7c8ab685a617971216_640_0.png)

**图 C.3** 移动到 C 驱动器根目录后的 Apache24 文件夹。

在下一节中，您将了解 Apache 配置文件，并最终启动新服务器。

## Apache 配置文件结构

Apache 将所有配置信息保存在文本文件中。主文件是 `httpd.conf`。此文件包含指令和容器，可让您自定义 Apache 安装。指令包含 Apache 的特定设置，例如授权、性能和网络参数。容器指定这些设置所引用的上下文。例如，授权配置可以引用整个服务器、某个目录或单个文件。

### 指令

以下规则适用于 Apache 指令语法：

- 指令参数跟在指令名称之后。
- 指令参数之间用空格分隔。
- 参数的数量和类型因指令而异；有些没有参数。
- 指令占用单行，但可以通过在上一行末尾使用反斜杠字符 ( \ ) 将其延续到下一行。

Apache 服务器文档在 http://httpd.apache.org/docs/2.4/mod/quickref.html 提供了指令的快速参考。您很快就会了解一些基本指令，但应使用在线文档来补充知识。

Apache 指令文档通常遵循以下模型：

- 描述—此条目简要说明该指令。
- 语法—此条目解释指令选项的格式。必需参数以斜体显示；可选参数以斜体和方括号显示。
- 默认值—如果指令有默认值，它将显示在此处。
- 上下文—此条目详细说明指令可以出现的容器或部分。下一节将解释容器。可能的值为服务器配置、虚拟主机、目录和 .htaccess。
- 覆盖—Apache 指令属于不同类别。Override 字段指定哪些指令类别可以出现在 .htaccess 每目录配置文件中。
- 状态—此条目指示指令是内置于 Apache（核心）、属于捆绑模块之一（基础或扩展，取决于是否默认编译）、是多处理模块（MPM）的一部分，还是与 Apache 捆绑但未准备好在生产服务器中使用（实验性）。
- 模块—此条目指示指令所属的模块。
- 兼容性—此条目包含有关哪些版本的 Apache 支持该指令的信息。

文档中对指令的进一步说明紧随这些条目之后，并且末尾可能会出现对相关指令或文档的引用。

## 容器

指令容器（也称为部分）限制指令适用的范围。如果指令不在容器内，则属于默认服务器范围（服务器配置）并应用于整个服务器。

以下是默认的 Apache 指令容器：

- <VirtualHost>—VirtualHost 指令指定一个虚拟服务器。Apache 允许您使用单个 Apache 安装托管不同的网站。此容器内的指令适用于特定网站。该指令接受域名或 IP 地址以及可选端口作为参数。
- <Directory>、<DirectoryMatch>—这些容器允许指令应用于文件系统中的某个目录或一组目录。Directory 容器接受目录或目录模式参数。封闭的指令适用于指定的目录及其子目录。DirectoryMatch 容器允许将正则表达式模式作为参数。例如，以下内容允许匹配 www 目录的所有由四个数字组成的二级子目录，例如以年份和月份命名的目录（0217 表示 2017 年 2 月）：

```
<DirectoryMatch "^/www/(.+/)[0-9]{4}">
```

- <Location>、<LocationMatch>—这些容器允许指令应用于某些请求的 URL 或 URL 模式。它们与 Directory 容器类似。LocationMatch 接受正则表达式作为参数。例如，以下内容定位包含 "/my/data" 或 "/your/data" 的目录：

```
<LocationMatch "^/(my|your)/data$">
```

- <Files>、<FilesMatch>—与 Directory 和 Location 容器类似，Files 部分允许指令应用于某些文件或文件模式。

容器包围指令，如清单 C.1 所示。

## 清单 C.1 容器指令示例

```
<Directory "/some/directory">
    SomeDirective1
    SomeDirective2
</Directory>
<Location "/downloads/*.html">
    SomeDirective3
</Location>
<Files "\.(gif|jpe?g)$">
    SomeDirective4
</Files>
```

指令 `SomeDirective1` 和 `SomeDirective2` 适用于目录 `/some/directory` 及其子目录。`SomeDirective3` 适用于引用 `/downloads/` URL 下带有 `.html` 扩展名的页面的 URL。`SomeDirective4` 适用于所有带有 `.gif` 或 `.jpg` 扩展名的文件。

## 条件求值

Apache 提供对条件容器的支持。仅在满足特定条件时才会处理这些容器中封闭的指令：

- <IfDefine>—如果将特定命令行开关传递给 Apache 可执行文件，则此容器中的指令将被处理。清单 C.2 中的指令仅在将 `-DMyModule` 开关传递给正在执行的 Apache 二进制文件时才会被处理。您可以直接传递此开关，或通过修改 `apachectl` 脚本来传递，如本附录稍后的“Apache 相关命令”部分中所述。

IfDefine 容器还允许您否定参数。也就是说，<IfDefine MyModule> 部分内的指令（注意 MyModule 名称前的感叹号）仅在未将 -DMyModule 参数作为命令行参数传递时才会被处理。

- <IfModule>—仅在作为参数传递的模块存在于 Web 服务器中时，才会处理 IfModule 部分中的指令。例如，Apache 随附一个默认的 httpd.conf 配置文件，该文件为不同的 MPM 提供支持。只有编译到 Apache 中的 MPM 所属的配置会被处理，如清单 C.3 所示。示例的目的是说明只会评估其中一个指令组。

## 清单 C.2 IfDefine 示例

```
<IfDefine MyModule>
LoadModule my_module modules/libmymodule.so
</IfDefine>
```

## 清单 C.3 IfModule 示例

```
<IfModule prefork.c>
StartServers 5
MinSpareServers 5
MaxSpareServers 10
MaxClients 20
MaxRequestsPerChild 0
</IfModule>
<IfModule worker.c>
StartServers 3
MaxClients 8
MinSpareThreads 5
MaxSpareThreads 10
ThreadsPerChild 25
MaxRequestsPerChild 0
</IfModule>
```

## ServerRoot 指令

ServerRoot 指令接受单个参数：指向服务器所在目录的目录路径。其他指令中的所有相对路径引用均相对于 ServerRoot 的值。如果您如前所述在本附录中在 Linux/UNIX 上从源代码编译了 Apache，则 ServerRoot 的默认值为 /usr/local/apache2。Mac OS X 用户的 ServerRoot 默认为 /Library/WebServer。如果您在 Windows 上使用了 Apache Lounge 二进制文件，则 ServerRoot 为 C:\Apache24。

