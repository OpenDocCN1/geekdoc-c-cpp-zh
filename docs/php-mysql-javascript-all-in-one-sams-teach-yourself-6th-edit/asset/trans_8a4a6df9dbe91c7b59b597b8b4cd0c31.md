

## 在 Linux/UNIX 上安装 Apache

本节介绍如何在 Linux/UNIX 上安装 Apache 2.4.26 的全新构建。从源代码成功安装 Apache 所需的一般步骤如下：

- 1. 下载并解压软件分发文件。
- 2. 运行配置脚本。
- 3. 编译代码并安装它。

以下各部分将详细描述这些步骤。

### 下载 Apache 源代码

官方 Apache 下载站点位于 http://httpd.apache.org/download.cgi。您可以找到几种使用不同压缩方法打包的 Apache 源代码版本。分发文件首先使用 tar 实用程序打包，然后使用 gzip 工具或 bzip2 实用程序压缩。如果系统中已安装 gunzip 实用程序，请下载 *.tar.gz 版本。该实用程序默认包含在 FreeBSD 和 Linux 等开源操作系统中。如果系统中没有 gunzip（许多商业 UNIX 操作系统的默认安装中不包含它），请下载 *.tar.bz2 文件。

您要下载的文件名称类似于 httpd-VERSION.tar.gz，其中 VERSION 是 Apache 的最新版本。例如，Apache 版本 2.4.26 分发为名为 httpd-2.4.26.tar.gz 的文件。

### 解压源代码

如果您下载了使用 gzip 压缩的 tarball（其后缀为 tar.gz），可以使用 gunzip 实用程序（gzip 发行版的一部分）对其进行解压。

> 注意
> Tarball 是使用 tar 实用程序打包的软件的常用昵称。

您可以键入以下命令来解压和解包软件：

```
gunzip < httpd-2.4.26.tar.gz | tar xvf -
```

解压 tarball 会创建一个目录结构，顶级目录名为 httpd-VERSION。将当前目录更改为此顶级目录，以准备配置软件。

## 准备构建 Apache

您可以使用顶级分发目录中的 configure 脚本来指定生成的二进制文件将具有哪些功能。默认情况下，Apache 使用一组静态编译的标准模块进行编译，并安装在 /usr/local/apache2 目录中。如果您对这些设置满意，可以发出以下命令来配置 Apache：

```
./configure
```

但是，为附录 D“安装和配置 PHP”中的 PHP 安装做准备，您需要确保 mod_so 已编译到 Apache 中。该模块以 UNIX 共享对象 (*.so) 格式命名，允许在 Apache 中使用 PHP 等动态模块。要将 Apache 配置为安装在特定位置（在此例中为 /usr/local/apache2/）并启用 mod_so 的使用，请发出以下命令：

```
./configure --prefix=/usr/local/apache2 --enable-so
```

configure 脚本的目的是查找与查找库、编译时选项、平台特定差异等相关的所有内容，并创建一组称为 makefile 的特殊文件。Makefile 包含执行不同任务（称为目标）的说明，例如构建 Apache。make 实用程序读取这些文件并执行目标的任务。如果一切顺利，执行 configure 后，您将看到与刚刚执行的不同检查相关的一组消息，并返回到提示符：

```
...
configure ok
creating test/Makefile
config.status: creating docs/conf/httpd.conf
...
config.status: executing default commands
$
```

如果 configure 脚本失败，将出现警告，提醒您查找必须安装的其他软件，例如编译器和库。安装任何缺失的软件后，您可以在删除顶级目录中的 config.log 和 config.status 文件后，再次尝试 configure 命令。

> **注意**
> 如果配置过程以警告结束，指出您未安装 APR，请访问 http://apr.apache.org/ 并下载 APR 和 APR-util 包，将它们解压到 httpd-VERSION 源目录的 srclib 子目录中。安装后，重新运行 configure 命令。
>
> 同样，如果配置过程以警告结束，指出您未安装 PCRE，请访问 http://www.pcre.org/ 并下载文件，根据网站上的说明在系统上安装 PCRE。安装 PCRE 后，重新运行 configure 命令。
>
> 这两项要求都是 Apache 2.4.x 安装过程要求的更改，与 Apache 2.2.x 过程不同。

## 构建和安装 Apache

make 实用程序读取 makefile 中存储的信息并构建服务器和模块。在命令行中键入 make 以构建 Apache。您将看到几条指示编译进度的消息，并最终返回到提示符。

```
make
```

编译完成后，您可以在提示符下键入 make install 来安装 Apache。因为 make 会尝试将 Apache 安装在系统目录 (/usr/local) 下，因此此步骤您可能需要使用 sudo 或 su 提升帐户权限。

```
sudo make install
```

makefile 随后会安装文件和目录，并将您返回到提示符：

```
...
Installing header files
Installing build system files
Installing man pages and online manual
...
make[1]: Leaving directory '/usr/local/bin/httpd-2.4.26'
$
```

Apache 分发文件现在应位于 /usr/local/apache2 目录中，如 configure 命令中的 --prefix 开关所指定。要测试 httpd 二进制文件是否正确构建，请在提示符下键入以下内容：

/usr/local/apache2/bin/httpd -v

您应该看到以下输出（您的版本和构建日期会有所不同）：

```
Server version: Apache/2.4.26 (Unix)
Server built: June 26 2017 19:56:22
```

除非您想了解如何在 Mac OS X 或 Windows 上安装 Apache，否则请跳至“Apache 配置文件结构”部分，了解 Apache 配置文件。

## 在 Mac OS X 上安装 Apache

幸运的是，Apache 已预装在 Mac OS X 上。默认情况下，Apache 服务器二进制文件位于 /usr/sbin/httpd。诸如 httpd.conf（Apache 的主配置文件）之类的配置文件位于 /etc/httpd。因为 Apache 已准备就绪并完全可以使用 PHP，请跳至“Apache 配置文件结构”部分，了解有关 Apache 配置文件及其使用方法的更多信息。

> **注意** 如果您想为 Mac OS X 使用一站式包安装程序，可以参考附录 A“随 XAMPP 快速入门指南”中的 XAMPP 示例，也可以从 http://www.mamp.info 安装 MAMP 包。

## 在 Windows 上安装 Apache

Apache 2.4 可在大多数 Windows 平台上运行，并与早期的 Windows 版本相比提供了更高的性能和稳定性。您可以从源代码构建 Apache，但由于并非许多 Windows 用户都有编译器，本节将介绍安装预编译二进制文件。

Apache 软件基金会不为 Windows 提供编译的二进制版本。但是，有许多信誉良好的第三方网站会编译和维护版本，以造福希望运行 Apache 服务器版本的 Windows 用户。其中一个网站是位于 http://www.apachelounge.com 的 Apache Lounge。

不同网站可能以不同方式打包 Apache。Apache Lounge 提供可下载和提取的 ZIP 存档，因此安装过程实际上只不过是将存档内容移动到相应目录中。

准备好开始时，请访问 http://apachelounge.com/download/，查找适合您系统的下载链接，并下载 ZIP 存档。您要下载的文件名称类似于 `httpd_VERSION-NN-VC.zip`，其中 `VERSION` 是 Apache 的最新版本，`NN` 指示 32 位或 64 位二进制文件，而 `VC` 是软件编译所依据的 Visual C 编译器库的版本。例如，适用于 64 位系统并使用 VC 15 的 Apache 版本 2.4.26 分发为名为 `httpd-2.4.26-Win64-VC15.zip` 的文件。

下载完成后，右键单击存档，并从上下文菜单中选择“全部提取...”，如图 C.1 所示。

对话框将提示您指定提取目标。暂时保留默认路径并单击提取。存档将被提取到当前目录中的一个新文件夹中，该文件夹名称与存档类似。

Windows 提取 ZIP 存档的内容后，进入新目录。您将看到一个 `Apache24` 文件夹和一些其他伴随分发文件，如图 C.2 所示。

