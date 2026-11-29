

每种Unix变体以略有不同的方式实现其版本，但尽管命令的实现在某些系统上可能有所不同，核心命令及其功能遵循两种主要变体之一的原则。大多数Unix版本使用SVR4（System V），并将BSD组件作为选项添加，以实现最大互操作性。这一点在命令上尤其明显；例如，大多数系统上都有两个版本的ps命令（用于显示进程）。一个版本的ps可能位于/usr/bin/ps（System V版本），而另一个可能存在于/usr/ucb/bin（BSD版本）；命令的操作类似，但提供输出或接受可选组件的方式不同。

许多供应商都尝试过标准化Unix操作系统。最成功的尝试是非商业性电气与电子工程师学会的产品，即标准1003（IEEE 1003），也称为POSIX（可移植操作系统接口）标准。该标准还在国际标准化组织下注册为ISO/IEC 9945-1。

POSIX标准与Single Unix Specification（SUS）标准合并，成为所有Unix变体的一个集成标准。它保留了POSIX标准的名称。并非所有Unix版本都严格遵循POSIX标准，但大多数都遵守标准中概述的主要原则。早期的Unix系统主要是像大多数待售软件一样的商业商品；要运行操作系统，通常需要为此付费。1984年，一位名叫Richard Stallman的工程师开始着手GNU项目，该项目旨在创建一个类似Unix且任何人都可以自由分发和使用的操作系统。他目前运营自由软件基金会（http://gnu.org/fsf/fsf.html），他及其支持者创建的许多程序都用于商业和开源版本的Unix中。

GNU代表GNU's not unix，这是一个递归缩写。GNU项目希望创建一个类Unix操作系统，而不是Unix衍生版（那将意味着它是Unix的源代码副本）。1991年，芬兰研究生Linus Torvalds开始开发名为Linux的类Unix系统。Linux实际上是内核（内核将在本章后面讨论），而大多数人熟悉的工具、shell和文件系统部分是其他人（通常是GNU组织）的创作。随着Linux项目势头增强，它成长为Unix市场上的主要竞争者。

许多人最初是通过Linux接触Unix的，Linux使桌面机器能够使用曾经价值数千美元的Unix机器的功能。Linux的优势在于其渐进式许可，允许软件免费分发且无需版税要求。对最终用户的唯一要求是，对软件所做的任何更改都必须提供给社区中的其他人，从而使软件以惊人的速度成熟。Linux分发所依据的许可证称为GNU公共许可证（GPL），可在 http://gnu.org/licenses/licenses.html 获取。

另一种广受欢迎的免费Unix变体是BSD软件家族，它使用非常宽松的BSD许可证（http://opensource.org/licenses/bsd-license.php）。该许可证允许免费修改，无需将软件源代码提供给他人。

在具有里程碑意义的1994年诉讼和解后，BSD Unix成为可自由分发的系统，并演变为NetBSD、FreeBSD和OpenBSD项目，同时也是Darwin（Mac OS X所基于的技术）的底层技术。这些可免费获得的Unix衍生版为Unix操作系统注入了新的活力，该系统曾因Microsoft Windows的强势推进而经历衰退。此外，Apple已成为Unix系统的最高销量供应商。现在，Unix正在企业环境和最终用户桌面市场中向前发展。

## 系统启动

如果您的计算机上安装了Unix操作系统，则只需打开电源即可使其运行。

一旦打开电源，系统便开始启动，最终会提示您登录系统，这是登录系统并用于日常活动的过程。

## 登录Unix

初次连接到UNIX系统时，您通常会看到类似以下的提示：

![](img/d42fbffd42ac2275b084d10611d05351_23_0.png)

## 登录方法：

- 1. 准备好您的userid（用户标识）和密码。如果您还没有这些，请联系系统管理员。
- 2. 在登录提示符处输入您的userid，然后按ENTER。userid区分大小写，因此请务必按照系统管理员的指示准确输入。
- 3. 在密码提示符处输入您的密码，然后按ENTER。密码也区分大小写。
- 4. 如果您提供了正确的userid和密码，则将被允许进入系统。请阅读屏幕上出现的信息和消息，如下所示：

```
login : amrood
amrood's password:********
Last login: Sun Jun 14 09:32:32 2009 from 62.61.164.73
[amrood]$
```

您将获得一个命令提示符（有时称为$提示符），在其中输入所有命令。例如，要查看日历，需要按以下方式输入cal命令：

```
[amrood]$ cal
June 2009
Su Mo Tu We Th Fr Sa
1 2 3 4 5 6
7 8 9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30
[amrood]$
```

## 更改密码

所有Unix系统都需要密码，以帮助确保您的文件和数据归您所有，并且系统本身免受黑客和破解者的侵害。更改密码的步骤如下：

- 1. 首先，如下所示在命令提示符处输入passwd。
- 2. 输入您当前使用的旧密码。
- 3. 输入新密码。始终保持密码足够复杂，以免他人猜测。但请确保您记住它。
- 4. 您需要通过再次输入来验证密码。

```
[amrood]$ passwd
Changing password for amrood
(current) Unix password:*******
New UNIX password:*******
Retype new UNIX password:*******
passwd: all authentication tokens updated successfully
[amrood]$
```

注意：我放置星号（*）只是为了向您显示需要输入当前密码和新密码的位置，否则在您的系统上，输入时不会显示任何字符。

## 列出目录和文件

UNIX中的所有数据都组织为文件。所有文件都组织为目录。这些目录组织成一种称为文件系统的树状结构。

您可以使用ls命令列出目录中所有可用的文件或目录。以下是使用带-l选项的ls命令的示例：

```
[amrood]$ ls -l
total 19621
drwxrwxr-x 2 amrood amrood 4096 Dec 25 09:59 uml
-rw-rw-r-- 1 amrood amrood 5341 Dec 25 08:38 uml.jpg
drwxr-xr-x 2 amrood amrood 4096 Feb 15 2006 univ
drwxr-xr-x 2 root root 4096 Dec 9 2007 urlspedia
-rw-r--r-- 1 root root 276480 Dec 9 2007 urlspedia.tar
drwxr-xr-x 8 root root 4096 Nov 25 2007 usr
-rwxr-xr-x 1 root root 3192 Nov 25 2007 webthumb.php
-rw-rw-r-- 1 amrood amrood 20480 Nov 25 2007 webthumb.tar
-rw-rw-r-- 1 amrood amrood 5654 Aug 9 2007 yourfile.mid
-rw-rw-r-- 1 amrood amrood 166255 Aug 9 2007 yourfile.swf
[amrood]$
```

此处以d.....开头的条目表示目录。例如，uml、univ和urlspedia是目录，其余条目是文件。

### 您是谁？

登录系统后，您可能想知道：我是谁？查明“你是谁”的最简单方法是输入whoami命令：

```
[amrood]$ whoami
amrood
[amrood]$
```

在您的系统上试试看。此命令列出与当前登录关联的帐户名。您也可以尝试who am i命令以获取有关您自己的信息。

### 谁已登录？

有时，您可能想知道谁同时登录到了计算机。

有三个命令可用于获取此信息，具体取决于您想了解其他用户的多少信息：users、who和w。

```
[amrood]$ users
amrood bablu qadir

[amrood]$ who
amrood ttyp0 Oct 8 14:10 (limbo)
bablu ttyp2 Oct 4 09:08 (calliope)
qadir ttyp4 Oct 8 12:09 (dent)

[amrood]$
```

在您的系统上尝试w命令以查看输出。这将列出与已登录系统的用户关联的更多信息。

### 退出登录

完成会话后，您需要退出系统，以确保没有其他人冒充您访问您的文件。

