

## C++/Qt 设置

要充分利用本书，您需要在计算机上安装 Qt 4.6 或更高版本以及 C++ 编译器。以下章节介绍了在三大主要桌面平台上设置 Qt 的推荐流程。

### E.1 C++/Qt 设置：开源平台

大多数 UNIX 派生平台均原生提供开源开发工具（ssh、bash、gcc）。¹

当我们讨论特定于 UNIX 派生平台（Linux、BSD、Solaris 等）的内容时，将使用 *nix 作为“大多数 UNIX 变体”的简称。

另一个重要的缩写是 POSIX，代表可移植操作系统接口（Portable Operating System Interface for UNIX）。这一系列应用程序编程接口（API）标准的开发由 IEEE（电气和电子工程师协会）赞助，该组织面向工程师、科学家和学生，最以制定计算机和电子行业标准而闻名。²

¹ 在 Mac OSX 上，您需要安装 Xcode 才能获得 C++ 编译器和 make 工具。
² 如果我们想为“nix”编写 POSIX 正则表达式（第 14.3 节），它可能如下所示：[lin|mac-os|un|solar] ir|[utr][ai][hp] [lu]?[sx]。

本节适用于安装了 *nix 系统的计算机的读者。

为本书准备计算机的第一步是确保您可以使用完整的 Qt 安装。除了源代码和编译后的库代码外，这还包括 Qt Assistant 文档系统、程序示例和 Qt Creator 程序。

> # Qt SDK
> 
> Qt SDK 包含针对特定编译器构建的 Qt 库、助手、设计器和 qtcreator。它推荐用于在所选开发平台上快速设置。

要查看系统中已安装的 Qt 版本（如果有），请先运行以下命令：

```
which qmake
qmake -v
```

第一个命令的输出会告诉您 qmake 可执行文件的位置。如果输出如下所示：bash: qmake: command not found，则可能是因为

- 未安装“完整”版 Qt（包括开发工具）。
- 已安装，但您的 PATH 未包含 /path/to/qt/bin。
- 由包管理器以 qmake-qt4 的名称安装，以避免与 Qt3 中同名可执行文件发生冲突。

如果可以运行，qmake -v 提供版本信息。如果它报告 Using Qt version 4.x.y，请使用 which 命令检查这些其他 Qt 工具是否可用：moc、uic、assistant、designer 和 qtcreator。

如果找到所有这些可执行文件且版本匹配，则 Qt 已安装并可供使用。

如果这些测试表明您安装了较早版本或未安装 Qt，或者缺少某些 Qt 组件，则需要构建或安装最新版本的 Qt，并在路径中将 Qt 可执行文件设置为默认值。

### 从软件包安装 Qt

使用 *nix 包管理器（例如 apt、zypper、aptitude、xpackage、synaptic、yum 等），您可以轻松快速地安装构成 Qt 的软件包。请记住，它可能被拆分为许多小部分，您可能全部需要。以下是 2011 年 Debian wheezy 系统上可用的 Qt 4.7 软件包列表：

```
[ROOT@lazarus]# apt-cache search qt4
libqt4-assistant - transitional package for Qt 4 assistant module
libqt4-core - transitional package for Qt 4 core non-GUI runtime libraries
libqt4-dbg - Qt 4 library debugging symbols
libqt4-dbus - Qt 4 D-Bus module
libqt4-declarative - Qt 4 Declarative module
libqt4-declarative-folderlistmodel - Qt 4 folderlistmodel QML plugin
libqt4-declarative-gestures - Qt 4 gestures QML plugin
libqt4-declarative-particles - Qt 4 particles QML plugin
libqt4-designer - Qt 4 designer module
libqt4-dev - Qt 4 development files
libqt4-gui - transitional package for Qt 4 GUI runtime libraries
libqt4-help - Qt 4 help module
libqt4-network - Qt 4 network module
libqt4-opengl - Qt 4 OpenGL module
libqt4-opengl-dev - Qt 4 OpenGL library development files
libqt4-phonon - Qt 4 Phonon module
libqt4-qt3support - Qt 3 compatibility library for Qt 4
libqt4-script - Qt 4 script module
libqt4-scripttools - Qt 4 script tools module
libqt4-sql - Qt 4 SQL module
libqt4-sql-ibase - Qt 4 InterBase/FireBird database driver
libqt4-sql-mysql - Qt 4 MySQL database driver
libqt4-sql-odbc - Qt 4 ODBC database driver
libqt4-sql-psql - Qt 4 PostgreSQL database driver
libqt4-sql-sqlite - Qt 4 SQLite 3 database driver
libqt4-sql-sqlite2 - Qt 4 SQLite 2 database driver
libqt4-sql-tds - Qt 4 FreeTDS database driver
libqt4-svg - Qt 4 SVG module
libqt4-test - Qt 4 test module
libqt4-webkit - transitional package for Qt 4 WebKit module
libqt4-webkit-dbg - transitional package for Qt 4 WebKit debugging symbols
libqt4-xml - Qt 4 XML module
libqt4-xmlpatterns - Qt 4 XML patterns module
libqt4-xmlpatterns-dbg - Qt 4 XML patterns library debugging symbols
qt4-demos - Qt 4 examples and demos
qt4-demos-dbg - Qt 4 examples and demos debugging symbols
qt4-designer - graphical designer for Qt 4 applications
qt4-dev-tools - Qt 4 development tools
qt4-doc - Qt 4 API documentation
qt4-doc-html - Qt 4 API documentation (HTML format)
qt4-qmake - Qt 4 qmake Makefile generator tool
qt4-qmlviewer - Qt 4 QML viewer
qt4-qtconfig - Qt 4 configuration tool
[ROOT@lazarus]#
```

如您所见，在 Debian 中，Qt 4 已被拆分为许多独立的软件包，以便软件包维护者在部署时拥有更大的灵活性。开发时，您需要大多数 Qt 4 软件包，尤其是 `-core`、`-dev`、`-doc`、`-dev-tools`、`-designer` 和 `-dbg`（用于调试符号），如果您想使用发行版版本的 Qt 调试程序。

### 从源代码下载

您可以从 qt.nokia.com 下载、解压并编译最新的开源 tarball。³ 如果您有 Qt SDK，可以运行 Updater 并选择 Qt Sources，将其下载到 Qt SDK 目录中。请务必也选择 demos 和 examples。

> **提示**
> 
> 在 Debian 中，可以使用单个命令自动安装构建另一个 Debian 软件包所需的所有工具和库。当您想要从源代码构建任何流行的开源工具时，可以利用此功能。有关更多信息，请参阅附录 D，“面向程序员的 Debian 快速入门指南”。
> 
> apt-get build-dep libqt4-dev

> **注意**
> 
> **tarball** 是由 **tar** 命令（磁带归档）生成的文件，它可以将命令行中指定的许多文件合并为一个文件（通常带有 `.tar` 扩展名），以便于存储或传输。合并后的文件通常使用 `gzip` 或 `bzip2` 等实用程序进行压缩，这些实用程序会将 `.gz` 或 `.bz` 扩展名附加到 tar 文件。

³ http://qt.nokia.com/downloads

解压 tarball 的命令行取决于其创建方式。通常可以从其扩展名判断。

```
tar -vxf whatever.tar		// uses the "verbose" switch
tar -zxf whatever.tar.gz	// compressed with gzip
tar -zxf whatever.tgz		// also compressed with gzip
tar -jxf whatever.tar.bz2	// compressed with bzip2
```

tar 文件可以保留目录结构，并具有许多选项和开关。您可以通过键入以下命令阅读这些实用程序的在线文档：

```
info tar
info gzip
info bzip2
```

Qt 源代码 tarball 包含 Qt 库的完整源代码，以及大量带有完整参考文档的示例、教程和扩展。tarball 包含简单的安装说明（在 README 和 INSTALL 文件中）以及 configure --help 消息。在尝试从任何开源 tarball 安装软件之前，请务必阅读 README 文件。

从源代码编译可能需要两到三小时（取决于系统速度），但值得花时间。示例 E.1 显示了我们用于配置 Qt 4.7 的选项。

### 示例 E.1 /bin/qtconfigure

```
#!/bin/sh
# specify -phonon if you want to build the audiojukebox exercise or
# any of the Phonon examples.
# replace username with your username, and qt473 with your version of
# Qt
./configure -phonon -fast -prefix /home/username/Trolltech/Qt473
```

配置 Qt 后，键入 make 然后安装它。

