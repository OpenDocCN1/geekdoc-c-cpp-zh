

huput 的源代码是

```sh
#! /bin/sh
# 10-6-88 (wdc) send file(s) to rje directory
#
case $# in
0|1) echo "usage: $0 file[ ...] user";;
*) list=$*
   shift 'expr $# - 1'
   login=$1
   if pw=$(grep "^$login:" /etc/passwd)
   then rje=$(echo $pw | cut -d: -f6)/rje
   if [ -d $rje -a -w $rje ]
   then set $list
   while [ $# -gt 1 ]
   do file=$rje/`basename $1`
   if cp $1 $rje
   then chown $login $file
   echo $file
   fi
   shift
   done
   else echo "Can't write to rje of login\07"
   fi
   else echo 'No such login!\07'
   fi;;
esac
#
# 10-4-96 (wdc) -- force /bin/sh
```

huput 实用程序也是一个 UNIX shell 脚本。它在主要的 case 语句中包含一系列嵌套的 if 语句。第一个 shift 语句使用算术表达式（包含在反引号中）的值作为参数。这是一种棘手的结构。有关更多信息，请参阅我的书《UNIX 高级主题》第 2 章（Leach, 1994）或第二版 AfterMath 版（Leach, 2012）。

login 参数的值使用名为 grep 的 UNIX 模式匹配实用程序与密码文件 /etc/passwd 中的条目进行比对。如果匹配，则将文件发送到目标用户的 rje 目录中。chown 实用程序用于更改归档文件的所有权，将其分配给接收者。

本节中描述的最后一个脚本名为“unstow”。该脚本将 UNIX cpio 格式的单个归档文件展开到包含归档中文件的目录。unstow 实用程序的语法为

```
unstow archive_name
```

unstow 的源代码是

```sh
#! /bin/sh
# 2-7-88 (wdc) get all files out of archive
#
case $# in
1) cpio -idmv < $1;;
*) echo 'Usage: unstow source';;
esac
#
# 10-4-96 (wdc) -- force /bin/sh
```

幸运的是，此脚本比前两个更简单。与之前一样，脚本的第一条语句强制使用 Bourne shell。它还会暂时限制用户的环境。case 语句用于控制执行流程，脚本文档齐全。

显然，不同的环境需要不同的交付脚本。此处介绍的脚本高度面向 UNIX，可能不直接适用于任何其他环境。但是，许多交付场景的原则是相同的：

- 必须始终授予用户或安装程序对文件的访问权限，以便可以更改任何权限。
- 为了方便编程，暂时限制用户的环境。
- 有必要提供包装器来隐藏用户对晦涩操作系统实用程序的使用，尤其是具有许多选项的实用程序。
- 创建归档并传输它，比要求用户传输多个文件更容易。

作为关于交付的最后一点说明，使用归档和压缩格式可以减少网络流量，因此对其他用户是体贴的。

## 7.2 安装

软件安装通常非常耗时。例如，操作系统安装通常是一个称为“引导”的顺序过程。也就是说，操作系统的一部分（所谓的微内核）软件通常必须首先加载。之后，使用第一部分来安装第二部分（整个内核和根文件系统）。然后，第二部分用于安装其他部分（例如完整的 /var 文件系统），以此类推。

由于本章之前提到的关于交付过程中潜在故障的问题，成功的软件安装通常取决于对系统中已安装软件的精确了解。必须记录不一致之处，特别是在进行重大软件升级时。最好的安装软件实用程序通常包括安装日志以帮助故障排除。

我们明确指出，同样的思想（如果不是相同的具体细节）也适用于“Setup”和 Microsoft Windows（多个版本）的 Windows Installer、Stuff Expander、Mac 的 VISE 安装程序等实用程序。这些实用程序通常使用格式化的文本文件调用。

作为 Setup 实用程序使用的示例，接下来给出了我们之前讨论过的由 Aaron Rogers、Sean Armstrong 和 Melvin Henry 开发的 OSA 分析器安装输入文件的一小部分。请注意，该文件指示可执行文件的名称、可以找到库文件的路径、指向动态链接库 (DLL) 的链接，以及对 Windows 注册表的检查，以确定最新版本的库文件是否存在或需要更新。

```
[Bootstrap]
SetupTitle=Install
SetupText=Copying Files, please stand by.
CabFile=Omega Source Analyzer.CAB
Spawn=Setup1.exe
Uninstall=st6unst.exe
TmpDir=msftgws.pdw
[IconGroups]
Group0=Omega Source Analyzer v1.0
PrivateGroup=True
Parent0=$(Programs)
[Omega Source Analyzer v1.0]
Icon1=""Omega Source Analyzer.exe""
Title1=Omega Source Analyzer v1.0
StartIn1=$($AppPath)
[Setup]
Title=Omega Source Analyzer v1.0
DefaultDir=$(ProgramFiles)\osaproj
AppExe=Omega Source Analyzer.exe
AppToUninstall=Omega Source Analyzer.exe
```

在本节的其余部分，我们将描述 dmalloc 共享软件解决方案，以解决大多数标准 C 库内存分配函数的一些问题。该软件可通过 FTP 从 dmalloc.com 网站获得。该软件是一种改进 C malloc() 函数的 CASE 工具。我们注意到，共享软件是解决获取付款问题的简单方案。该网站包含 dmalloc 库、配置脚本和其他有用项目。

安装日志中的最后两条语句说明了 dmalloc 软件作者对软件安装程序的知识和经验水平所做的隐含假设。

**请检查 Makefile 和 conf.h，以确保得到合理的配置值。**
**在运行 ‘make’ 之前，您可能需要更改 settings.h 中的值。**

“合理的配置值”这一术语只有对 Linux 足够熟悉、能够判断配置值是否“合理”的安装程序才有意义。同样的说法适用于任何考虑修改文件 settings.h 或任何其他头文件的人。

将此安装过程与大多数个人计算机软件相关的安装过程进行比较。一个软件包（恰当地称为安装程序）可以是可供一般使用的多用途包，也可以是专门为该应用程序设计的包。安装程序软件通常会提示用户选择安装目录，并自动完成其余操作。

这种安装过程要简单得多，至少在正常工作时是这样。困难在于与系统上已存在的其他软件可能发生冲突。如果没有安装日志和对关键文件存储位置的了解，解决此类冲突可能非常困难。

选择的安装过程类型在很大程度上取决于预期用户。软件交付中描述的三种场景反映了可能的用户，因此也反映了安装过程的自动化程度。

关于安装程序，尤其是个人计算机系统，还有最后一点要说明。虽然它们确实需要一些详细的系统知识，但诸如 Microsoft Windows（各种版本）的 Setup 安装程序之类的实用程序在使用时不需要任何特殊的许可安排。

云中的安装呢？从许多方面来看，云计算非常适合软件组件的安装，因为在为所需应用程序设计的适当规模的精心设计的云中，安装过程不会造成干扰。

## 7.3 文档

即使是具有最直观用户界面的最佳软件也需要某种形式的文档。文档可以采用以下任何形式：

- 内部文档（嵌入在源代码文件中）
- 以需求和设计文档形式的外部文档

