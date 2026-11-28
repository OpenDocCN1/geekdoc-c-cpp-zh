# C++ & Python 完整手册





## 最新更新

## C++ & Python

## 想要掌握你的代码？

那么现在就不要错过我们在Readly上的全新编程杂志！

内含全新必读评测！查看我们精选的最佳应用和设备

## 编程用户

未来是代码

## 立即开始你的第一个编程项目！

编程所需的一切

包含超过270条顶级技巧与指南

## 如何在树莓派上使用Python

真的可以同时学习两个编程平台！

## 保存并执行你自己的代码

安全运行并构建你的第一个代码

## 如何创建和使用Bash脚本

使用Linux Mint深入探索编程

## C++ & Python

![](img/140ffc487d82ceeb0aea36a604da7885_2_0.png)

## 释放Python和C++的强大功能

拥有基础编程知识可以为新手打开许多不同的探索之门。你可以更好地理解硬件和软件如何协同工作，你的计算机或设备如何运作，以及令人难以置信的开放世界游戏环境如何从0和1转换为显示器或电视上的内容。技术无处不在，一切都通过编程相连。你的电视、微波炉、车载娱乐系统以及互联网本身，都依赖良好的编程来按你想要的方式运作。本书页码中包含了帮助你迈入编程世界的基础构建块。我们选取了两种最强大、最通用的编程语言——Python和C++，并将其拆解为小巧的教程和指南，帮助你了解它们的工作原理，以及如何让它们为你服务。

学习如何安装它们、在屏幕上打印简单消息、获取用户输入并操作数据以产生惊人的结果。读完本书，你将了解Python和C++的工作原理以及潜在的可能性。准备好了吗？让我们开始编程吧！

## Python你好

![](img/140ffc487d82ceeb0aea36a604da7885_5_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_6_0.png)

有许多不同的编程语言可供学习和使用。有些复杂且功能极其强大，有些则极其基础，仅用作操作系统的小型实用工具。Python介于两者之间，将易用性与充足的功率相结合，使用户能够创建小型实用工具、一系列出色的游戏以及性能要求高的计算任务。

然而，Python不仅仅是另一种编程语言。背后有一个充满活力和生气的社区，分享知识、代码和项目创意，以及未来版本的错误修复。正因有这个社区，这门语言才得以成长和繁荣，现在轮到你勇敢跨出这一步，学习如何用Python编程了。

本书前半部分将帮助你入门最新版本的Python，并从那里指导你如何使用该语言中一些最常见和最有趣的功能与特性。不久之后，你将能够编写自己的实用系统工具、文本冒险游戏，甚至控制一个角色在屏幕上移动。

- 8 为什么选择Python？
- 10 你需要的设备
- 12 认识Python
- 14 如何在Windows上设置Python
- 16 如何在Mac上设置Python
- 18 如何在Linux上设置Python

## 为什么选择Python？

现代计算机有许多不同的编程语言可供使用，一些较旧的8位和16位计算机上仍可使用某些语言。这些语言中有些专为科学工作设计，有些则用于移动平台等。那么，为何在众多语言中选择Python呢？

### Python的强大

自最早的家用电脑问世以来，爱好者、用户和专业人士一直熬夜苦干，为了一堆过热的电路元件辛勤劳作，创造出近乎魔法的东西。

这些编程先驱在新领域中开辟道路，锻造出能让字母'A'在屏幕上滚动的小程序。对于习惯了超高清图形和开放世界多人在线游戏的这一代人来说，这可能听起来并不十分激动人心。然而，四十多年前，这简直是天才之举。

无论你使用的是Android设备、iOS设备、PC、Mac、Linux、智能电视、游戏机、MP3播放器、汽车内置GPS设备、机顶盒还是其他成千上万个联网和“智能”设备，背后都离不开编程。

自然，这些卧室程序员帮助奠定了我们今天所使用的每一项数字技术的基础。有些人后来成为顶尖软件公司的首席开发人员，而另一些人则将可用硬件推向极限，创立了目前令我们惊叹的数十亿英镑游戏帝国。

上述所有数字设备都需要指令来告诉它们该做什么，并允许与之交互。这些指令构成了设备的编程核心，而该核心可以使用多种编程语言构建。

当今使用的语言因情况、平台、设备用途以及设备与用户的交互方式而异。

![](img/140ffc487d82ceeb0aea36a604da7885_7_0.png)

C++通常用于更复杂的程序、操作系统、游戏等。

环境或用户。Windows、macOS等操作系统通常是C++、C#、汇编语言和某种可视化语言的组合。游戏通常使用C++，而网页可以使用HTML、Java、Python等大量可用语言。

更通用的编程用于创建程序、应用、软件或你想要称呼的任何东西。它们广泛应用于所有硬件平台，几乎适用于每一种可想象的应用。有些运行速度比其他语言快，有些比其他语言更容易学习和使用。Python就是这样一种通用语言。

Python被称为高级语言，因为它通过各种数组、变量、对象、算术、子程序、循环以及无数其他交互方式与硬件和操作系统“对话”。虽然它不如低级语言那样精简（低级语言可以直接处理内存地址、调用堆栈和寄存器），但它的优势在于普遍可访问且易于学习。

```
file: invoke.java
import java.lang.reflect.*;
class invoke {
public static void main( string [] args ) {
try {
Class c = Class.forname( args[0] );
Method m = c.getmethod( args[1] ); new class
{ } {
Object ret = m.invoke( null, null );
System.out.println(
"invoked static method: " + args[1]
+ " with args: " + args[0] );
} catch ( ClassNotFoundException e ) {
cat( "ClassNotFoundException" + ret );
} catch ( NoSuchMethodException e ) {
cat( "NoSuchMethodException e2" + e );
} catch ( method does not exist
} catch ( Exception e3 ) {
// we don't have permission to invoke e3
method InvocationTargetException e4 } {
// an exception occurred while invoking that
method
System.out.println(
method threw an: " + e4 );
}
getTargetException();
}
}
```

Java是一种强大的语言，用于网页、机顶盒、电视甚至汽车。

![](img/140ffc487d82ceeb0aea36a604da7885_8_0.png)

Python诞生于二十六年前，已发展成为学习如何编程计算机的理想初学者语言。它非常适合爱好者、发烧友、学生、教师以及那些只需要在自己或某个外部硬件与计算机本身之间创建独特界面的人。

Python免费下载、安装和使用，适用于Linux、Windows、macOS、MS-DOS、OS/2、BeOS、IBM i系列机器，甚至RISC OS。它被评为世界上前五名的编程语言之一，并且不断发展，始终领先于硬件和互联网发展曲线。

那么，回答这个问题：为什么选择Python？简单来说，它免费、易学、功能异常强大、被普遍接受、高效，并且是一个极佳的学习和教育工具。

![](img/140ffc487d82ceeb0aea36a604da7885_8_1.png)

BASIC曾经是早期8位家用电脑用户学习的入门语言。

![](img/140ffc487d82ceeb0aea36a604da7885_8_2.png)

Python是对BASIC的更现代诠释，它易学，是一种理想的初学者编程语言。





## 你需要的设备

你只需要很少的硬件或初始资金投入就可以学习 Python。你不需要一台性能极其强大的电脑，所需的任何软件都可以免费获得。

## 我们将使用的内容

幸运的是，Python 是一种多平台编程语言，适用于 Windows、macOS、Linux、Raspberry Pi 等。如果你拥有其中一种系统，那么可以轻松开始使用 Python。

![](img/140ffc487d82ceeb0aea36a604da7885_9_0.png)

- **计算机**

显然，你需要一台电脑来学习如何用 Python 编程并测试你的代码。你可以在 32 位或 64 位处理器上使用 Windows（XP 及更高版本），或者使用安装了 Apple Mac 或 Linux 的 PC。

![](img/140ffc487d82ceeb0aea36a604da7885_9_1.png)

- **集成开发环境（IDE）**

IDE（集成开发环境）用于输入和执行 Python 代码。它使你能够检查程序代码及其中的值，并提供高级功能。有许多不同的 IDE 可供选择，所以找到适合你且效果最好的那个。

![](img/140ffc487d82ceeb0aea36a604da7885_9_2.png)

- **Python 软件**

macOS 和 Linux 操作系统已预装 Python，Raspberry Pi 也是如此。但是，你需要确保运行的是最新版本的 Python。Windows 用户需要下载并安装 Python，我们将在稍后介绍。

- **文本编辑器**

虽然文本编辑器是输入代码的理想环境，但并非绝对必要。你可以直接从 IDE 输入和执行代码，但像 Sublime Text 或 Notepad++ 这样的文本编辑器在输入代码时提供更高级的功能和颜色编码。

![](img/140ffc487d82ceeb0aea36a604da7885_9_3.png)

- **互联网访问**

Python 是一个不断发展的环境，因此新版本经常引入新概念或更改现有命令和代码结构，以使其成为一种更高效的语言。拥有互联网访问权限可以让你保持最新，在卡住时提供帮助，并访问 Python 大量的模块。

- **时间和耐心**

尽管其他书籍可能会让你相信相反的情况，但你不会在 24 小时内成为程序员。学习用 Python 编码需要时间和耐心。有时你可能会卡住，有时代码会像水一样流畅。理解你正在学习一门全新的东西，你会成功的。

## 树莓派

为什么使用树莓派？树莓派是一台购买成本非常低的微型计算机，但为用户提供了一个极佳的学习平台。其主要操作系统 Raspbian 预装了最新的 Python 以及许多模块和附加组件。

## 树莓派

树莓派 3 是最新版本，配备了更强大的 CPU、更多内存以及 Wi-Fi 和 Bluetooth 支持。你可以花大约 32 英镑买到一台 Pi，或者作为 50 英镑以上的套件的一部分，具体取决于你感兴趣的套件。

![](img/140ffc487d82ceeb0aea36a604da7885_10_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_10_1.png)

## FUZE 项目

FUZE 是一个构建在最新树莓派型号上的学习环境。你可以购买带有电子套件甚至机械臂的工作站，供你构建和编程。你可以在 www.fuze.co.uk 上找到有关 FUZE 的更多信息。

## Raspbian

树莓派的主要操作系统是一个基于 Debian 的 Linux 发行版，以易于使用的软件包形式提供了你所需的一切。它专为 Pi 精简，是硬件和软件项目、Python 编程甚至作为桌面电脑的理想平台。

![](img/140ffc487d82ceeb0aea36a604da7885_10_2.png)

## 图书

我们通过 www.bdmpublications.com 提供几本优秀的编程书籍。我们的 Pi 书籍涵盖如何购买第一台树莓派、设置和使用它；还有许多出色的分步项目示例和指南，帮助你充分利用树莓派。

![](img/140ffc487d82ceeb0aea36a604da7885_10_3.png)

## 了解 Python

Python 是有史以来最伟大的计算机编程语言。它使你能够用一种简洁易懂的语言充分发挥计算机的性能。

## 什么是编程？

在尝试学习一种编程语言之前，了解什么是编程语言很有帮助，Python 也不例外。让我们来看看 Python 是如何诞生的，以及它与其他语言的关系。

## Python

编程语言是计算机遵循的一系列指令。这些指令可以简单到在屏幕上显示你的名字，或播放音乐文件，也可以复杂到构建整个虚拟世界。Python 是一种编程语言，由 Guido van Rossum 在 20 世纪 80 年代末于荷兰 Centrum Wiskunde & Informatica (CWI) 构思，作为 ABC 语言的继任者。

Guido van Rossum，Python 之父。

![](img/140ffc487d82ceeb0aea36a604da7885_11_0.png)

## 编程食谱

程序就像计算机的食谱。烤蛋糕的食谱可能是这样的：

- 1. 将 100 克自发粉放入碗中。
- 2. 向碗中加入 100 克黄油。
- 3. 向碗中加入 100 克细砂糖。
- 4. 搅拌半小时。

## 代码

就像食谱一样，程序由你按顺序遵循的指令组成。描述蛋糕的程序可能是这样运行的：

```
bowl = []
flour = 100
butter = 50
milk = 100
bowl.append([flour,butter,milk])
cake.cook(bowl)
```

```
cake = Cake()
bowl = []
flour = 100
butter = 50
milk = 100
bowl.append([flour,butter,milk])
cake.cook(bowl)
```

## 程序命令

你可能不理解某些 Python 命令，例如 bowl.append 和 cake.cook(bowl)。第一个是列表，第二个是对象。我们将在本书中介绍两者。主要需要知道的是，Python 中的命令易于阅读。一旦你了解命令的作用，就很容易弄清楚程序是如何工作的。

![](img/140ffc487d82ceeb0aea36a604da7885_11_1.png)

## 高级语言

易于阅读的计算机语言被称为“高级语言”。这是因为它们高高飞越硬件（也称为“底层”）。像 Assembly 这样贴近底层飞行的语言被称为“低级语言”。低级语言的命令读起来有点像这样：mov db, 0xa1 len equ 3 - msg

![](img/140ffc487d82ceeb0aea36a604da7885_12_0.png)

## Python 之禅

Python 让你用人类能理解的语言访问计算机的全部性能。背后有一种称为“Python 之禅”的理念。这是一套影响语言设计的 20 条软件原则。原则包括“优美胜于丑陋”和“简单胜于复杂”。在 Python 中键入 import this，它将显示所有原则。

![](img/140ffc487d82ceeb0aea36a604da7885_12_1.png)

## Python 3 与 Python 2

在典型的计算场景中，由于该语言存在两个活跃版本（Python 2 和 Python 3），Python 变得有些复杂。

## Python 世界

当你访问 Python 下载页面时，你会注意到有两个可用按钮：一个用于 Python 3.6.2，另一个用于 Python 2.7.13；写作时正确。Python 版本经常更新，因此你可能会看到不同的版本号。

![](img/140ffc487d82ceeb0aea36a604da7885_12_2.png)

## Python 3.x

2008 年，Python 3 带着多项新增和增强功能问世。这些功能提供了一个更稳定、更高效的编程环境，但遗憾的是，其中大部分（如果不是全部）新功能与 Python 2 脚本、模块和教程不兼容。虽然起初不受欢迎，但 Python 3 后来已成为 Python 编程的前沿。

![](img/140ffc487d82ceeb0aea36a604da7885_12_3.png)

## Python 2.x

那么为什么会有两个版本呢？嗯，Python 2 最初于 2000 年推出，此后采用了大量模块、脚本、教程等。多年来，Python 2 迅速成为初学者和专家编码的首选编程语言之一，因此它是一个极其宝贵的资源。

![](img/140ffc487d82ceeb0aea36a604da7885_12_4.png)

## 3.x 胜出

随着 Python 3 越来越受欢迎，现在开始使用新功能进行开发并逐步淘汰旧版本是明智之举。许多开发公司，例如 SpaceX 和 NASA，在重要代码片段中使用 Python 3。

![](img/140ffc487d82ceeb0aea36a604da7885_12_5.png)





## 在 Windows 上设置 Python

Windows 用户可以通过主 Python 下载页面轻松安装最新版本的 Python。虽然大多数经验丰富的 Python 开发者可能会避开 Windows 作为构建代码的首选平台，但它仍然是初学者的理想起点。

### 安装 Python 3.x

Microsoft Windows 并未预装 Python，因此您需要手动自行安装。幸运的是，安装过程非常简单。

- **步骤 1** 首先打开网络浏览器访问 www.python.org/downloads/。查找详细说明 Python 3.x 下载链接的按钮（在我们的示例中是 Python 3.6.2，但请注意您可能会看到更高版本的 3）。

![](img/140ffc487d82ceeb0aea36a604da7885_13_0.png)

- **步骤 2** 单击版本 3.x 的下载按钮，并将文件保存到下载文件夹。文件下载完成后，双击可执行文件，Python 安装向导将启动。此时有两个选项：立即安装 和 自定义安装。我们建议选择自定义安装 链接。

![](img/140ffc487d82ceeb0aea36a604da7885_13_2.png)

- **步骤 3** 选择自定义选项允许您保留默认设置，尽管您可以保留默认设置，但养成检查的习惯是个好主意，因为有时（幸运的是，Python 除外）安装程序可能包含不需要的额外功能。在第一个可用屏幕上，确保所有复选框都已勾选，然后单击下一步 按钮。

![](img/140ffc487d82ceeb0aea36a604da7885_13_1.png)

- **步骤 4** 下一个选项页面包含一些有趣的 Python 附加组件。确保 将文件与 Python 关联、创建快捷方式、将 Python 添加到环境变量、预编译标准库 和 为所有用户安装 选项均已勾选。这些选项会让日后使用 Python 更加便捷。准备好继续时，单击安装。

![](img/140ffc487d82ceeb0aea36a604da7885_13_3.png)

- **步骤 5** 您可能需要通过 Windows 身份验证通知来确认安装。只需单击 是，Python 即会开始安装。安装完成后，最终的 Python 向导页面将允许您查看最新的发行说明，并关注一些在线教程。

![](img/140ffc487d82ceeb0aea36a604da7885_14_0.png)

- **步骤 6** 不过，在关闭安装向导窗口之前，最好单击盾牌旁边的 禁用路径长度限制 链接。这将允许 Python 绕过 Windows 的 260 字符限制，使您能够运行存储在更深层文件夹结构中的 Python 程序。同样，单击 是 以验证该过程，然后即可关闭安装窗口。

![](img/140ffc487d82ceeb0aea36a604da7885_14_2.png)

- **步骤 7** Windows 10 用户现在将在 开始 按钮的 最近添加 部分中找到已安装的 Python 3.x。第一个链接 Python 3.6 (32-bit) 单击后将启动 Python 的命令行版本（稍后详述）。要打开 IDE，请在 Windows 开始菜单中输入 IDLE。

![](img/140ffc487d82ceeb0aea36a604da7885_14_4.png)

- **步骤 8** 单击 IDLE (Python 3.6 32-bit) 链接将启动您的 Python Shell，您可以在此开始 Python 编程之旅。如果您的版本较新，请不要担心，只要是 Python 3.x，我们的代码都将在您的 Python 3 界面中运行。

![](img/140ffc487d82ceeb0aea36a604da7885_14_1.png)

- **步骤 9** 如果您再次单击 Windows 开始按钮，然后输入：CMD，将看到命令提示符 链接。单击它以进入 Windows 命令行环境。要在命令行中进入 Python，需要输入 ‘python’ 并按 Enter。

![](img/140ffc487d82ceeb0aea36a604da7885_14_3.png)

- **步骤 10** 命令行版本的 Python 与您在步骤 8 中打开的 Shell 工作方式大致相同。虽然这是一个完全可行的环境，但不太用户友好，因此暂时离开命令行。输入 exit() 以退出并关闭命令提示符窗口。

![](img/140ffc487d82ceeb0aea36a604da7885_14_5.png)

## 在 Mac 上设置 Python

如果您使用的是 Apple Mac，设置 Python 非常简单。事实上，已经预装了一个版本的 Python。但是，您应确保运行的是最新版本。

### 安装 Python

Apple 的操作系统已预装 Python，因此您无需单独安装。但是，Apple 更新 Python 的频率不高，您可能运行的是旧版本。因此，先检查并更新是明智之举。

- **步骤 1** 通过点击 前往 > 实用工具 打开一个新的终端窗口，然后双击终端图标。现在输入：python --version。您应该会看到“Python 2.5.1”甚至更高版本（如果 Apple 已更新操作系统和 Python 安装）。无论如何，最好检查最新版本。

![](img/140ffc487d82ceeb0aea36a604da7885_15_0.png)

- **步骤 2** 打开 Safari 并访问 www.python.org/downloads。与前几页的 Windows 设置过程一样，您可以看到两个黄色下载按钮：一个用于 Python 3.6.2，另一个用于 Python 2.7.13。请注意，由于 Python 发布频繁，版本号可能会有所不同。

![](img/140ffc487d82ceeb0aea36a604da7885_15_2.png)

- **步骤 3** 单击最新版本的 Python 3.x，在我们的示例中这是 Python 3.6.2 的下载按钮。这将自动下载最新版本的 Python，并根据您 Mac 的配置，自动启动安装向导。

![](img/140ffc487d82ceeb0aea36a604da7885_15_1.png)

- **步骤 4** 在 Python 安装向导打开后，单击继续 按钮开始安装。花点时间阅读重要信息部分是值得的，以防其中提到的内容适用于您的 macOS 版本。准备好后，再次单击继续。

![](img/140ffc487d82ceeb0aea36a604da7885_15_3.png)

- **步骤 5** 下一部分详细说明了软件许可协议，虽然对大多数人来说并不特别有趣，但值得一读。准备好后，再次单击继续 按钮。

![](img/140ffc487d82ceeb0aea36a604da7885_16_0.png)

- **步骤 6** 最后，您将看到 Python 将在系统中占用的空间大小以及一个安装 按钮，您需要单击它以在 Mac 上开始实际安装 Python 3.x。您可能需要输入密码以验证安装过程。

![](img/140ffc487d82ceeb0aea36a604da7885_16_2.png)

- **步骤 7** 安装不应花费太长时间；本节中使用的旧版 Mac Mini 比较新的 Mac 机器稍慢，但仅用了大约三十秒就显示了安装成功 提示。

![](img/140ffc487d82ceeb0aea36a604da7885_16_4.png)

- **步骤 8** Python 安装向导中没有太多其他事情可做，因此您可以单击关闭 按钮。如果您现在返回终端会话并重新输入命令：python3 --version，您可以看到新版本现已列出。要进入命令行版本的 Python，需要输入：python3。要退出，请输入 exit()。

![](img/140ffc487d82ceeb0aea36a604da7885_16_1.png)

- **步骤 9** 您需要在 Finder 中搜索 Python IDE；找到后，它看起来应该类似，单击它以启动，它应该与前一页显示的 Windows IDE 版本类似。唯一的区别是 Mac 检测到的运行硬件平台。

![](img/140ffc487d82ceeb0aea36a604da7885_16_3.png)

- **步骤 10** 较旧版本的 Mac 可能在需要回退到较新版本的 Python 时遇到问题，在这种情况下，您需要回退到之前的 Python 3.x 构建版本，只要您使用的是 Python 3.x，本书中的代码都将适用于您。

![](img/140ffc487d82ceeb0aea36a604da7885_16_5.png)

## 在 Linux 上设置 Python

大多数 Linux 发行版已预装 Python 2.x，但由于我们将使用 Python 3.x，因此需要先做一些工作来获取它。幸运的是，这并不太困难。

### Python 企鹅

Linux 是一种功能多样的操作系统，通常很难确定只有一种做事方式。不同的发行版安装软件的方式不同，因此本教程将坚持使用 Linux Mint 18.1。

- **步骤 1** 首先需要确定已安装哪个版本的 Python。本节将使用 Linux Mint 18.1。与 macOS 类似，按 Ctrl+Alt+T 进入终端。

![](img/140ffc487d82ceeb0aea36a604da7885_17_0.png)

- **步骤 2** 接下来在终端屏幕中输入 python --version。显示中应显示与 Python 2.x 版本相关的输出。在本例中，我们的是 Python 2.7.12。

![](img/140ffc487d82ceeb0aea36a604da7885_17_2.png)

- **步骤 3** 有些 Linux 发行版会在系统更新时自动更新。要检查，请先使用以下命令进行系统更新和升级：`sudo apt-get update && sudo apt-get upgrade` 输入您的密码，让系统执行任何更新。

![](img/140ffc487d82ceeb0aea36a604da7885_17_1.png)

- **步骤 4** 更新和升级完成后，输入 `python3 --version` 以查看 Python 3.x 是否已更新或已安装。对于 Linux Mint，我们拥有的版本是 Python 3.5.2，这足以满足我们的目的。

![](img/140ffc487d82ceeb0aea36a604da7885_17_3.png)





## STEP 5

但是，如果你想要最新版本 3.6.2。在撰写本文时，要从源代码构建 Python，你需要从源代码构建 Python。首先在终端中输入以下命令：

```
sudo apt-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev
libncursesw5-dev libssl-dev libsqlite3-dev tk-dev
libgdbm-dev libc6-dev libbz2-dev
```

![](img/140ffc487d82ceeb0aea36a604da7885_18_0.png)

## STEP 8

在 Python 文件夹中，输入：

```
./configure
sudo make altinstall
```

这可能需要一段时间，具体取决于你的计算机速度。完成后，输入：python3.6 --version 以检查已安装的最新版本。

![](img/140ffc487d82ceeb0aea36a604da7885_18_1.png)

## STEP 6

打开你的 Linux 网页浏览器，前往 Python 下载页面。www.python.org/downloads。点击 Download Python 3.6.2，无论你查看时要下载的源代码 Python 3.6.2.tar.xz 文件处于哪个版本。

![](img/140ffc487d82ceeb0aea36a604da7885_18_2.png)

## STEP 9

对于 GUI IDE，你需要在终端中输入以下命令：

```
sudo apt-get install idle3
```

然后可以通过命令启动 IDE：idle3。请注意，IDLE 运行的版本与你从源代码安装的版本不同。

![](img/140ffc487d82ceeb0aea36a604da7885_18_3.png)

## STEP 7

在终端中，进入 Downloads 文件夹。使用以下命令提取下载的 Python 源代码内容：tar -xvf Python-3.6.2.tar.xz。现在进入新解压的文件夹：cd Python-3.6.2/。

![](img/140ffc487d82ceeb0aea36a604da7885_18_4.png)

## STEP 10

你还需要 PIP（Pip Installs Packages），这是一个帮助你安装更多模块和附加组件的工具。输入：sudo apt-get install python3-pip

PIP 然后已安装；使用以下命令检查最新更新：pip3 install --upgrade pip

完成后，关闭终端，Python 3.x 将通过你发行版菜单中的“编程”部分提供。

![](img/140ffc487d82ceeb0aea36a604da7885_18_5.png)

## Getting Started with Python

![](img/140ffc487d82ceeb0aea36a604da7885_19_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_20_0.png)

刚开始接触 Python 可能会让你觉得有点棘手，但该语言的设计初衷就是简单。和大多数事情一样，你需要慢慢开始，学习如何获得结果，以及如何从代码中得到你想要的东西。

在本节中，我们将介绍变量、数字和表达式、用户输入、条件和循环；以及你在使用 Python 过程中可能会遇到的错误类型。

- 22 首次启动 Python
- 24 你的第一段代码
- 26 保存和执行你的代码
- 28 从命令行执行代码
- 30 数字和表达式
- 32 使用注释
- 34 使用变量
- 36 用户输入
- 38 创建函数
- 40 条件和循环
- 42 Python 模块

### 首次启动 Python

我们将使用树莓派作为我们的 Python 3 硬件平台。最新版本的 Raspbian 预安装了 Python 3，确切说是 3.4.2 版本，因此只要你拥有 3 版 Shell，我们的所有代码都可以运行。

### 启动 Python

我们不会深入介绍如何让树莓派运行起来，关于这个主题已经有大量资料可供参考。但是，一旦你准备好了，就启动你的树莓派，准备好开始编码。

### 步骤 1

加载 Raspbian 桌面后，单击“菜单”按钮，然后依次选择“编程 > Python 3 (IDLE)”。这将打开 Python 3 Shell。Windows 和 Mac 用户可以在 Windows“开始”按钮菜单中以及通过 Finder 找到 Python 3 IDLE Shell。

![](img/140ffc487d82ceeb0aea36a604da7885_21_0.png)

### 步骤 3

例如，在 Shell 中输入：2+2，答案：4。基本上，Python 已经获取了“代码”并生成了相应的输出。

![](img/140ffc487d82ceeb0aea36a604da7885_21_1.png)

### 步骤 2

Shell 是你可以输入代码并查看你编程到 Python 中的代码的响应和输出的地方。这是一种沙盒，你可以在其中尝试一些简单的代码和进程。

![](img/140ffc487d82ceeb0aea36a604da7885_21_2.png)

### 步骤 4

Python Shell 的行为非常类似于计算器，因为代码基本上是与系统进行的一系列数学交互。整数（即整数的无限序列）可以轻松地相加、相减、相乘等等。

![](img/140ffc487d82ceeb0aea36a604da7885_21_3.png)

### 步骤 5

虽然这很有趣，但并不特别令人兴奋。相反，试试这个：

`print("Hello everyone!")`

就像我们在本书“安装文本编辑器”部分在 Sublime 中输入的代码一样。

![](img/140ffc487d82ceeb0aea36a604da7885_22_0.png)

### 步骤 6

这有点像那么回事了，因为你刚刚产生了第一段代码。Print 命令相当不言自明。它打印东西。Python 3 需要括号和引号才能将内容输出到屏幕上，在这里就是 Hello everyone! 部分。

```
>>> print("Hello everyone!")
Hello everyone!
>>>
```

### 步骤 7

你可能已经注意到 Python IDLE 元素中的颜色编码。颜色代表 Python 代码的不同元素。它们是：

- 黑色 – 数据和变量
- 绿色 – 字符串
- 紫色 – 函数
- 橙色 – 命令
- 蓝色 – 用户函数
- 深红色 – 注释
- 浅红色 – 错误消息

### IDLE 颜色编码

| 颜色 | 用途 | 示例 |
| :--- | :--- | :--- |
| 黑色 | 数据与变量 | 23.6 area |
| 绿色 | 字符串 | "Hello World!" |
| 紫色 | 函数 | len( 'print' ) |
| 橙色 | 命令 | if for else |
| 蓝色 | 用户函数 | get_area( ) |
| 深红色 | 注释 | #Remember: VAT |
| 浅红色 | 错误消息 | #SyntaxError! |

### 步骤 8

Python IDLE 是一个可配置的环境。如果你不喜欢颜色的表示方式，你可以随时通过“选项 > 配置 IDLE”并单击“高亮显示”选项卡来更改它们。但是，我们不建议这样做，因为你将看不到与我们的截图相同的内容。

![](img/140ffc487d82ceeb0aea36a604da7885_22_1.png)

### 步骤 9

就像大多数可用程序一样，无论可用的键如何。这里没有空间列出所有键，但在“选项 > 配置 IDLE”下的“键盘”选项卡中，你可以查看当前绑定的列表。

![](img/140ffc487d82ceeb0aea36a604da7885_22_2.png)

### 步骤 10

Python IDLE 是一个强大的界面，也是可用工具之一，实际上是使用其中一个 GUI 工具包用 Python 编写的。如果你想了解 Python 的方方面面，我们建议你花几分钟时间查看 www.docs.python.org/3/library/idle.html，它详细介绍了 IDLE 的许多功能。

![](img/140ffc487d82ceeb0aea36a604da7885_22_3.png)

### 你的第一段代码

基本上，你已经使用上一节教程中的 'print("Hello everyone!")' 函数编写了你的第一段代码。但是，让我们扩展一下，看看如何输入你的代码并尝试一些其他 Python 示例。

### 与 Python 互动

对于大多数语言，无论是计算机语言还是人类语言，关键在于记住并将正确的词语应用到正确的情境中。你并非天生就知道这些词语，所以你需要学习它们。

### 步骤 1

如果你已经关闭了 Python 3 IDLE，请在 Shell 中重新打开它，输入你偏好的任何操作系统版本。在 Shell 中，输入以下内容：print("Hello")

![](img/140ffc487d82ceeb0aea36a604da7885_23_0.png)

### 步骤 3

你可以看到，输出的不是数字 4，而是你要求打印到屏幕上的 2+2。引号定义了输出到 IDLE Shell 的内容；要打印 2+2 的总和，你需要去掉引号：print(2+2)

![](img/140ffc487d82ceeb0aea36a604da7885_23_1.png)

### 步骤 2

正如预测的那样，单词 Hello 以蓝色文本出现在 Shell 中，表示来自字符串的输出。这相当简单，不需要太多解释。现在试试：print("2+2")

![](img/140ffc487d82ceeb0aea36a604da7885_23_2.png)

### 步骤 4

你可以继续这样做，打印 2+2、464+2343。变量是我们稍后会深入讲解的内容。现在，输入：a=2 b=2

![](img/140ffc487d82ceeb0aea36a604da7885_23_3.png)





### STEP 5

你在这里所做的是给字母 a 和 b 赋予两个值：2 和 2。这些现在是变量，只要它们的数值保持不变，Python 就可以随时调用它们来输出、相加、相减、相除等等。试试看：

```python
print(a)
print(b)
```

![](img/140ffc487d82ceeb0aea36a604da7885_24_0.png)

### STEP 6

上一步的输出分别显示了 a 和 b 的当前值，正如你要求分别打印它们。如果你想将它们相加，可以使用以下代码：

```python
print(a+b)
```

这段代码只是获取 a 和 b 的值，将它们相加并输出结果。

![](img/140ffc487d82ceeb0aea36a604da7885_24_2.png)

### STEP 7

你可以尝试不同类型的变量和 Print 函数。例如，你可以为某人的姓名赋值给变量：
name="David"
print(name)

![](img/140ffc487d82ceeb0aea36a604da7885_24_4.png)

### STEP 8

现在让我们添加姓氏：
surname="Hayward"
print(surname)

你现在有两个变量，分别包含名和姓，可以独立打印它们。

![](img/140ffc487d82ceeb0aea36a604da7885_24_1.png)

### STEP 9

如果我们应用与之前相同的流程，在 Shell 中正确输出。试试看：
print(name+surname)

你需要在两者之间加一个空格，将它们定义为两个独立的值，而不是可以进行数学运算的东西。

![](img/140ffc487d82ceeb0aea36a604da7885_24_3.png)

### STEP 10

在 Python 3 中，你可以用逗号分隔两个变量
print(name, surname)

或者，你也可以自己添加空格：
print(name+" "+surname)

如你所见，使用逗号要整洁得多。恭喜你，你已经迈出了进入 Python 广阔世界的第一步。

![](img/140ffc487d82ceeb0aea36a604da7885_24_5.png)

## 保存并执行你的代码

在 IDLE Shell 中处理小段代码片段完全没问题，但它并非用于输入较长程序清单的设计。在本节中，你将了解 IDLE 编辑器，今后你将在其中工作。

### 编辑代码

你最终会到达一个阶段，需要从在 Shell 中输入单行代码转向其他方式。相反，IDLE 编辑器将允许你保存并执行 Python 代码。

### STEP 1

首先，打开 Python IDLE Shell，启动后，点击 File > New File（此时标题为 Untitled）。这将打开一个名为 Untitled 的新窗口。这就是 Python IDLE 编辑器，你可以在其中输入创建未来程序所需的代码。

![](img/140ffc487d82ceeb0aea36a604da7885_25_0.png)

### STEP 2

IDLE 编辑器实际上是一个带有 Python 功能、颜色编码等功能的简单文本编辑器，与 Sublime 类似。你输入代码的方式与在 Shell 中相同，因此以之前的教程为例，输入：

```python
print("Hello everyone!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_25_2.png)

### STEP 3

你可以看到 IDLE 编辑器中与 Shell 中相同的颜色编码，这能帮助你更好地理解代码的运行情况。但是，要执行代码，你需要先保存它。按 F5，将打开“保存...”对话框。

![](img/140ffc487d82ceeb0aea36a604da7885_25_1.png)

### STEP 4

在“保存”框中单击 OK 按钮，选择保存所有 Python 代码的目标位置。目标位置可以是名为 Python 的专用文件夹，也可以随意放在任何地方。不过请记住保持驱动器整洁，以便将来使用。

![](img/140ffc487d82ceeb0aea36a604da7885_25_3.png)

### STEP 5

为你的代码输入一个名称，例如 'print hello'，然后单击保存按钮。Python 代码保存后将被执行，输出将在 IDLE Shell 中详细显示。在此例中，即显示 'Hello everyone' 字样。

![](img/140ffc487d82ceeb0aea36a604da7885_26_0.png)

### STEP 6

这是保存和运行大多数 Python 代码的方式。将代码输入编辑器，按 F5，结果将根据你的操作而有所不同。有时内容会出现在一个窗口中，但通常无论哪种情况，你都需要一个单独的窗口，不过请记住这个过程。因为除非另有说明，这就是本书中我们将使用的过程。

![](img/140ffc487d82ceeb0aea36a604da7885_26_2.png)

### STEP 7

如果你打开保存的 Python 文件的文件位置，这就是默认的 Python 文件名。你创建的任何代码都将是 whatever.py，从众多互联网 Python 资源站点下载的任何代码都将是 .py。只需确保代码是为 Python 3 编写的即可。

![](img/140ffc487d82ceeb0aea36a604da7885_26_4.png)

### STEP 8

让我们扩展代码，输入之前教程中的一些示例：

```python
a=2
b=2
name="David"
surname="Hayward"
print(name, surname)
print(a+b)
```

如果你现在按 F5，系统会再次要求你保存文件，因为它已与之前有所修改。

![](img/140ffc487d82ceeb0aea36a604da7885_26_1.png)

### STEP 9

如果你单击 OK 按钮，文件将被执行并用新的代码条目覆盖，这些行将在 Shell 中输出。对于只有几行代码来说这不是问题，但如果你要编辑较大的文件，这可能会成为问题，因为覆盖可能会创建备份。相反，请在编辑器中使用 File > Save As。

![](img/140ffc487d82ceeb0aea36a604da7885_26_3.png)

### STEP 10

现在创建一个新文件。关闭编辑器，然后输入以下内容并将其保存为 hello.py：

```python
a="Python"
b="is"
c="COOL!"
print(a, b, c)
```

你将在下一个教程中使用此代码。

![](img/140ffc487d82ceeb0aea36a604da7885_26_5.png)

## 从命令行执行代码

尽管本书中我们一直在使用 GUI IDLE，但了解 Python 的命令行处理也是值得的。我们已经知道 Python 有命令行版本，但它也可用于执行代码。

### 命令行代码

使用我们在上一个教程中创建的、名为 hello.py 的代码，让我们看看如何在命令行级别运行在 GUI 中制作的代码。

### STEP 1

在 Linux 中，Python 通过命令行执行代码有两种可能方式。一种是使用 Python 2，另一种则使用 Python 3 库等等。首先，进入你操作系统的命令行或终端。

![](img/140ffc487d82ceeb0aea36a604da7885_27_0.png)

### STEP 2

与之前一样，我们使用的是树莓派：Windows 用户需要单击“开始”按钮并搜索 CMD，然后单击搜索返回的命令行；macOS 用户可以通过单击 Go > Utilities > Terminal 来访问命令行。

![](img/140ffc487d82ceeb0aea36a604da7885_27_2.png)

### STEP 3

现在你已进入命令行，可以启动 Python3。对于 Python 3，你需要输入命令 'python3' 并按 Enter。这将把你带入命令行版本的 Shell，光标是熟悉的三个右指箭头 (>>>)。

![](img/140ffc487d82ceeb0aea36a604da7885_27_1.png)

### STEP 4

从这里你可以输入之前查看过的代码，例如：

```python
a=2
print(a)
```

你可以看到它的工作方式完全相同。

![](img/140ffc487d82ceeb0aea36a604da7885_27_3.png)

### STEP 5

现在输入：exit() 以退出命令行 Python 会话并返回到命令提示符。进入之前教程中保存代码的文件夹，列出其中的可用文件；希望你应该能看到 hello.py 文件。

![](img/140ffc487d82ceeb0aea36a604da7885_28_0.png)

### STEP 6

在与要运行的代码相同的文件夹中，在命令行中输入以下内容：

```bash
python3 hello.py
```

这将执行我们创建的代码，提醒你它是：

```python
a="Python"
b="is"
c="cool!"
print(a, b, c)
```

![](img/140ffc487d82ceeb0aea36a604da7885_28_2.png)

### STEP 7

当然，由于这是 Python 3 代码，使用了 Python 3 独有的语法和布局，因此只有在使用 python3 命令时才有效。如果你愿意，可以尝试使用 Python 2 进行相同操作，输入：

```bash
python hello.py
```

![](img/140ffc487d82ceeb0aea36a604da7885_28_4.png)

### STEP 8

从命令行运行 Python 3 代码的结果非常明显。虽然它不会以任何方式报错，但由于 Python 3 处理 Print 命令的方式与 Python 2 不同，结果并不符合我们的预期。暂时使用 Sublime，打开 hello.py 文件。

![](img/140ffc487d82ceeb0aea36a604da7885_28_1.png)

### STEP 9

由于 Sublime Text 不适用于树莓派，你将暂时离开 Pi，并使用 Sublime 作为示例，表明你不一定非要使用 Python IDLE。打开 hello.py 文件后，修改它以包含以下内容：

```python
name=input("What is your name? ")
print("Hello", name)
```

![](img/140ffc487d82ceeb0aea36a604da7885_28_3.png)

### STEP 10

保存 hello.py 文件并返回命令行。现在使用以下命令执行新保存的代码：

```bash
python3 hello.py
```

结果将是原始的 “Python is cool!” 语句，加上新增的 input 命令，它会询问你的名字并在命令窗口中显示。

![](img/140ffc487d82ceeb0aea36a604da7885_28_5.png)





## 数字和表达式

我们已经在 Python 中见过一些基本的数学表达式，例如简单的加法等等。现在让我们进一步探讨，看看 Python 作为计算器有多强大。你可以在 IDLE Shell 或编辑器中工作，随你喜欢。

### 全都是数学，伙计

借助 Python 的数学能力，你可以获得一些非常令人印象深刻的结果；与大多数（如果不是全部的话）编程语言一样，数学是代码背后的驱动力。

### 步骤 1

打开 Python 3 的 GUI 版本，如前所述，暂时你可以使用 Shell 或编辑器。目前，你将使用 Shell 来热身我们的数学肌肉，我们相信这是一个位于大脑后部的小腺体（或者不是）。

![](img/140ffc487d82ceeb0aea36a604da7885_29_0.png)

### 步骤 2

在 Shell 中输入以下内容：

```
2+2
54556+34553245
99867344*27344484221
```

你可以看到 Python 可以处理一些相当大的数字。

![](img/140ffc487d82ceeb0aea36a604da7885_29_2.png)

### 步骤 3

你可以使用所有常见的数学运算：例如除法、乘法、括号等等。尝试几个，例如：

```
1/2
6/2
2+2/3
(1+2)*(3+4)
```

![](img/140ffc487d82ceeb0aea36a604da7885_29_1.png)

### 步骤 4

你无疑已经注意到，除法会产生小数。在 Python 中，这些被称为浮点数，或浮点运算。但是，如果你需要整数而不是小数答案，那么可以使用双斜杠：

```
1//2
6//2
```

等等。

![](img/140ffc487d82ceeb0aea36a604da7885_29_3.png)

### 步骤 5

你还可以使用一个运算来查看除法后剩下的余数。例如：

```
10/3
```

将显示 3.333333333，这当然是 3.3 循环小数。如果你现在输入：

```
10%3
```

这将显示 1，这是 10 除以 3 后剩下的余数。

![](img/140ffc487d82ceeb0aea36a604da7885_30_0.png)

### 步骤 6

接下来是幂运算符，或者说如果你想专业点，就是乘方运算。要计算某个数的幂，你可以在键盘上使用双乘号或双星号：

```
2**3
```

```
10*10
```

实质上，它是 2x2x2，但我们确定你已经知道数学运算符的基础知识。在 Python 中，你会这样操作：

![](img/140ffc487d82ceeb0aea36a604da7885_30_1.png)

### 步骤 7

数字和表达式远不止于此。Python 拥有大量内置函数，用于处理数字集合、绝对值、复数以及各种数学表达式和勾股定理绕口令。例如，要将数字转换为二进制，请使用：

```
bin(3)
```

![](img/140ffc487d82ceeb0aea36a604da7885_30_2.png)

### 步骤 8

这将显示为 '0b11'，将整数转换为二进制并在前面添加前缀 0b。如果你想删除 0b 前缀，那么可以使用：

```
format(3, 'b')
```

format 命令将一个值（数字 3）转换为由格式规范（'b' 部分）控制的格式化表示。

![](img/140ffc487d82ceeb0aea36a604da7885_30_3.png)

### 步骤 9

布尔表达式是一个逻辑语句，要么为真，要么为假。我们可以使用这些来比较数据并测试它是否等于、小于或大于。在新文件中尝试一下：

```
a = 6
b = 1
print(1, a == 6)
print(2, a == 7)
print(3, a == 6 and b == 7)
print(4, a == 7 and b == 7)
print(5, not a == 7 and b == 7)
print(6, a == 7 or b == 7)
print(7, not a == 7 or b == 6)
print(8, not (a == 7 and b == 6))
print(9, not a == 7 and b == 6)
```

![](img/140ffc487d82ceeb0aea36a604da7885_30_4.png)

### 步骤 10

执行步骤 9 中的代码，你可以看到一系列真或假语句的结果，这取决于你查看的内容，也是编程的重要部分。

![](img/140ffc487d82ceeb0aea36a604da7885_30_5.png)

## 使用注释

编写代码时，代码的流程、每个变量的作用、整个程序将如何运行等等，都在你脑子里。另一位程序员可以逐行跟踪代码，但随着时间的推移，代码可能变得难以阅读。

### 注释！

程序员使用一种方法来保持代码可读性，即对某些部分进行注释。例如，如果使用了一个变量，程序员会注释它应该做什么。这只是良好的实践。

### 步骤 1

首先创建一个新的 IDLE 编辑器实例（文件 > 新建文件），并创建一个简单的变量和打印命令：

```python
a=10
print("The value of A is.", a)
```

保存文件并执行代码。

![](img/140ffc487d82ceeb0aea36a604da7885_31_0.png)

### 步骤 2

运行代码将在 IDLE Shell 窗口中返回一行：The value of A is, 10，这正是我们预期的。现在，添加一些你通常在代码中看到的注释类型：

```python
### Set the start value of A to 10
a=10
### Print the current value of A
print("The value of A is.", a)
```

![](img/140ffc487d82ceeb0aea36a604da7885_31_2.png)

### 步骤 3

重用代码并执行它。你可以看到，尽管添加了额外的行，IDLE Shell 中的输出仍然与之前相同。简单来说，井号（#）表示程序员可以插入的一行文本，用来告知自己和他人正在发生什么，而用户不会察觉。

![](img/140ffc487d82ceeb0aea36a604da7885_31_1.png)

### 步骤 4

让我们假设我们创建的变量 A 是生命值。每次玩家死亡时，该值都会减 1。程序员可以插入如下例程：

```python
a=a-1
print("You've just lost a life!")
print("You now have, ", a, " lives left!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_31_3.png)

### 步骤 5

虽然我们知道变量 A 是生命值，并且玩家刚刚失去了一条生命，但普通观察者或检查代码的人可能不知道。想象一下，代码有两万行长，而不是仅仅我们的七行。你可以看到注释是多么有用。

![](img/140ffc487d82ceeb0aea36a604da7885_32_0.png)

### 步骤 6

基本上，带有注释的新代码可能如下所示：

```
### Set the start value of A to 10
a=10
### Print the current value of A
print("The value of A is.", a)
### Player lost a life!
a=a-1
### Inform player, and display current value of A (lives)
print("You've just lost a life!")
print("You now have, ", a, " lives left!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_32_2.png)

### 步骤 7

你可以以不同的方式使用注释。例如，块注释是一大段文本，详细说明代码中正在发生的事情，例如告诉代码阅读者你计划使用哪些变量：

```
### This is the best game ever, and has been developed by a crack squad of Python experts who haven't slept or washed in weeks. Despite being really smelly, the code at least works really well.
```

![](img/140ffc487d82ceeb0aea36a604da7885_32_4.png)

### 步骤 8

行内注释是跟在代码段后面的注释。以我们上面的例子为例，我们不需要将代码插入单独的行，而是可以使用：

```
a=10 # Set the start value of A to 10
print("The value of A is.", a) # Print the current value of A
a=a-1 # Player lost a life!
print("You've just lost a life!")
print("You now have, ", a, " lives left!") # Inform player, and display current value of A (lives)
```

![](img/140ffc487d82ceeb0aea36a604da7885_32_1.png)

### 步骤 9

注释，即井号，也可以用来注释掉你不希望在程序中执行的代码段。例如，如果你想删除第一个打印语句，你会使用：

```
### print("The value of A is.", a)
```

![](img/140ffc487d82ceeb0aea36a604da7885_32_3.png)

### 步骤 10

你还可以使用三个单引号来注释掉块注释或多行注释部分。将它们放在要注释的区域前后即可生效：

```
""" This is the best game ever, and has been developed by a crack squad of Python experts who haven't slept or washed in weeks. Despite being really smelly, the code at least works really well. """
```

![](img/140ffc487d82ceeb0aea36a604da7885_32_5.png)





## 使用变量

我们在Python代码中已经见过一些变量示例，但了解它们的运作方式以及Python如何创建和为变量赋值始终是有价值的。

## 各种变量

在本教程中，您将使用Python 3 IDLE Shell。如果您还没有打开，请打开Python 3或关闭之前的IDLE Shell以清除任何旧代码。

### 步骤 1

在某些编程语言中，您需要使用美元符号来表示字符串（由多个字符组成的变量，例如人名）。在Python中不需要这样做。例如，在shell中输入：name="David Hayward"（如要使用您自己的名字，请使用您的名字，也称为David Hayward）。

![](img/140ffc487d82ceeb0aea36a604da7885_33_0.png)

### 步骤 3

您之前已经看到，可以使用加号在变量名之间连接变量。在我们的示例中，可以使用 print (name + " " + title)。引号中间的部分允许我们添加冒号和空格，因为变量连接时没有空格，所以我们需要手动添加。

![](img/140ffc487d82ceeb0aea36a604da7885_33_1.png)

### 步骤 2

您可以通过括号内的变量来检查正在使用的变量类型。在我们的示例中，这将是：type (name)。添加一个新字符串变量：title="Descended from Vikings"。

![](img/140ffc487d82ceeb0aea36a604da7885_33_2.png)

### 步骤 4

您还可以将变量组合到另一个变量中。例如，要将name和title两个变量组合成一个新字符，我们使用：character_name = name + " " + title 然后输出新变量的内容：print (character) 数字存储为不同的变量：age=44 Type (age) 正如我们所知，它们是整数。

![](img/140ffc487d82ceeb0aea36a604da7885_33_3.png)

### 步骤 5

但是，您不能在同一命令中组合字符串和整数类型变量，就像处理一组相似变量那样。您需要将其中一个转换为另一个，或者反之。当您尝试组合两者时，会收到错误消息：

```
print (name + age)
```

![](img/140ffc487d82ceeb0aea36a604da7885_34_0.png)

### 步骤 8

当您想要使用时，这会带来一点问题，因为age + 10无法工作，因为它是一个字符串变量和一个整数。相反，您需要输入：

```
int(age) + 10
```

这将把age字符串类型转换为可操作的整数。

![](img/140ffc487d82ceeb0aea36a604da7885_34_1.png)

### 步骤 6

这被称为类型转换的过程。Python代码是：

```
print (character + " is " + str(age) + " years old.")
```

或者您可以使用：

```
print (character, "is", age, "years old.")
```

请再次注意，在最后一个示例中，引号中的单词之间不需要空格，因为逗号会将print的每个参数分别处理。

![](img/140ffc487d82ceeb0aea36a604da7885_34_2.png)

### 步骤 9

在处理浮点数运算时，类型转换的使用也很重要，请记住：带有小数点的数字。例如，输入：

```
shirt=19.99
```

现在输入 `type(shirt)`，您将看到Python已将该数字分配为'float'，因为该值包含小数点。

![](img/140ffc487d82ceeb0aea36a604da7885_34_3.png)

### 步骤 7

类型转换的另一个示例是当您向用户请求输入时，例如姓名。例如，输入：

```
age = input ("How old are you? ")
```

来自Input命令的所有数据都存储为字符串变量。

![](img/140ffc487d82ceeb0aea36a604da7885_34_4.png)

### 步骤 10

在组合整数和浮点数时，Python通常将整数转换为浮点数，但值得注意的是Python不会返回精确值。在将浮点数转换为整数时，Python总是向下舍入到最近的整数，称为截断；在我们的例子中，13.99变成了13而不是13.99。

![](img/140ffc487d82ceeb0aea36a604da7885_34_5.png)

## 用户输入

我们之前在几个示例中已经看到一些基本的用户与代码交互，因此现在是一个很好的时机，专注于如何从用户那里获取信息，然后存储和呈现它。

## 用户友好

您希望从用户那里获得的输入类型将很大程度上取决于您正在编写的程序类型。例如，游戏可能会要求输入角色的姓名，而数据库可以要求输入个人详细信息。

### 步骤 1

如果尚未打开，请打开Python 3 IDLE Shell，并在编辑器中新建一个文件。让我们从非常简单的东西开始，输入：

```
print("Hello")
firstname=input("What is your first name? ")
print("Thanks.")
surname=input("And what is your surname? ")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_0.png)

### 步骤 3

现在我们已将用户的姓名存储在几个变量中，可以随时调用它们：

```
print("Welcome", firstname, surname, ". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_1.png)

### 步骤 2

保存并执行代码，正如您无疑已经猜到的，在IDLE Shell中，程序会要求输入您的名字，将其存储为变量firstname，然后是您的姓氏，也存储在其自己的变量（surname）中。

![](img/140ffc487d82ceeb0aea36a604da7885_35_2.png)

### 步骤 4

运行代码，您可以看到一个小问题，姓氏后面的句号前有一个空格。为了消除这个问题，我们可以在代码中用加号代替逗号：

```
print("Welcome", firstname, surname+". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_3.png)

### 步骤 5

您不必始终在input命令中包含引号文本。例如，您可以询问用户的姓名，并在下一行获取输入：

```python
print("Hello. What's your name?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_0.png)

### 步骤 6

上一步的代码通常被认为比在input命令中包含大量文本要整洁一些，但这不是一条铁律，因此在这些情况下请随心所欲。在此基础上扩展代码，尝试：

```python
print("Halt! Who goes there?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_1.png)

### 步骤 7

这或许是一个文本冒险游戏的不错开端？现在您可以在此基础上扩展，并使用用户的原始输入来丰富游戏：

```python
if name=="David":
    print("Welcome, good sir. You may pass.")
else:
    print("I know you not. Prepare for battle!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_2.png)

### 步骤 8

您在这里创建的是一个条件，我们很快就会介绍。简而言之，我们使用用户的输入并将其与条件进行比较。因此，如果用户输入David作为姓名，卫兵将允许他们无阻碍地通过。否则，如果他们输入的姓名不是David，卫兵将向他们发起战斗挑战。

![](img/140ffc487d82ceeb0aea36a604da7885_36_3.png)

### 步骤 9

正如您之前学到的，任何来自用户的输入都需要进行类型转换，以便将其转换为其他内容。这为input命令创造了一些有趣的扩展。例如：

```python
### Code to calculate rate and distance
print("Input a rate and a distance")
rate = float(input("Rate: "))
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_4.png)

### 步骤 10

为了完成速率和距离代码，我们可以添加：

```python
distance = float(input("Distance: "))
print("Time:", (distance / rate))
```

保存并执行代码，输入一些数字。使用float(input元素，我们告诉Python输入的任何内容都是浮点数而不是字符串。

![](img/140ffc487d82ceeb0aea36a604da7885_36_5.png)

## 创建函数

既然您已经掌握了变量和用户输入的使用，下一步就是学习函数。您已经使用过一些函数，例如print命令，但Python允许您定义自己的函数。

### 酷炫函数

函数是您输入到Python中以执行某项操作的命令。它是一小段自包含的代码，获取数据，对其进行处理，然后返回结果。

### 步骤 1

函数不仅处理数据。它们可以对数据进行排序，更改Python中各种有用的事物，例如将项目从一种格式转换为另一种格式的长度或类型，并检查文件的长度或类型。基本上，如果是一个后跟括号的短词。例如，len() 或 open()。

![](img/140ffc487d82ceeb0aea36a604da7885_37_0.png)

### 步骤 3

您可以以类似的方式将变量传递给函数。假设您想知道某人姓氏中的字母数量。您可以使用以下代码（在此示例中在文本编辑器中输入）：

```
name=input("Enter your surname: ")
count=len(name)
print("Your surname has", count, "letters in it.")
```

按F5并保存代码以执行它。

![](img/140ffc487d82ceeb0aea36a604da7885_37_1.png)

### 步骤 2

函数获取数据（通常是变量），对其进行处理并返回最终值。函数被编程为执行并返回括号内函数被编程的内容，因此如果您想知道单词antidestablishmentarianism中有多少个字母，您将输入：len("antidestablishmentarianism")，数字28将被返回。

![](img/140ffc487d82ceeb0aea36a604da7885_37_2.png)

### 步骤 4

Python内置了几十个函数，远多于在此有限空间内可以介绍的内容。但是，要查看Python 3可用的内置函数列表，请导航至 www.docs.python.org/3/library/functions.html。这些是预定义函数，但由于用户创建了更多函数，它们不是唯一可用的函数。

![](img/140ffc487d82ceeb0aea36a604da7885_37_3.png)





### 步骤 5

可以通过模块向 Python 模块添加其他功能。Python 提供了大量可用的模块，可以覆盖众多编程任务。它们添加功能，并可在需要时导入。例如，要使用高级数学函数，请输入：

```
import math
```

输入后，您即可访问 math 模块的所有函数。

![](img/140ffc487d82ceeb0aea36a604da7885_38_0.png)

### 步骤 6

要使用模块中的函数，请输入函数名。模块名后跟一个句点，然后是函数名。例如，使用 math 模块，因为您刚刚将其导入 Python，您可以使用平方根函数。为此，请输入：

```
math.sqrt(16)
```

您可以看到代码呈现为 module function(data) 的形式。

![](img/140ffc487d82ceeb0aea36a604da7885_38_1.png)

## 锻造函数

有许多由其他 Python 程序员创建的不同函数可供导入，您将来无疑会遇到一些优秀示例；您也可以使用 def 命令创建自己的函数。

### 步骤 1

选择文件 > 新建文件进入编辑器，让我们创建一个名为 Hello 的函数，用于向用户问好。

输入：

```
def Hello():
    print("Hello")
Hello()
```

按 F5 保存并运行脚本。您可以在 Shell 中看到 Hello，输入 Hello() 即可返回新函数。

![](img/140ffc487d82ceeb0aea36a604da7885_38_2.png)

### 步骤 3

要进一步修改，请删除脚本中的 Hello("David") 行（即最后一行），并按 Ctrl+S 保存文件。关闭编辑器并创建新文件（文件 > 新建文件）。输入以下内容：

```
from Hello import Hello
Hello("David")
```

按 F5 保存并执行代码。

![](img/140ffc487d82ceeb0aea36a604da7885_38_3.png)

### 步骤 2

现在让我们扩展函数，使其接受要读取的脚本变量，例如用户的名字。编辑您的

```
def Hello(name):
    print("Hello", name)
Hello("David")
```

现在它将接受变量 name，否则会打印 Hello David。在 Shell 中，输入：name="Bob"，然后 Hello(name)。您的函数现在可以将变量传递给它。

![](img/140ffc487d82ceeb0aea36a604da7885_38_4.png)

### 步骤 4

您刚才所做的是从保存的 Hello.py 程序中导入 Hello 函数，然后用它向 David 打招呼。模块和函数的工作原理就是这样：导入模块，然后使用函数。尝试这个示例，并对其进行修改以获取额外学分：

```
def add(a, b):
    result = a + b
    return result
```

![](img/140ffc487d82ceeb0aea36a604da7885_38_5.png)

## 条件和循环

条件和循环使程序变得有趣；它们可以很简单，也可以相当复杂。您如何使用它们很大程度上取决于程序试图实现的目标；它们可能是游戏中剩余的生命数量，也可能只是显示一个倒计时。

### 真条件

一开始保持条件简单，可以让学习编程变得更加愉快。那么，让我们先检查某事是否为真，如果不是，则执行其他操作。

### 步骤 1

让我们创建一个新的 Python 程序，要求用户输入一个四个字母的单词，然后检查它是否为输入变量。

```
word=input("Please enter a four-letter word: ")
```

![](img/140ffc487d82ceeb0aea36a604da7885_39_0.png)

### 步骤 3

现在您可以使用 if 语句检查长度变量是否等于四，如果符合规则则打印一条友好的消息：

```
word_length==4
if word_length == 4:
    print (word, "is a four-letter word. Well done.")
```

双等号 (==) 表示检查某事是否等于另一事。

![](img/140ffc487d82ceeb0aea36a604da7885_39_1.png)

### 步骤 2

现在我们可以创建一个新变量，然后使用 len 函数并将 word 变量传递给它，以获取用户刚刚输入的字母总数：

```
word_length=len(word)
```

![](img/140ffc487d82ceeb0aea36a604da7885_39_2.png)

### 步骤 4

if 末尾的冒号告诉 Python，如果此处缩进，则语句为真，或者冒号后的任何缩进内容都会执行。接下来，将光标移回编辑器开头：

```
word=input("Please enter a four-letter word: ")
word_length=len(word)
if word_length == 4:
    print (word, "is a four-letter word. Well done.")
else:
    print (word, "is not a four-letter word.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_39_3.png)

### 步骤 5

按 F5 保存代码并执行。您应该先在 Shell 中输入一个四个字母的单词；您应该会收到返回消息，说明该单词是四个字母。现在再次按 F5 重新运行程序，但这次输入一个五个字母的单词。Shell 将显示它不是四个字母的单词。

![](img/140ffc487d82ceeb0aea36a604da7885_40_0.png)

### 步骤 6

现在扩展代码以包含另一个条件。最终，它可能会变得相当复杂。我们添加了一个针对三个字母单词的条件：

```
word=input("Please enter a four-letter word: ")
word_length=len(word)
if word_length == 4:
    print (word, "is a four-letter word. Well done.")
elif word_length == 3:
    print (word, "is a three-letter word. Try again.")
else:
    print (word, "is not a four-letter word.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_40_1.png)

## 循环

循环看起来与条件非常相似，但在操作上有些不同。循环会多次运行相同的代码块，通常在条件的支持下进行。

### 步骤 1

让我们从一个简单的 While 语句开始。与 IF 类似，缩进的代码将检查某事是否为真，然后运行

```
x = 1
while x < 10:
    print (x)
    x = x + 1
```

![](img/140ffc487d82ceeb0aea36a604da7885_40_2.png)

### 步骤 3

For 循环是另一个示例。For 用于遍历方括号内的变量。例如，存储为 words=["cat", "dog", "Unicorn"] 的列表

```
for word in words:
    print (word)
```

![](img/140ffc487d82ceeb0aea36a604da7885_40_3.png)

### 步骤 2

if 和 while 的区别在于，当 while 到达缩进代码末尾时，它会返回并检查语句是否仍为真。在我们的示例中，x 小于 10。每次循环，它打印 x 的当前值，然后给该值加一。当 x 最终等于 10 时，它停止。

![](img/140ffc487d82ceeb0aea36a604da7885_40_4.png)

### 步骤 4

For 循环也可以在倒计时示例中使用，方法是使用 range 函数：

```
for x in range (1, 10):
    print (x)
```

这里不需要 x=x+1 部分，因为 range 函数会在使用的第一个和最后一个数字之间创建一个列表。

![](img/140ffc487d82ceeb0aea36a604da7885_40_5.png)

## Python 模块

我们之前提到过模块，（Math 模块）但由于模块是充分利用 Python 的重要组成部分，因此值得花更多时间来了解它们。在此示例中，我们使用的是 Python 3 的 Windows 版本。

### 掌握模块

将模块视为导入到 Python 代码中的扩展，以增强和扩展其功能。有无数个模块可用，正如我们所见，您甚至可以创建自己的模块。

### 步骤 1

虽然 Python 内置的函数很好，但功能有限。然而，使用模块可以让我们制作更复杂的程序。如您所知，模块是被导入的 Python 脚本，例如 import math。

![](img/140ffc487d82ceeb0aea36a604da7885_41_0.png)

### 步骤 3

结果是 IDLE Shell 中出现错误，因为 pygame 模块在 Python 中未被识别或未安装。要安装模块，我们可以使用 PIP（Pip Installs Packages）。关闭 IDLE Shell，进入命令提示符或终端会话。在提升的管理员命令提示符处，输入：pip install pygame

![](img/140ffc487d82ceeb0aea36a604da7885_41_1.png)

### 步骤 2

某些模块，尤其是在树莓派上，默认包含，math 模块就是一个典型的例子。遗憾的是，其他模块并不总是可用。非树莓派平台上的一个好例子是 pygame 模块，它包含许多有助于创建游戏的函数。尝试 import pygame。

![](img/140ffc487d82ceeb0aea36a604da7885_41_2.png)

### 步骤 4

PIP 安装需要提升的状态，因为它在不同位置安装组件。Windows 用户可以通过开始按钮搜索 CMD，右键单击结果，然后单击以管理员身份运行。Linux 和 Mac 用户可以使用 Sudo 命令，即 sudo pip install package。

![](img/140ffc487d82ceeb0aea36a604da7885_41_3.png)





### STEP 5

关闭命令提示符或终端并重新启动 IDLE Shell。当你现在输入：import pygame，该模块将被导入代码中而不会出现任何问题。你会发现，从互联网下载或复制的大多数代码都会包含各种独特的模块，这些模块通常是由于缺失而导致执行错误的根源。

```
import pygame
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_0.png)

### STEP 8

你可以在代码中导入多个模块。要扩展我们的示例，请使用：

```
import random
import math
for i in range(5):
    print(random.randint(1, 25))
print(math.pi)
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_1.png)

### STEP 6

模块包含在你自己的代码中实现特定结果所需的额外代码，就像我们之前尝试过的那样。例如：

```
import random
```

这会导入随机数生成器模块的代码。然后你可以使用这个模块来创建类似的东西：

```
for i in range(10):
    print(random.randint(1, 25))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_2.png)

### STEP 9

结果是一串随机数，后跟从 math 模块使用 print(math.pi) 函数获取的 Pi 值。你也可以使用 from import 命令从模块中导入特定函数，例如：

```
from random import randint
for i in range(5):
    print(randint(1, 25))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_3.png)

### STEP 7

保存并执行此代码后，将显示 1 到 25 之间的十个随机数。你可以调整 range 来显示更多或更少的数字，并设置更大或更小的范围。例如：

```
import random
for i in range(25):
    print(random.randint(1, 100))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_4.png)

### STEP 10

这有助于创建更精简的编程方法。你也可以导入 *，这将导入命名模块中定义的所有内容。然而，这通常被视为资源浪费，但它确实有效。最后，模块可以作为别名导入：

```
import math as m
print(m.pi)
```

当然，添加注释有助于让其他人了解正在发生的事情。

![](img/140ffc487d82ceeb0aea36a604da7885_42_5.png)

## 使用数据

![](img/140ffc487d82ceeb0aea36a604da7885_43_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_44_0.png)

数据就是一切。有了它，你可以按照自己的需求显示、控制、添加、删除、创建和操纵 Python。在接下来的页面中，我们将探讨如何创建列表、元组、字典和多维列表；并了解如何使用它们来构建令人兴奋且实用的程序。

然后，你可以学习如何使用日期和时间函数、向系统中的文件写入数据，甚至创建图形用户界面，将你的编程技能提升到新水平并产生新的项目构思。

- 46 列表
- 48 元组
- 50 字典
- 52 分割和连接字符串
- 54 格式化字符串
- 56 日期和时间
- 58 打开文件
- 60 写入文件
- 62 异常
- 64 Python 图形

## 列表

列表是你在 Python 中会遇到的最常见的数据结构类型之一。列表只是一组项目（或者如果你愿意，称为数据），可以整体访问，也可以根据需要单独访问。

### 使用列表

列表在 Python 中非常实用。列表可以包含字符串、整数以及变量。你甚至可以在列表中包含函数，以及列表中的列表。

#### STEP 1

列表是一系列称为项目的数据值。你使用方括号。列表后跟等号，然后是方括号和用逗号分隔的项目；注意字符串使用引号：

```
numbers = [1, 4, 7, 21, 98, 156]
```

```
mythical_creatures = ["Unicorn", "Bairog", "Vampire", "Dragon", "Minotaur"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_45_0.png)

#### STEP 3

你也可以通过在项目编号前使用负号来访问或索引列表中的最后一个项目 [-1]，或者倒数第二个项目 [-2]，依此类推。尝试引用列表中不存在的项目，例如 [10]，将返回错误。

```
numbers[-1]
```

```
mythical_creatures[-4]
```

![](img/140ffc487d82ceeb0aea36a604da7885_45_1.png)

#### STEP 2

定义列表后，你可以从第一个项目条目（索引为 0）开始，依次调用每个项目，即 1、2、3 等等。列表通过引用其名称，后跟一个数字来访问。例如：

numbers

调用列表的全部内容。

```
numbers[3]
```

调用列表中从零开始的第三个项目（在此例中为 21）。

![](img/140ffc487d82ceeb0aea36a604da7885_45_2.png)

#### STEP 4

切片与索引类似，但你可以通过用冒号分隔项目编号来检索一个范围。

```
numbers[1:3]
```

将输出 4 和 7，即项目编号 1 和 2。请注意，返回的值不包括第二个索引位置；numbers[1:3] 返回 4 和 7，而不是 4、7 和 21。

![](img/140ffc487d82ceeb0aea36a604da7885_45_3.png)

#### STEP 5

你可以更新现有列表中的项目、删除项目、连接两个列表，甚至将列表合并在一起。例如，要连接两个列表，可以使用：

`everything = numbers + mythical_creatures`

然后使用以下命令查看合并后的列表：

`everything`

![](img/140ffc487d82ceeb0aea36a604da7885_46_0.png)

#### STEP 8

你可以通过在 Shell 中输入 dir(list) 来查看列表可以执行的操作。输出是可用的函数，例如，insert 和 pop 用于在特定位置添加和删除项目。要在项目索引 4 处插入数字 62：

`numbers.insert(4, 62)`

要删除它：

`numbers.pop(4)`

![](img/140ffc487d82ceeb0aea36a604da7885_46_1.png)

#### STEP 6

可以通过输入以下内容将项目添加到列表中：

`numbers=numbers+[201]`

或者对于字符串：

`mythical_creatures=mythical_creatures+["Griffin"]`

或者通过使用 append 函数：

`mythical_creatures.append("Nessie")`
`numbers.append(278)`

![](img/140ffc487d82ceeb0aea36a604da7885_46_2.png)

#### STEP 9

你还可以使用 list 函数将字符串分解为其组成部分。例如：

`list("David")`

这会将名字 David 分解为 'D'、'a'、'v'、'i'、'd'。然后可以将其传递给一个新列表：

```
name_list=["David Hayward"]
name_list
age=[44]
user = name_list + age
user
```

![](img/140ffc487d82ceeb0aea36a604da7885_46_3.png)

#### STEP 7

删除项目有两种方法。第一种是按项目编号：

`del numbers[7]`

或者，按项目名称：

`mythical_creatures.remove("Nessie")`

![](img/140ffc487d82ceeb0aea36a604da7885_46_4.png)

#### STEP 10

基于此，你可以创建一个程序来将某人的姓名和年龄存储为列表：

```
name=input("What's your name: ")
lname=list(name)
age=int(input("How old are you: "))
lage=[age]
user = lname + lage
```

合并后的姓名和年龄列表称为 user，可以通过在 Shell 中输入 user 来调用。尝试一下，看看你能做什么。

![](img/140ffc487d82ceeb0aea36a604da7885_46_5.png)

## 元组

元组与列表非常相似。但是，列表可以被更新、删除或以某种方式更改，而元组保持不变。这称为不可变性，非常适合存储固定数据项。

### 不可变元组

使用元组的原因取决于程序的预期用途。通常，元组用于特殊用途，但也用于例如冒险游戏中，用于存储非玩家角色名称。

#### STEP 1

元组的创建方式与列表相同，但在此示例中，你使用圆括号而不是方括号。例如：

```
months=("January", "February", "March", "April", "May", "June")
months
```

![](img/140ffc487d82ceeb0aea36a604da7885_47_0.png)

#### STEP 3

你可以将元组分组到包含多组数据的列表中。例如，这里是一个包含非玩家角色（NPC）及其名称的元组列表：NPC=[("Conan", 100), ("Belit", 80), ("Valeria", 95)]

![](img/140ffc487d82ceeb0aea36a604da7885_47_1.png)

#### STEP 2

与列表一样，命名元组中的项目可以根据其在数据范围中的位置进行索引，即：

```
months[0]
months[5]
```

但是，任何尝试删除或向元组添加内容的操作都会在 Shell 中导致错误。

![](img/140ffc487d82ceeb0aea36a604da7885_47_2.png)

#### STEP 4

可以通过在 Shell 中输入 NPC 来整体访问这些数据项；或者可以根据其位置 NPC[0] 进行索引。你还可以索引 NPC 列表中的单个元组：

```
NPC[0][1]
```

将显示 100。

![](img/140ffc487d82ceeb0aea36a604da7885_47_3.png)





#### STEP 5
值得注意的是，在列表中引用多个元组时，索引与常规略有不同。你可能会期望角色 Valeria 的 95 战斗评级为 NPC[4][5]，但事实并非如此。它实际上是：
`NPC[2][1]`

![](img/140ffc487d82ceeb0aea36a604da7885_48_0.png)

#### STEP 8
现在将元组解包为两个对应的变量：
`(name, combat_rating)=NPC`
你现在可以通过输入 name 和 combat_rating 来检查值。

![](img/140ffc487d82ceeb0aea36a604da7885_48_1.png)

#### STEP 6
这当然意味着索引遵循以下规则：

| 0 | 1, 1 |
| 0, 0 | 2 |
| 0, 1 | 2, 0 |
| 1, 0 | 2, 1 |
| 1, 0 | |

![](img/140ffc487d82ceeb0aea36a604da7885_48_2.png)

#### STEP 9
请记住，与列表一样，你也可以从数据列表末尾对元组进行索引。在我们的示例中，使用包含多个数据项的元组，你可以这样引用 Valeria 角色：
`NPC[2][-9]`

![](img/140ffc487d82ceeb0aea36a604da7885_48_3.png)

#### STEP 7
不过，元组使用了一种称为解包的功能，其中元组内存储的数据项被分配给变量。首先创建包含两个项目（名称和战斗评级）的元组。
`NPC=("Conan", 100)`

![](img/140ffc487d82ceeb0aea36a604da7885_48_4.png)

#### STEP 10
你可以使用 max 和 min 函数来查找数字。例如：
`numbers=(10,3, 23, 45.2, 109.3, 6.1, 56.7, 99)`
数字可以是整数和浮点数。要输出最高和最低值，请使用：
`print(max(numbers))`
`print(min(numbers))`

![](img/140ffc487d82ceeb0aea36a604da7885_48_5.png)

## 字典

列表非常有用，但 Python 中的字典是处理数据项更技术性的方式。起初它们可能有点难以掌握，但你很快就能将它们应用到自己的代码中。

### 键值对

字典类似于列表，但每个数据项都以一对形式出现，这些被称为键和值。键部分必须是唯一的，可以是数字或字符串，而值可以是你喜欢的任何数据项。

### STEP 1

假设你想在 Python 中创建一个电话簿。数据在花括号中，用冒号分隔键和值 Key: Value。例如：

```
phonebook={"Emma": 1234, "Daniel": 3456, "Hannah": 6789}
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_0.png)

### STEP 3

与列表和元组一样，你可以通过给字典命名来检查字典的内容；你已在本示例中输入了内容。这将以类似于列表的方式显示你输入的数据项，你现在无疑已经很熟悉了。

![](img/140ffc487d82ceeb0aea36a604da7885_49_1.png)

### STEP 2

与大多数列表、元组等一样，字符串需要用引号（单引号或双引号）括起来，而整数可以不加引号。请记住，值可以是字符串或整数，你只需要将相关的那个用引号括起来：

```
phonebook2={"David": "9987 654 321"}
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_2.png)

### STEP 4

使用字典的好处是，你可以输入键来索引值。使用前面步骤中的电话簿示例，你可以输入：

```
phonebook["Hannah"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_49_3.png)

### STEP 5

向字典添加内容也很简单。你可以包含如下值项：

```python
phonebook["David"] = "9987 654 321"
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_0.png)

### STEP 8

接下来，你需要定义用户输入及其电话变量：一个用于人的姓名，另一个用于电话号码（让我们保持简单，以避免冗长的 Python 代码）：

```python
name=input("Enter name: ")
number=int(input("Enter phone number: "))
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_1.png)

### STEP 6

你也可以通过发出 del 命令后跟项的键来从字典中删除项；值也会被删除，因为两者都作为一对数据项工作：

```python
del phonebook["David"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_2.png)

### STEP 9

请注意，我们将数字保留为整数而不是字符串，尽管值可以是两者之一。现在你需要将用户输入的变量添加到新创建的空字典中。使用与步骤 5 相同的过程，你可以输入：

```python
phonebook[name] = number
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_3.png)

### STEP 7

更进一步，如何创建键和值项？创建一个新的编辑器实例，从在新的空字典中编码开始：

```python
phonebook={}
```

![](img/140ffc487d82ceeb0aea36a604da7885_50_4.png)

### STEP 10

现在，当你保存并执行代码时，Python 会将这些条目添加到 phonebook 字典中，你可以通过在 Shell 中输入以下内容来测试：

```
phonebook
phonebook["David"]
```

如果数字需要包含空格，则需要将其设为字符串，因此请删除输入中的 int 部分。

![](img/140ffc487d82ceeb0aea36a604da7885_50_5.png)

## 分割和连接字符串

在处理 Python 中的数据时，尤其是来自用户输入的数据，你无疑会遇到长字符串集合。Python 编程中一项有用的技能是能够分割这些长字符串以提高可读性。

### 字符串理论

你已经研究过一些列表函数，使用了 .insert()、.remove() 和 .pop，但也有可以应用于字符串的函数。

### STEP 1

字符串函数库中的主要工具是 .split()。使用它，你可以根据括号内的参数将数据字符串分开。例如，这是一个包含三个项目的字符串，每个项目都由空格分隔：

```
text="Daniel Hannah Emma"
```

![](img/140ffc487d82ceeb0aea36a604da7885_51_0.png)

### STEP 3

请注意，text.split 部分有括号，括号内有引号，然后是一个空格，后跟闭合引号。空格是分隔符，表示每个列表项条目都由空格分隔。同样，CSV（逗号分隔值）内容包含逗号，因此你会使用：

```
text="January,February,March,April,May,June"
months=text.split(",")
```

![](img/140ffc487d82ceeb0aea36a604da7885_51_1.png)

### STEP 2

现在让我们将字符串转换为列表并分割姓名：
`names = text.split(" ")`

然后输入新列表的名称 names，以查看三个项目。

![](img/140ffc487d82ceeb0aea36a604da7885_51_2.png)

### STEP 4

你之前已经看到如何使用名称将字符串分割为单个字母列表：`name=list("David")`

返回的值是 'D'、'a'、'v'、'i'、'd'。虽然在一般情况下这似乎有点无用，但例如创建拼写游戏时可能会很有用。

![](img/140ffc487d82ceeb0aea36a604da7885_51_3.png)

### STEP 5

.split 函数的对立面是 join，你可以将它们全部连接起来，根据你编写的程序形成单词或字符串中的项目。例如：

```
alphabet="".join(["a","b","c","d","e"])
```

这将在 Shell 中显示 'abcde'。

![](img/140ffc487d82ceeb0aea36a604da7885_52_0.png)

### STEP 8

与 .split 函数一样，分隔符不限于某一种；它也可以是逗号、句点、连字符或任何你喜欢的内容：

```
colours=["Red", "Green", "Blue"]
col="".join(colours)
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_1.png)

### STEP 6

因此，你可以将 join 应用于步骤 4 中创建的名称的分隔形式，再次组合字母以形成名称：

```
name="".join(name)
```

我们已将字符串重新连接起来，并保留了调用的名称，将其传递给 join 函数。

![](img/140ffc487d82ceeb0aea36a604da7885_52_2.png)

### STEP 9

有一些有趣的函数可以应用于字符串，例如 capitalize 和 title。例如：

```
title="conan the cimmerian"
title.capitalize()
title.title()
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_3.png)

### STEP 7

使用 join 函数的一个好例子是，当你有一个想要组合成句子的单词列表时：

```
list=["Conan", "raised", "his", "mighty", "sword",
"and", "struck", "the", "demon"]
text="".join(list)
```

请注意 join 函数前引号之间的空格（步骤 6 的 join 中没有空格）

![](img/140ffc487d82ceeb0aea36a604da7885_52_4.png)

### STEP 10

你也可以在字符串上使用逻辑运算符，即 'in' 和 'not in' 函数。这些函数使你能够检查字符串是否包含（或不包含）一系列字符：

```
message="Have a nice day"
"nice" in message
"bad" not in message
"day" not in message
"night" in message
```

![](img/140ffc487d82ceeb0aea36a604da7885_52_5.png)





## 格式化字符串

当您处理数据、创建列表、字典和对象时，通常可能希望打印出结果。将字符串与数据合并很容易，尤其是使用 Python 3，因为早期版本的 Python 倾向于使事情变得复杂。

### 字符串格式化

自 Python 3 以来，字符串格式化变得更加整洁，使用 .format 函数结合花括号。与早期版本相比，这是一种更合理、结构更好的方法。

### 步骤 1

Python 中的基本格式化是使用花括号将每个变量调用到字符串中。

```
name="Conan"
print("The barbarian hero of the Hyborian Age is: {}".format(name))
```

![](img/140ffc487d82ceeb0aea36a604da7885_53_0.png)

### 步骤 2

请记住用两组括号关闭 print 函数，因为您将变量放在一组括号中，而将 print 函数放在另一组括号中。您可以在单个 print 函数中包含多个字符串格式化实例：

```
name="Conan"
place="Cimmeria"
print("{} hailed from the North, in a cold land known as {}.".format(name, place))
```

![](img/140ffc487d82ceeb0aea36a604da7885_53_2.png)

### 步骤 3

当然，您也可以将整数加入其中：

```
number=10000
print("{} of {} was a skilled mercenary, and thief too. He once stole {} gold from a merchant.".format(name, place, number))
```

![](img/140ffc487d82ceeb0aea36a604da7885_53_1.png)

### 步骤 4

应用字符串格式化有多种不同的方法，有些很简单，如我们在此所示；其他方法可能要复杂得多。这完全取决于您希望从程序中获得什么。关于字符串格式化，一个值得经常参考的好地方是 Python 文档网页，位于 www.docs.python.org/3/library/string.html。在这里，您将找到大量帮助。

![](img/140ffc487d82ceeb0aea36a604da7885_53_3.png)

### 步骤 5

有趣的是，您可以使用列表格式化函数前面的字符串来引用列表。您需要在列表名称前放置一个星号：

```
numbers=[1, 3, 45, 567546, 3425346345]
print("Some numbers: {0}, {0}, {0}".format(*numbers))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_0.png)

### 步骤 6

在列表中使用索引时，使用字符串格式化调用列表也同样适用。您可以根据每个项目的位置（从 0 到存在的任意数量）对其进行索引：

```
numbers=[1, 4, 7, 9]
print("More numbers: {3}, {0}, {2}, {1}".format(*numbers))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_2.png)

### 步骤 7

正如您可能猜到的，您可以在单个列表中混合字符串和整数，以便在 .format 函数中调用：

```
characters=["Conan", "Belit", "Valeria", 19, 27, 20]
print("{0} is {3} years old. Whereas {1} is {4} years old.".format(*characters))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_4.png)

### 步骤 8

您也可以以同样的方式打印用户输入的内容：

```
name=input("What's your name? ")
print("Hello {}.".format(name))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_1.png)

### 步骤 9

您可以扩展这个简单的代码示例，以显示用户输入姓名的第一个字母：

```
name=input("What's your name? ")
print("Hello {0}.".format(name))
Iname=list(name)
print("The first letter of your name is a {0}.".format(*Iname))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_3.png)

### 步骤 10

您还可以调用一对列表，并在同一个 print 函数中单独引用它们。回顾步骤 7 中的代码，您可以按如下方式修改：

```
names=["Conan", "Belit", "Valeria"]
ages=[25, 21, 22]
```

创建两个列表。现在您可以调用每个单独的项目：

```
print("{0}[0] is {1}[0] years old. Whereas {0}[1] is {1}[1] years old.".format(names, ages))
```

![](img/140ffc487d82ceeb0aea36a604da7885_54_5.png)

## 日期和时间

处理数据时，能够访问时间通常很方便。例如，您可能希望为条目添加时间戳，或查看用户何时登录系统以及登录了多久。幸运的是，得益于 Time 模块，获取日期和时间很容易。

### 时间领主

time 模块包含一些函数，可帮助您检索当前系统时间、从字符串中读取日期、格式化时间和日期等更多功能。

### 步骤 1

首先需要导入 time 模块。它是 Python 3 内置的命令，因此您不需要通过命令提示符和 pip 进行安装。导入后，您可以使用简单的命令调用当前时间和日期：

```
import time
time.asctime()
```

![](img/140ffc487d82ceeb0aea36a604da7885_55_0.png)

### 步骤 2

time 函数被分成九个元组，这些元组像其他元组一样被分成索引项，如下屏幕截图所示。

| 索引 | 字段 | 值 |
|---|---|---|
| 0 | 4 位年份 | 2016 |
| 1 | 月份 | 1 到 12 |
| 2 | 日期 | 1 到 31 |
| 3 | 小时 | 0 到 23 |
| 4 | 分钟 | 0 到 59 |
| 5 | 秒 | 0 到 61（60 为闰秒） |
| 6 | 星期 | 0 到 6（0 为星期一） |
| 7 | 一年中的天数 | 1 到 366（儒略日） |
| 8 | 日光节约时间 | -1, 0, 1，-1 表示库确定 DST |

### 步骤 3

您可以通过输入 time.localtime() 来查看时间呈现的结构：

输出显示如下：'time.struct_time(tm_year=2017, tm_mon=9, tm_mday=7, tm_hour=9, tm_min=6, tm_sec=13, tm_wday=3, tm_yday=250, tm_isdst=0)'；这显然取决于您当前的时间，而不是上面显示的时间。

![](img/140ffc487d82ceeb0aea36a604da7885_55_1.png)

### 步骤 4

time.strftime() 中内置了许多函数。使用它，您可以呈现非常广泛的参数，因为它将时间元组转换为字符串。例如，要显示当前星期几，可以使用：

```
time.strftime("%A")
```

![](img/140ffc487d82ceeb0aea36a604da7885_55_2.png)

### 步骤 5

这自然意味着您可以将各种函数融入到自己的代码中，例如：

```
time.strftime("%H")
time.strftime("%M")
time.strftime("%S")
time.strftime("%H:%M")
time.strftime("%H:%M:%S")
```

![](img/140ffc487d82ceeb0aea36a604da7885_56_0.png)

### 步骤 6

请注意最后两个条目，即 %H 和 %H%M，如最后一个条目所示，将它们作为 %H%M 输入在 Shell 中无法正确显示时间。您可以轻松使用 time.strftime("%H:%M") 来纠正此问题：

![](img/140ffc487d82ceeb0aea36a604da7885_56_1.png)

### 步骤 7

这意味着您将能够显示某事发生的时间，无论是当前时间还是用户输入姓名的时间。尝试在编辑器中运行此代码：

```
import time
name=input("Enter login name: ")
print("Welcome", name)
print("User", name, "logged in at", time.strftime("%H:%M"))
```

尝试进一步扩展它，以包括日期、月份、年份等等。

![](img/140ffc487d82ceeb0aea36a604da7885_56_2.png)

### 步骤 8

您在上一节末尾看到，在用户计算圆周率（Pi）到所需小数位数的代码中，您可以在 Python 中计时特定事件。取上面的代码并稍作修改，包括：

```
start_time=time.time()
```

然后是：

```
endtime=time.time()-start_time
```

![](img/140ffc487d82ceeb0aea36a604da7885_56_3.png)

### 步骤 9

输出将类似于下面的屏幕截图。计时器函数需要位于输入语句的两侧，因为那是创建变量名的时候，具体取决于用户登录花了多长时间。然后，时间长度将作为 endtime 变量显示在代码的最后一行。

![](img/140ffc487d82ceeb0aea36a604da7885_56_4.png)

### 步骤 10

使用 time 可以做很多事情，它显示自 1970 年 1 月 1 日以来的秒数。如果您想深入了解 time 模块，则在 Shell 中输入 help(time) 以显示当前 Python 版本的 time 模块帮助文件。

![](img/140ffc487d82ceeb0aea36a604da7885_56_5.png)





## 打开文件

在 Python 中，你可以在程序中读取文本文件和二进制文件。你也可以写入文件，这一点我们将在下一部分介绍。读取和写入文件使你能够输出和存储程序中的数据。

## 打开、读取和写入

在 Python 中，你创建一个文件对象，类似于创建变量，只是使用 open() 函数传入文件。文件通常分为文本或二进制。

### 步骤 1

首先在系统的文本编辑器中输入一些文本。最好使用文本编辑器，而不是字处理器，因为字处理器包含背景格式和其他元素。在我们的示例中，我们将诗保存为 Cromerian，作者是 Robert E Howard。你需要将文件保存为 poem.txt。

![](img/140ffc487d82ceeb0aea36a604da7885_57_0.png)

### 步骤 2

你使用 open() 函数将文件作为对象传入变量。你可以随意命名文件对象，但需要告诉 Python 你要打开的文本文件的名称和位置：

```
poem = open("/home/pi/Documents/Poem.txt")
```

![](img/140ffc487d82ceeb0aea36a604da7885_57_2.png)

### 步骤 3

如果你现在在 Shell 中输入 poem，你将得到关于刚刚要求打开的文本文件的一些信息。你现在可以使用 poem 变量来读取文件的内容：

```
poem.read()
```

请注意，文本中的 \n 条目表示新行，就像你之前使用的那样。

![](img/140ffc487d82ceeb0aea36a604da7885_57_1.png)

### 步骤 4

如果你第二次输入 poem.read()，你会注意到文本已从文件中删除。你需要再次输入：poem = open("/home/pi/Documents/Poem.txt") 来重新创建文件。不过这次，请输入：

```
print(poem.read())
```

![](img/140ffc487d82ceeb0aea36a604da7885_57_3.png)

### 步骤 5

就像列表、元组、字典等一样，文本也是如此。例如：

```
poem.read(5)
```

显示前五个字符，而再次输入：

```
poem.read(5)
```

将显示接下来的五个字符。输入 (1) 将一次显示一个字符。

![](img/140ffc487d82ceeb0aea36a604da7885_58_0.png)

### 步骤 6

同样，你可以使用 readline() 函数一次显示一行文本。例如：

```
poem = open("/home/pi/Documents/Poem.txt")
poem.readline()
```

将显示文本的第一行，使用：

```
poem.readline()
```

再次显示下一行文本。

![](img/140ffc487d82ceeb0aea36a604da7885_58_2.png)

### 步骤 7

你可能已经猜到，你可以将 readline() 函数传入变量，从而允许你在需要时再次调用它：

```
poem = open("/home/pi/Documents/Poem.txt")
line = poem.readline()
line
```

![](img/140ffc487d82ceeb0aea36a604da7885_58_4.png)

### 步骤 8

进一步扩展，你可以使用 readlines() 获取文本的所有行并将其存储为多个列表。这些随后可以存储为变量：

```
poem = open("/home/pi/Documents/Poem.txt")
lines = poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](img/140ffc487d82ceeb0aea36a604da7885_58_1.png)

### 步骤 9

你也可以使用 for 语句将文本行读回给我们：

```
for lines in lines:
    print(lines)
```

由于这是 Python，还有其他方法可以产生相同的输出：

```
poem = open("/home/pi/Documents/Poem.txt")
for lines in poem:
    print(lines)
```

![](img/140ffc487d82ceeb0aea36a604da7885_58_3.png)

### 步骤 10

让我们想象一下，你想一次打印一个字符，就像旧式点阵打印机一样。你可以使用 time 模块，结合你在这里学到的内容。试试这个：

```
import time
poem = open("/home/pi/Documents/Poem.txt")
lines = poem.read()
for lines in lines:
    print(lines, end="")
    time.sleep(.15)
```

输出很有趣，而且很容易融入你自己的代码中。

![](img/140ffc487d82ceeb0aea36a604da7885_58_5.png)

## 写入文件

在 Python 中读取外部文件当然很方便，但写入文件更好。使用 write() 函数，你可以将程序的结果输出到文件中，然后可以将其 read() 回 Python。

### 写入和关闭

write() 函数比 read() 稍微复杂一些。除了文件名，你还必须包含一个访问模式，它决定相关文件是以读取模式还是写入模式打开。

### 步骤 1

首先打开 IDLE 并输入以下内容：

```
t=open("C:/home/pi/Documents/text.txt","w")
```

将目标从 /home/pi/Documents 更改为你自己的系统。这段代码将使用变量 't' 在写入模式下创建一个名为 text.txt 的文本文件。如果该位置没有该名称的文件，它将创建一个。如果已存在，它将覆盖它，所以要小心。

![](img/140ffc487d82ceeb0aea36a604da7885_59_0.png)

### 步骤 2

你现在可以使用 write() 函数向文本文件写入内容。这与 read() 相反，是写入行而不是读取行。试试这个：

```
t.write("You awake in a small, square room. A single table stands to one side, there is a locked door in front of you.")
```

请注意 109。这是你输入的字符数。

![](img/140ffc487d82ceeb0aea36a604da7885_59_2.png)

### 步骤 3

但是实际的文本文件仍然是空白的（你可以通过打开它来检查）。这是因为你已将文本行写入文件对象，但未将其提交到文件本身。write() 函数的一部分是你需要将更改提交到文件，你可以通过输入以下内容来完成：

```
t.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_59_1.png)

### 步骤 4

如果你现在用文本编辑器打开文本文件，你可以看到你创建的行已写入文件。这为我们提供了一些有趣的可能性的基础；也许是创建你自己的日志文件，甚至是冒险游戏的开端。

![](img/140ffc487d82ceeb0aea36a604da7885_59_3.png)

### 步骤 5

要扩展这段代码，你可以使用模式 'a'（追加模式）重新打开文件。这将把任何文本添加到新行，而不是擦除文件并创建新文件。例如：

```
t=open("/home/pi/Documents/text.txt","a")
t.write("\n")
t.write("You stand and survey your surroundings.\nOn top of the table is some meat, and a cup of water.\n")
```

![](img/140ffc487d82ceeb0aea36a604da7885_60_0.png)

### 步骤 6

你可以继续逐行扩展文本，每行以新行 (\n) 结尾。完成后，用 t.close() 结束代码，并在文本编辑器中打开文件以查看结果。

```
t.write("The door is made of solid oak with iron strips. It's bolted from the outside, locking you in. You are a prisoner!.\n")
t.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_60_2.png)

### 步骤 7

使用 open() 函数时，有多种文件访问类型需要考虑。每种都取决于文件的访问方式，甚至光标的位置。例如，r+ 以读写模式打开文件，并将光标放在文件开头。

![](img/140ffc487d82ceeb0aea36a604da7885_60_4.png)

### 步骤 8

你可以将变量传递到你在 Python 中创建并写入的文件中。也许你想将圆周率 Pi 的值写入文件。你可以从 math 模块调用 Pi，创建一个新文件，并将 Pi 的输出传递到新文件中：

```
import math
print("Value of Pi is: ",math.pi)
print("\nWriting to a file now...")
```

![](img/140ffc487d82ceeb0aea36a604da7885_60_1.png)

### 步骤 9

现在让我们创建一个名为 pi 的变量，并将其赋值为 Pi 的值：

```
pi=math.pi
```

你还需要创建一个新文件来写入 Pi：

```
t=open("/home/pi/Documents/pi.txt","w")
```

请记住将文件位置更改为你自己的系统设置。

![](img/140ffc487d82ceeb0aea36a604da7885_60_3.png)

### 步骤 10

最后，你可以使用字符串格式化来调用更改并关闭文件。然后提交更改并关闭文件：

```
t.write("Value of Pi is: {}".format(pi))
t.close()
```

从结果可以看出，你可以将任何变量传递到文件中。

![](img/140ffc487d82ceeb0aea36a604da7885_60_5.png)





## 异常

编写代码时，你自然会遇到一些无法控制的问题。假设你要求用户除以两个数字，而他们试图除以零。这将创建一个错误并中断你的代码。

## 异常对象

与其停止代码的流程，Python 包含异常对象来处理代码中的意外错误。你可以通过创建可能发生异常的条件来应对错误。

### 步骤 1

你可以通过简单地尝试将一个数字除以零来创建异常错误。这将报告 ZeroDivisionError: division by zero 消息，如屏幕截图所示。ZeroDivisionError 部分是异常类，有很多这样的类。

```
Python 3.5.2 (v3.5.2:4def2a2, Oct 14 2015, 17:33:37)
[GCC 4.2.1 (Apple Inc. build 5666) (dot 3)] on darwin
Type "copyright", "credits" or "license()" for more information.
>>> 10/0
Traceback (most recent call last):
  File "<pyshell#0>", line 1, in <module>
    10/0
ZeroDivisionError: division by zero
>>>
```

### 步骤 2

大多数异常在 Python 遇到代码中固有错误时会自动引发。但是，你可以创建自己的异常，这些异常旨在捕获潜在错误并对其做出反应，而不是让代码失败。

- SystemExit
- KeyboardInterrupt
- GeneratorExit
- StopIteration
- StandardError
- ArithmeticError
- FloatingPointError
- OverflowError
- ZeroDivisionError
- AssertionError
- AttributeError
- EnvironmentError
- EOFError
- ImportError
- LookupError
- IndexError
- KeyError
- MemoryError
- NameError
- UnboundLocalError
- ReferenceError
- RuntimeError
- NotImplementedError
- SyntaxError
- IndentationError
- TabError
- SystemError
- TypeError
- ValueError
- Warning
- DeprecationWarning
- PendingDeprecationWarning
- RuntimeWarning
- SyntaxWarning
- UserWarning
- FutureWarning

### 步骤 3

你可以使用 raise 异常函数在 Python 中创建自己的错误处理代码。假设你的代码让你在宇宙中 warp，但过多的 warp 会导致 warp 核心破裂。为了防止游戏因 warp 核心超新星爆炸而退出，你可以创建一个自定义异常：

`raise Exception("warp core breach")`

```
Python 3.5.2 (v3.5.2:4def2a2, Oct 14 2015, 17:33:37)
[GCC 4.2.1 (Apple Inc. build 5666) (dot 3)] on darwin
Type "copyright", "credits" or "license()" for more information.
>>> raise Exception("warp core breach")
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    raise Exception("warp core breach")
Exception: warp core breach
>>>
```

### 步骤 4

要捕获代码中的任何错误，你可以将潜在错误包含在 try 块中。该块由 try、except、else 组成，代码保存在 try 中，如果有异常则执行某些操作，否则执行其他操作。

```
import sys
### import your operations here
try:
    pass
except Exception:
    # exception handling do this ---->
    pass
except Exception as e:
    # exception e, exception do this ---->
    pass
else:
    # If there is no exception, then do this ---->
    pass
```

### 步骤 5

例如，使用除以零错误。你可以创建一个异常，使代码能够处理错误而不会因问题导致 Python 退出：

```
try:
    a = int(input("Enter the first number: "))
    b = int(input("Enter the second number: "))
    print(a / b)
except ZeroDivisionError:
    print("You have tried to divide by zero!")
else:
    print("You didn't divide by zero. Well done!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_0.png)

### 步骤 6

你可以使用异常来处理各种有用的任务。沿用我们之前教程中的示例，假设你想打开一个文件并向其中写入：

```
try:
    txt = open("/home/pi/Documents/textfile.txt", "r+")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print("Error: unable to write the file. Check permissions")
else:
    print("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_2.png)

### 步骤 7

显然，由于文件 textfile.txt 不是以只读方式打开（“r”部分），这行不通。因此，在这种情况下，你使用 IOError 类创建了一个异常，告知用户权限不正确。

![](img/140ffc487d82ceeb0aea36a604da7885_62_4.png)

### 步骤 8

自然，你可以通过将已知的“r”只读实例更改为“w”写入来快速修复问题。这样，将创建文件并写入内容，然后提交更改到文件。最终结果将报告一组不同的情况，在此例中，代码成功执行。

![](img/140ffc487d82ceeb0aea36a604da7885_62_1.png)

### 步骤 9

你也可以使用 finally 块，它在我们的示例中以类似方式工作，但不能与 else 一起使用。要使用步骤 6 中的示例：

```
try:
    txt = open("/home/pi/Documents/textfile.txt", "r+")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print("Error: unable to write the file. Check permissions")
finally:
    print("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_3.png)

### 步骤 10

与之前一样，会发生错误，因为你使用了，然后代码将在不在 IDLE Shell 中显示错误的情况下执行。不用说，第一次正确编写异常代码可能有点棘手。不过，多加练习，你就会掌握诀窍。

![](img/140ffc487d82ceeb0aea36a604da7885_62_5.png)

## Python 图形

无论是作为游戏还是程序，在屏幕上处理文本都很棒，但总会有那么一段时间，一点图形表示不会错。Python 3 有多种方式来包含图形，而且它们也出人意料地强大。

### 图形化

你可以绘制简单的图形、线条、正方形等等，也可以使用众多可用的 Python 模块之一，来呈现一些壮观的效果。

### 步骤 1

开始学习的最佳图形模块之一是 Turtle。顾名思义，Turtle 模块基于许多学校使用的海龟机器人，可以编程在地板上的一张大纸上画画。可以使用以下命令导入 Turtle 模块：import turtle

![](img/140ffc487d82ceeb0aea36a604da7885_63_0.png)

### 步骤 2

让我们从绘制一个简单的圆开始。新建文件，然后输入以下代码：

```
import turtle
turtle.circle(50)
turtle.getscreen()._root.mainloop()
```

与往常一样，按 F5 保存代码并执行。现在将打开一个新窗口，'Turtle' 将绘制一个圆。

![](img/140ffc487d82ceeb0aea36a604da7885_63_2.png)

### 步骤 3

命令 turtle.circle(50) 在屏幕上绘制圆，50 是大小。如果你愿意，可以尝试不同的大小，比如 100、150 及更大；你可以绘制圆以外的形状：turtle.circle(50, 180)，其中大小是 50，但你告诉 Python 只绘制圆的 180°。

![](img/140ffc487d82ceeb0aea36a604da7885_63_1.png)

### 步骤 4

圆代码的最后一部分告诉 Python 保持打开，以便用户可以单击关闭。它正在导入 turtle

```
import turtle
print("Drawing a square.")
for t in range(4):
    turtle.forward(100)
    turtle.left(90)
turtle.getscreen()._root.mainloop()
```

你可以看到，我们插入了一个循环来绘制正方形的边。

![](img/140ffc487d82ceeb0aea36a604da7885_63_3.png)

### 步骤 5

你可以向正方形代码添加一行来添加一些颜色：

`turtle.color("red")`

然后你甚至可以通过输入 turtle.shape("turtle") 将字符更改为实际的海龟。你也可以使用命令 turtle.begin_fill() 和 turtle.end_fill() 用所选颜色填充正方形；在此例中，红色轮廓，黄色填充。

![](img/140ffc487d82ceeb0aea36a604da7885_64_0.png)

### 步骤 6

你可以看到，Turtle 模块可以绘制出相当不错的形状，并且随着你开始掌握其工作原理，会变得稍微复杂一些。输入此示例。

```
from turtle import *
color('red', 'yellow')
begin_fill()
while True:
    forward(200)
    left(170)
    if abs(pos()) < 1:
        break
end_fill()
done()
```

![](img/140ffc487d82ceeb0aea36a604da7885_64_2.png)

### 步骤 7

显示图形的另一种方法是使用 Pygame 模块。pygame 有多种方式可以帮助你将图形输出到屏幕，但目前让我们看看如何显示预定义图像。首先打开浏览器并找到一张图像，然后将其保存到保存 Python 代码的文件夹中。

![](img/140ffc487d82ceeb0aea36a604da7885_64_3.png)

### 步骤 8

现在让我们通过导入 pygame 模块来获取代码：

```
import pygame
pygame.init()

img = pygame.image.load("RPi.png")

white = (255, 255, 255)
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill(white)
screen.blit(img, (0, 0))
pygame.display.flip()

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

![](img/140ffc487d82ceeb0aea36a604da7885_64_1.png)

### 步骤 9

在上一步中，你导入了 pygame，启动了 pygame 引擎，并要求它导入我们保存的背景颜色图像，保存为 RPi.png。接下来，你定义了窗口大小以显示图像，并根据实际图像尺寸设置背景颜色。最后，你有一个循环来关闭窗口。

```
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((255, 255, 255))
screen.blit(img, (0, 0))
pygame.display.flip()

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### 步骤 10

按 F5 保存并执行代码，你的图像操作将在新窗口中显示。也看看 pygame 模块中的许多函数。

![](img/140ffc487d82ceeb0aea36a604da7885_64_4.png)





## 使用模块

Python模块只是一个由Python创建的源文件，其中包含类、函数和全局变量所需的代码。你可以绑定和引用模块来扩展功能，创建出更加精彩的Python程序。

想看看如何改进这些模块，为你的代码增添一些额外的功能吗？继续阅读，了解如何利用它们来打造出色的代码。

- 68 日历模块
- 70 操作系统模块
- 72 随机模块
- 74 Tkinter模块
- 76 Pygame模块
- 80 创建你自己的模块

![](img/140ffc487d82ceeb0aea36a604da7885_66_0.png)

## 日历模块

除了time模块，calendar模块在代码中执行时也能产生一些有趣的结果。它远不止是以类似time模块的格式显示日期，你实际上可以调用出日历墙式的显示。

### 处理日期

calendar模块内置于Python 3中。但是，如果出于某种原因它未安装，你可以作为Windows管理员使用pip install calendar进行添加，或者为Linux和macOS使用sudo pip install calendar。

### 步骤1

启动Python 3并输入：`import calendar`以将模块及其固有函数加载到内存中。加载到内存后，首先输入：
`sep=calendar.TextCalendar(calendar.SUNDAY)`
`sep.prmonth(2017, 9)`

![](img/140ffc487d82ceeb0aea36a604da7885_67_0.png)

### 步骤3

calendar模块中有许多函数可用于构建你自己的代码。例如，你可以显示两个特定年份之间的闰年数量：
`leaps=calendar.leapdays(1900, 2018)`
`print(leaps)`

结果是29，从1904年开始算起。

![](img/140ffc487d82ceeb0aea36a604da7885_67_1.png)

### 步骤2

你可以看到2017年9月的日期以日历墙式显示。当然，你可以将第二行中的2017, 9更改为任何想要的年份和月份，例如生日（1973, 6）。第一行将TextCalendar配置为从周日开始一周；如果你偏好，也可以选择周一。

![](img/140ffc487d82ceeb0aea36a604da7885_67_2.png)

### 步骤4

你甚至可以将那个特定的示例打造成一件作品，即你的交互式Python代码：

```
import calendar
print(">>>>>>>>>>>>>>>> Leap Year Calculator<<<<<<<<<<<<<<<<")
y1=int(input("Enter the first year: "))
y2=int(input("Enter the second year: "))
leaps=calendar.leapdays(y1, y2)
print("Number of leap years between ", y1, "and",
y2, "is", leaps)
```

![](img/140ffc487d82ceeb0aea36a604da7885_67_3.png)

### 步骤5

你还可以创建一个程序，显示给定年份中的所有日期、周和月份：

```python
import calendar
year=int(input("Enter the year to display: "))
print(calendar.prcal(year))
```

我们确信你会同意，这是一段非常实用的代码，值得随时备用。

![](img/140ffc487d82ceeb0aea36a604da7885_68_0.png)

### 步骤8

你还可以打印单独的月份或星期几：

```python
import calendar
for name in calendar.month_name:
    print(name)
import calendar
for name in calendar.day_name:
    print(name)
```

![](img/140ffc487d82ceeb0aea36a604da7885_68_1.png)

### 步骤6

有趣的是，我们还可以使用简单的for循环来列出一个月中的天数：

```python
import calendar
cal=calendar.TextCalendar(calendar.SUNDAY)
for i in cal.itermonthdays(2018, 6):
    print(i)
```

![](img/140ffc487d82ceeb0aea36a604da7885_68_2.png)

### 步骤9

calendar模块还允许我们以HTML编写函数，以便你可以在网站上显示。让我们先创建一个新文件：

```python
import calendar
cal=open("C:/home/pi/Documents/cal.html", "w")
cal.write(calendar.HTMLCalendar(calendar.SUNDAY).formatmonth(2018, 1))
cal.close()
```

这段代码将创建一个名为cal的HTML文件，用浏览器打开它，它将显示2018年1月的日历。

![](img/140ffc487d82ceeb0aea36a604da7885_68_3.png)

### 步骤7

你可以看到该代码在周（本例中为周日）产生了一些零，以及上个月的重叠日期。因此，日期计算将从2018年6月1日（星期五）开始，总共30天，正如输出正确显示的那样。

![](img/140ffc487d82ceeb0aea36a604da7885_68_4.png)

### 步骤10

当然，你可以修改它以将给定年份显示为网页日历：

```python
import calendar
year=int(input("Enter the year to display as a webpage: "))
cal=open("C:/home/pi/Documents/cal.html", "w")
cal.write(calendar.HTMLCalendar(calendar.MONDAY).formatyear(year))
cal.close()
```

这段代码要求用户输入一个年份，然后创建所需的网页。请记住更改你的文件目标。

![](img/140ffc487d82ceeb0aea36a604da7885_68_5.png)

## 操作系统模块

OS模块允许你直接与操作系统中内置的命令进行交互。命令因你运行的操作系统而异，有些适用于Windows，而其他则适用于Linux和macOS。

### 进入系统

OS模块的主要功能之一是能够列出、移动、创建、删除以及以其他方式与系统中存储的文件进行交互，使其成为备份代码的理想模块。

### 步骤1

你可以使用一些简单的系统环境函数来启动OS模块，以查看它如何与操作系统（或如果运行在树莓派上）进行交互。如果你使用Linux或树莓派，请尝试：

```python
import os
home=os.getcwd()
print(home)
```

![](img/140ffc487d82ceeb0aea36a604da7885_69_0.png)

### 步骤3

Windows的输出不同，因为那是由系统确定的Python当前工作目录；正如你所料，os.getcwd()函数要求Python检索当前工作目录。Linux用户将看到与树莓派类似的结果，macOS用户也是如此。

![](img/140ffc487d82ceeb0aea36a604da7885_69_1.png)

### 步骤2

打印变量home返回的结果是系统中当前用户的主文件夹。在我们的示例中，那是/home/pi；它将根据你登录的用户名和使用的操作系统而有所不同。例如，Windows 10将输出：C:\Program Files (x86)\Python36-32。

![](img/140ffc487d82ceeb0aea36a604da7885_69_2.png)

### 步骤4

OS模块的另一个有趣之处在于它能够启动主机系统中安装的程序。例如，如果你想从Python程序中启动Chromium浏览器，可以使用命令：

```python
import os
browser=os.system("/usr/bin/chromium-browser")
```

![](img/140ffc487d82ceeb0aea36a604da7885_69_3.png)

### 步骤5

os.system()函数允许与外部程序交互；你甚至可以使用此方法调用之前的Python程序。显然，你需要知道完整的路径和程序文件名才能成功运行。但是，你可以使用以下内容：

```python
import os
os.system("start chrome "https://www.youtube.com/feed/music"")
```

![](img/140ffc487d82ceeb0aea36a604da7885_70_0.png)

### 步骤6

在步骤5的示例中，我们使用了Windows，以显示OS模块在所有平台上大致工作方式相同。在这种情况下，我们打开了YouTube的音乐信息流页面，因此可以打开特定页面：

```python
import os
os.system("chromium-browser "http://bdmpublications.com/"")
```

![](img/140ffc487d82ceeb0aea36a604da7885_70_1.png)

### 步骤7

请注意上一步示例中使用了完整的命令和双引号。单引号将引号括起来以打开指定页面。你甚至可以使用变量在同一浏览器中调用多个标签页：

```python
import os
a=("chromium-browser "http://bdmpublications.com/")
b=("chromium-browser "http://www.google.co.uk"")
os.system(a + b)
```

![](img/140ffc487d82ceeb0aea36a604da7885_70_2.png)

### 步骤8

操作目录（如果你喜欢，也称为文件夹）的能力是OS模块的最佳功能之一。例如，要创建一个新目录，可以使用：

```python
import os
os.mkdir("NEW")
```

这将在当前工作目录中创建一个新目录，名称根据mkdir函数中的对象命名。

![](img/140ffc487d82ceeb0aea36a604da7885_70_3.png)

### 步骤9

你还可以通过输入以下内容重命名已创建的任何目录：

```python
import os
os.rename("NEW", "OLD")
```

要删除它们：

```python
import os
os.rmdir("OLD")
```

![](img/140ffc487d82ceeb0aea36a604da7885_70_4.png)

### 步骤10

另一个与OS一起使用的模块是shutil。你可以将shutil模块与OS和time一起使用，创建带时间戳的备份目录，并将文件复制到其中：

```python
import os, shutil, time
root_src_dir = r'/home/pi/Documents'
root_dst_dir = '/home/pi/backup/' + time.asctime()
for src_dir, dirs, files in os.walk(root_src_dir):
    dst_dir = src_dir.replace(root_src_dir, root_dst_dir, 1)
    if not os.path.exists(dst_dir):
        os.makedirs(dst_dir)
    for file_ in files:
        src_file = os.path.join(src_dir, file_)
        dst_file = os.path.join(dst_dir, file_)
        if os.path.exists(dst_file):
            os.remove(dst_file)
        shutil.copy(src_file, dst_dir)
print(">>>>>>>>>>>>>>Backup complete<<<<<<<<<<<<<<<")
```

![](img/140ffc487d82ceeb0aea36a604da7885_70_5.png)





## 随机模块

随机模块是你在Python编程生涯中很可能多次遇到的一个模块；正如其名称所示，它旨在创建随机数字或字母。然而，它并非真正的随机，但足以满足大部分需求。

## 随机数字

random模块中包含众多函数，应用这些函数可以创建一些有趣且非常有用的Python程序。

### 步骤 1
与其他模块一样，在使用本教程中将要介绍的任何函数之前，你需要先导入random。让我们从简单地打印一个1到5之间的随机数开始：

```python
import random
print(random.randint(0,5))
```

![](img/140ffc487d82ceeb0aea36a604da7885_71_0.png)

### 步骤 2
在我们的示例中，返回的数字是四。但是，多次输入print函数，它将显示给定数字集合（零到五）中的不同整数值。总体效果虽然是伪随机，但对于普通程序员在代码中使用来说已经足够。

![](img/140ffc487d82ceeb0aea36a604da7885_71_1.png)

### 步骤 3
对于更大的数字集合，包括浮点数值，你可以使用乘号来扩展范围：

```python
import random
print(random.random() * 100)
```

这将显示0到100之间的浮点数，小数点后大约十五位。

![](img/140ffc487d82ceeb0aea36a604da7885_71_2.png)

### 步骤 4
然而，random模块不仅用于数字。你可以用它从列表中随机选择一个条目，列表可以包含任何内容：

```python
import random
random.choice(["Conan", "Valeria", "Belit"])
```

这将随机显示我们冒险者中的一个名字，这是文本冒险游戏的一个绝佳补充。

![](img/140ffc487d82ceeb0aea36a604da7885_71_3.png)

### 步骤 5
你可以通过变量稍微扩展之前的示例。例如：

```python
import random
lst=["David", 44, "BDM Publications", 3245.23,
"Pi", True, 3.14, "Python"]
rdn=random.choice(lst)
print(rdn)
```

![](img/140ffc487d82ceeb0aea36a604da7885_71_4.png)

### 步骤 6
有趣的是，你还可以使用一个函数，为方程式增添更多随机性：

```python
random.shuffle(List)
print(List)
```

这样，你可以在从列表中显示随机项目之前不断打乱列表。

![](img/140ffc487d82ceeb0aea36a604da7885_72_0.png)

### 步骤 9
让我们使用一段示例代码，它会抛掷一万次虚拟硬币，并统计正面和反面各出现多少次：

```python
import random
output={"Heads":0, "Tails":0}
coinList=output.keys()
for i in range(10000):
    output[random.choice(coinList)]+=1
print("Heads:", output["Heads"])
print("Tails:", output["Tails"])
```

![](img/140ffc487d82ceeb0aea36a604da7885_72_1.png)

### 步骤 7
使用shuffle，你可以创建一个完全随机的数字列表。例如，在给定范围内：

```python
import random
List=[i for i in range(20)]
random.shuffle(List)
print(List)
```

不断打乱列表，你每次都可以从0到20中得到不同的项目选择。

![](img/140ffc487d82ceeb0aea36a604da7885_72_2.png)

### 步骤 10
这是一段有趣的代码。使用包含466千个单词的文本文件，你可以从文件中提取用户指定数量的单词（文本文件位于：www.github.com/dpw/english-words）：

```python
import random
print(">>>Random Word Finder<<<<<<<<<<<<<<<<<<<")
print("Anything using a 466K English word text file I can pick any words at random.\n")
ws=int(input("How many words shall I choose?\n"))
with open("/home/pi/Downloads/words.txt", "rt") as f:
    words = f.readlines()
words = [w.strip() for w in words]
print("-----------------------")
for w in random.sample(words, ws):
    print(w)
print("-----------------------")
```

![](img/140ffc487d82ceeb0aea36a604da7885_72_3.png)

### 步骤 8
你还可以使用start, stop, step循环，以步长从给定范围中选择随机数字：

```python
import random
for i in range(10):
    print(random.randrange(0, 200, 7))
```

结果会有所不同，但你大致了解它的工作原理。

![](img/140ffc487d82ceeb0aea36a604da7885_72_4.png)

## Tkinter模块

从命令行甚至Shell运行代码完全没问题，但Python的功能远不止于此。Tkinter模块使程序员能够设置图形用户界面与用户交互，而且它出人意料地强大。

## 图形用户界面入门

Tkinter易于使用，但你可以用它做更多事情。让我们先看看它的工作原理，并编写一些代码。很快你就会发现这个模块有多么强大。

### 步骤 1
Tkinter通常内置于Python 3中。但是，当你输入：Import tkinter时它可用；然后你需要从命令提示符 pip install tkinter。我们可以开始以不同于之前的方式编写代码，以节省输入并导入所有内容：

```python
import tkinter as tk
from tkinter import *
```

![](img/140ffc487d82ceeb0aea36a604da7885_73_0.png)

### 步骤 2
不建议使用星号从模块导入所有内容，但通常不会造成任何危害。让我们从创建一个基本GUI窗口开始，输入：

```python
win = Tk()
```

这将创建一个小型的基本窗口。此时除了点击角落的X关闭窗口外，别无他事。

![](img/140ffc487d82ceeb0aea36a604da7885_73_2.png)

### 步骤 3
理想的方法是在代码中添加mainloop()来控制Tkinter事件循环，但我们很快就会讲到这一点。你刚刚创建了一个Tkinter小部件，还有几个我们可以尝试：

```python
btn=Button()
btn.pack()
btn["text"]="Hello everyone!"
```

第一行关注新创建的窗口。点击回到Shell并专注于其他行。

![](img/140ffc487d82ceeb0aea36a604da7885_73_1.png)

### 步骤 4
你可以将上述内容合并到一个新文件中：

```python
from tkinter import *
import tkinter as tk
btn=Button()
btn.pack()
btn["text"]="Hello everyone!"
```

然后添加一些按钮交互：

```python
def click():
    print("You just clicked me!")
btn["command"]=click
```

![](img/140ffc487d82ceeb0aea36a604da7885_73_3.png)

### 步骤 5
保存并执行步骤4中的代码，将出现一个显示“Hello everyone！”的点击窗口。如果你刚刚点击了everyone!按钮，Shell将输出文本。你刚刚点击了我！这很简单，但展示了几行代码可以实现什么。

![](img/140ffc487d82ceeb0aea36a604da7885_74_0.png)

### 步骤 6
你还可以在支持的格式中同时显示文本和图像。所以在使用代码之前，先找到一张图像并将其转换。以下是使用BDM Publishing徽标的示例：

```python
from tkinter import *
root = Tk()
root.title("BDM Publications")
logo = PhotoImage(file="/home/pi/Downloads/BDM_Logo.gif")
w1 = Label(root, image=logo).pack(side="right")
content = """From its humble beginnings in 2004, the BDM brand quickly grew from a single publication produced by a team of just two to one of the biggest names in global bookazine publishing, delivering two simple reasons for its success and commitment. Wherever the best product exists, every volume of BDM Publications has grown with a portfolio of over 250 publications delivered by our international staff, the foundation that it has been built upon remains the same, which is why we believe BDM isn't just the first choice it's the only choice for the smart consumer."""
w2 = Label(root, justify=LEFT, padx=10, text=content).pack(side="left")
root.mainloop()
```

### 步骤 7
前面的代码相当冗长，主要是因为content变量包含了公司网站BDM关于页面的一部分。你显然可以更改content、根标题和图像以满足你的需求。

![](img/140ffc487d82ceeb0aea36a604da7885_74_1.png)

### 步骤 8
你也可以创建单选按钮。试试：

```python
from tkinter import *
root = Tk()
root.title("Options")
v = IntVar()
Label(root, text="""Choose a preferred language:""", justify = LEFT, padx = 20).pack()
Radiobutton(root, text="Python", padx = 20, variable=v, value=1).pack(anchor=W)
Radiobutton(root, text="Perl", padx = 20, variable=v, value=2).pack(anchor=W)
mainloop()
```

### 步骤 9
你也可以创建复选框，带有按钮并输出到Shell：

```python
from tkinter import *
root = Tk()
root.title("Adventure Game")

def var_states():
    print("Warrior: %d\nMage: %d" % (var1.get(), var2.get()))

Label(root, text="""\n>>>>>>>>>Your adventure role<<<<<<<<<""").grid(row=0, sticky=N)
var1 = IntVar()
Checkbutton(root, text="Warrior", variable=var1).grid(row=1, sticky=W)
var2 = IntVar()
Checkbutton(root, text="Mage", variable=var2).grid(row=2, sticky=W)
Button(root, text="Quit", command=root.destroy).grid(row=3, sticky=W, pady=4)
Button(root, text="Show", command=var_states).grid(row=3, sticky=E, pady=4)
mainloop()
```

### 步骤 10
步骤9中的代码将一些新的几何元素引入了Tkinter。请注意sticky=N, E和W参数。这些参数描述了复选框和按钮的位置（北、东、南、西）。row参数将它们放在不同的行上。试着玩一玩，看看你会得到什么。

![](img/140ffc487d82ceeb0aea36a604da7885_74_2.png)





## Pygame 模块

我们已经简要了解过 Pygame 模块，但它还有很多内容需要探索。Pygame 的开发旨在帮助 Python 程序员创建基于图形或文本的游戏。

### PYGAMING

Pygame 不是 Python 的内置模块，但使用 Raspberry Pi 的用户已经预装了它。其他人需要使用：pip install pygame 从命令提示符安装。

### STEP 1

当然，在能够使用 Pygame 模块之前，你需要先将其加载到内存中。Pygame 要求用户在使用任何函数之前先对其进行初始化：

```python
import pygame
pygame.init()
```

![](img/140ffc487d82ceeb0aea36a604da7885_75_0.png)

### STEP 2

让我们创建一个简单的游戏就绪窗口，并为其设置标题。

```python
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
```

你可以看到，输入第一行后，需要点击回 IDE Shell 以继续输入代码；此外，你可以将窗口标题更改为任何你喜欢的内容。

![](img/140ffc487d82ceeb0aea36a604da7885_75_1.png)

### STEP 3

遗憾的是，除非关闭 Python IDE Shell，否则无法关闭新创建的 Pygame 窗口，这并不太方便。请打开编辑器（新建 > 文件）并创建一个 True/false 循环：

```python
import pygame
from pygame.locals import *
pygame.init()
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
running=True
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
pygame.quit()
```

![](img/140ffc487d82ceeb0aea36a604da7885_75_2.png)

### STEP 4

如果 Pygame 窗口仍然无法正常关闭，那只是 IDE（由 Tkinter 编写）与 Pygame 模块之间的差异。如果通过命令行运行代码，它可以完美关闭。

![](img/140ffc487d82ceeb0aea36a604da7885_76_0.png)

### STEP 5

现在你将对代码进行一些调整，在 while 循环中运行主 Pygame 窗口会更整洁；为此，我们需要为 pygame 设置一些参数：

```python
import pygame
pygame.init()
running=True
while running:
 gamewindow=pygame.display.set_mode((800,600))
 pygame.display.set_caption("Adventure Game")
 black=(0,0,0)
 white=(255,255,255)
 img=pygame.image.load("/home/pi/Downloads/sprite1.png")
def sprite(x,y):
 gamewindow.blit(img, (x,y))
x=(800*0.45)
y=(600*0.8)
gamewindow.fill(white)
sprite(x,y)
pygame.display.update()
for event in pygame.event.get():
 if event.type==pygame.QUIT:
 running=False
```

![](img/140ffc487d82ceeb0aea36a604da7885_76_1.png)

### STEP 6

让我们快速浏览一下代码更改。我们定义了黑色和白色两种颜色及其各自的 RGB 颜色值。接下来我们加载了

```python
import pygame
from pygame.locals import *
pygame.init()
running=True
while running:
 gamewindow=pygame.display.set_mode((800,600))
 pygame.display.set_caption("Adventure Game")
 black=(0,0,0)
 white=(255,255,255)
 img=pygame.image.load("/home/pi/Downloads/sprite1.png")
def sprite(x,y):
 gamewindow.blit(img, (x,y))
```

名为 sprite1.png 的下载图像并将其分配给变量 img，同时定义了 sprite 函数，Blit 函数将允许我们最终移动图像。

```python
x=(800*0.45)
y=(600*0.8)
gamewindow.fill(white)
sprite(x,y)
pygame.display.update()
for event in pygame.event.get():
 if event.type==QUIT:
 running=False
 pygame.quit()
```

### STEP 7

现在我们可以再次调整代码，这次在 while 循环中包含移动选项，并添加在屏幕上移动精灵所需的变量：

```python
import pygame
from pygame.locals import *
pygame.init()
running=True
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")
def sprite(x,y):
    gamewindow.blit(img,(x,y))
x=(800*0.45)
y=(600*0.8)
xchange=0
imgspeed=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
            if event.type==pygame.KEYUP:
                if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                    xchange=0
        x += xchange
        gamewindow.fill(white)
        sprite(x,y)
        pygame.display.update()
pygame.quit()
```

![](img/140ffc487d82ceeb0aea36a604da7885_77_0.png)

### STEP 8

复制代码，使用键盘上的左右箭头键，你可以将精灵移动到屏幕底部。现在，你看起来正在制作一款经典的街机 2D 横向卷轴游戏。

```python
import pygame
from pygame.locals import *
pygame.init()
running=True
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")
def sprite(x,y):
    gamewindow.blit(img,(x,y))
x=(800*0.45)
y=(600*0.8)
xchange=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
            if event.type==pygame.KEYUP:
                if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                    xchange=0
        x += xchange
        gamewindow.fill(white)
        sprite(x,y)
        pygame.display.update()
pygame.quit()
```

### STEP 9

现在你可以实现一些添加并利用 subprocess 模块，其中一个函数允许我们从另一个 Python 脚本中启动第二个 Python 脚本；我们将创建一个名为 pygamext.py 的新文件。

```python
import pygame
import time
import subprocess
pygame.init()
screen = pygame.display.set_mode((800, 250))
clock = pygame.time.Clock()
font = pygame.font.Font(None, 25)
pygame.time.set_timer(pygame.USEREVENT, 200)
def text_generator(text):
    tmp = ''
    for letter in text:
        tmp += letter
        if letter == ' ':
            yield tmp
class DynamicText(object):
    def __init__(self, font, text, pos, autorest=False):
        self.done = False
        self.font = font
        self.text = text
        self.gen = text_generator(self.text)
        self.autoreset = autorest
        self.update()
    def reset(self):
        self.gen = text_generator(self.text)
        self.done = False
        self.update()
    def update(self):
        if not self.done:
            try:
                self.rendered = self.font.render(next(self.gen), True, (0, 128, 0))
            except StopIteration:
                self.done = True
                self.sleep(10)
    def draw(self, screen):
        screen.blit(self.rendered, self.pos)
text="A long time ago, a barbarian strode from the frozen north. Sword in hand..."
message = DynamicText(font, text, (65, 120), autorest=True)
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT: break
        if event.type == pygame.USEREVENT: message.update()
    else:
        screen.fill(pygame.color.Color('black'))
        message.draw(screen)
        pygame.display.flip()
        clock.tick(60)
        continue
        break
pygame.quit()
```

![](img/140ffc487d82ceeb0aea36a604da7885_78_0.png)

### STEP 10

运行此代码时，将显示一个又长又窄的 Pygame 窗口，介绍文字将向右滚动。暂停十秒后，它将启动主游戏 Python 脚本，你可以在其中移动战士精灵。总体效果相当不错，但总有改进的空间。

![](img/140ffc487d82ceeb0aea36a604da7885_78_1.png)





## 创建你自己的模块

大型程序如果拆分成更小的部分，并将需要的部分作为模块导入，会更容易管理。学习构建自己的模块也能让你更容易理解它们的工作原理。

## 构建模块

模块是包含代码的 Python 文件，使用 .py 扩展名保存。然后使用熟悉的 import 命令将其导入 Python。

### 步骤 1

让我们先创建一组基本数学函数。将数字乘以二、三，创建平方或将数字提升到指数（幂）。在 IDLE 中创建新文件并输入：

```python
def times2(x):
    return x * 2

def timesthree(x):
    return x * 3

def square(x):
    return x * x

def power(x,y):
    return x ** y
```

![](img/140ffc487d82ceeb0aea36a604da7885_79_0.png)

### 步骤 2

在上述代码下方，输入用于调用代码的函数：

```python
print(times2(2))
print(timesthree(3))
print(square(4))
print(power(5,3))
```

将程序另存为 basic_math.py 并执行以获取结果。

![](img/140ffc487d82ceeb0aea36a604da7885_79_1.png)

### 步骤 3

现在你要将函数定义从程序中移出到单独的文件。选中函数定义并选择 编辑 > 剪切。选择 文件 > 新建文件，并在新窗口中选择 编辑 > 粘贴。你现在有两个独立的文件，一个包含函数定义，另一个包含函数调用。

![](img/140ffc487d82ceeb0aea36a604da7885_79_2.png)

### 步骤 4

如果你现在尝试运行并执行不再定义的 basic_math.py 代码，将显示错误 'NameError: name 'times2' is not defined'。这是因为代码不再能访问函数定义。

![](img/140ffc487d82ceeb0aea36a604da7885_79_3.png)

### 步骤 5

返回包含函数定义的窗口，并单击 文件 > 另存为。将此文件命名为 minimath.py 并保存在与原始 basic_math.py 程序相同的位置。现在关闭 minimath.py 窗口，使 basic_math.py 窗口保持打开。

![](img/140ffc487d82ceeb0aea36a604da7885_79_4.png)

### 步骤 6

返回 basic_math.py 窗口：在代码顶部输入：

```python
from minimath import *
```

这将把函数定义作为模块导入。按 F5 保存并执行程序以查看效果。

![](img/140ffc487d82ceeb0aea36a604da7885_80_0.png)

### 步骤 7

现在你可以进一步使用代码来使程序更高级，充分利用新创建的模块。包含一些用户交互。首先创建一个用户可选择的基本菜单：

```python
print("Select operation.\n")
print("1. Times by two")
print("2. Times by Three")
print("3. Square")
print("4. Power of")

choice = input("\nEnter choice (1/2/3/4):")
```

![](img/140ffc487d82ceeb0aea36a604da7885_80_1.png)

### 步骤 8

现在我们可以添加用户输入来获取代码将处理的数字：

```python
num1 = int(input("\nEnter number: "))
```

这将把用户输入的数字保存为变量 num1。

![](img/140ffc487d82ceeb0aea36a604da7885_80_2.png)

### 步骤 9

最后，你现在可以创建一系列 if 语句来确定对数字执行什么操作，并利用新创建的函数定义：

```python
if choice == '1':
    print(times2(num1))
elif choice == '2':
    print(timesthree(num1))
elif choice == '3':
    print(square(num1))
elif choice == '4':
    num2 = int(input("Enter second number: "))
    print(power(num1, num2))
else:
    print("Invalid input")
```

![](img/140ffc487d82ceeb0aea36a604da7885_80_3.png)

### 步骤 10

请注意，对于最后可用的选项（即“幂次”选项），我们添加了第二个变量 num2。这会将第二个数字传递给名为 power 的函数定义。保存并执行程序以查看效果。

![](img/140ffc487d82ceeb0aea36a604da7885_80_4.png)

## 向 C++ 说你好

![](img/140ffc487d82ceeb0aea36a604da7885_81_0.png)

C++ 是一种高级编程语言，应用于众多技术领域。从你喜爱的移动应用、主机和 PC 游戏到整个操作系统，所有这些都是使用 C++ 以及一系列软件开发工具包和自定义库开发的。
C++ 是你日常使用的大多数事物背后的驱动力，因此它是一种复杂且异常强大、值得掌握的语言。在本节中，我们将探讨如何在计算机上安装 C++ IDE 和编译器。

- 84 为什么选择 C++？
- 86 所需设备
- 88 在 Windows 上设置 C++
- 90 在 Mac 上设置 C++
- 92 在 Linux 上设置 C++
- 94 其他可安装的 C++ IDE

## 为什么选择 C++？

C++ 是当今最流行的编程语言之一。最初名为 C with Classes，该语言于 1983 年更名为 C++。它是原始 C 语言的扩展，是一种通用面向对象（OOP）环境。

### C++ 无处不在

由于该语言可能非常复杂，且功能强大、性能出色，C++ 常用于开发游戏、程序、设备驱动程序甚至整个操作系统。

溯源至 1973 年，即家用计算黄金时代的开端，C++（或者更确切地说是 C with Classes）是丹麦计算机科学家 Bjarne Stroustrup 在撰写博士论文期间的心血。Stroustrup 的计划是进一步完善原始 C 语言，该语言自七十年代初以来广泛使用。

C++ 在 80 年代的开发者中证明很受欢迎，因为它是一个更容易上手的环境，更重要的是，它与原始 C 语言有 99% 的兼容性。这意味着它可以超越主流计算实验室，被那些无法使用大型机和大型计算数据中心的普通人所使用。

C++ 在数字世界中的影响力巨大。许多程序、应用程序、游戏甚至操作系统都是使用 C++ 编写的。例如，Adobe 的所有主要应用程序，如 Photoshop、InDesign 等，都是使用 C++ 开发的。你会发现你用来上网的浏览器是用 C++ 编写的，Windows 10、Microsoft Office 以及 Google 搜索引擎的后端也是如此。Apple 的 macOS 大部分是用 C++ 编写的（并混合了一些

![](img/140ffc487d82ceeb0aea36a604da7885_84_0.png)

Microsoft 的 Visual Studio 是学习 C++ 的一个很棒的免费环境。

其他语言，具体取决于功能）以及 NASA、SpaceX 甚至 CERN 等机构都使用 C++ 进行各种应用程序、程序、控制以及无数其他计算任务。

> C++ 代码比 Python 代码快得多。

```cpp
#include <iostream>
using namespace std;
void main()
{
    char ch;
    cout<<"Enter a character to check it is vowel or not";
    cin>>ch;
    switch(ch)
    {
    case 'a': case 'A':
    cout<<ch<<" is a Vowel";
    break;
    case 'e': case 'E':
    cout<<ch<<" is a Vowel";
    break;
    case 'i': case 'I':
    cout<<ch<<" is a Vowel";
    break;
    case 'o': case 'O':
    cout<<ch<<" is a Vowel";
    break;
    case 'u': case 'U':
    cout<<ch<<" is a Vowel";
    break;
```

C++ 也极其高效，在各方面表现良好，并且是对核心 C 语言更容易的补充。与其他语言（如 Python、BASIC 等）相比，这种更高的性能使其成为现代计算的理想开发环境，因此上述公司广泛使用它。

虽然 Python 是学习的绝佳编程语言，但 C++ 让开发者进入更广阔的编程世界。通过掌握 C++，你可能会发现自己正在为 Microsoft、Apple 等公司开发代码。通常，C++ 开发者的薪资高于使用某些其他语言的程序员，并且由于其多功能性，C++ 编程语言被 IT 公司广泛使用，无需重新学习任何特定内容。

不过，Python 是入门更容易的语言。如果你完全是编程新手，我们建议你从 Python 开始，花些时间掌握编程结构以及通过编程解决问题的许多方法和途径。一旦你能轻松启动计算机，甚至一只手绑在背后也能写出 Python 程序，那么再转向 C++。当然，如果你觉得自己有能力，也可以直接跳入 C++，大胆尝试。

使用 C++ 和使用 Python 一样容易，你只需要一套合适的工具来与计算机进行 C++ 通信，就可以开始你的旅程。C++ IDE 是免费的，即使是微软功能强大的 Visual Studio 也可以免费下载和使用。你可以从任何操作系统开始使用 C++，无论是 macOS、Linux、Windows 甚至移动平台。

就像 Python 一样，回答为什么选择 C++ 的问题是因为它快速、高效，并且是你经常使用的大多数应用程序的开发语言。它是前沿技术，是一门值得掌握的绝佳语言。

![](img/140ffc487d82ceeb0aea36a604da7885_84_1.png)

确实，你正在使用的操作系统是用 C++ 编写的。

![](img/140ffc487d82ceeb0aea36a604da7885_84_2.png)





## 所需设备

你不需要投入大量资金来学习 C++，也不需要拥有一整个计算机实验室。只要你有一台比较现代的计算机，其他一切都可以免费获得。

## C++ 设置

大多数，如果不是全部，操作系统的代码中都包含 C++，因此无论你目前使用什么操作系统，都可以学习 C++ 编程。

![](img/140ffc487d82ceeb0aea36a604da7885_85_0.png)

- **计算机**: 除非你喜欢在纸上手写 C++ 代码（许多老程序员过去常这样做），否则计算机是必不可少的组件。PC 用户可以使用任何最近的 Linux 发行版或 Windows 操作系统，Mac 用户使用最新的 macOS。

![](img/140ffc487d82ceeb0aea36a604da7885_85_1.png)

- **集成开发环境 (IDE)**: 与 Python 一样，IDE 用于输入和执行 C++ 代码。许多 IDE 附带扩展和插件，帮助其更好地工作，或增加额外功能。通常，IDE 会根据所使用的核心操作系统提供增强功能，例如针对 Windows 10 进行增强。

- **编译器**: 编译器是将 C++ 语言转换为二进制的程序，以便计算机能够理解。虽然有些 IDE 自带编译器，但有些没有。Code::Blocks 是我们最喜欢的 IDE，它作为软件包的一部分附带 C++ 编译器。稍后将详细介绍。

![](img/140ffc487d82ceeb0aea36a604da7885_85_2.png)

- **文本编辑器**: 有些程序员更喜欢使用文本编辑器来组装 C++ 代码，然后再通过编译器运行。基本上，你可以使用任何文本编辑器编写代码，只需将其保存为 .cpp 扩展名。不过，Notepad++ 是目前最好的代码文本编辑器之一。

- **互联网访问**: 虽然完全可以在未连接互联网的计算机上学习编程，但这极其困难。你需要安装相关软件、保持其更新、安装任何额外组件或扩展，并在编程时寻求帮助。所有这些都需要互联网访问。

![](img/140ffc487d82ceeb0aea36a604da7885_85_3.png)

- **时间和耐心**: 是的，与 Python 一样，你需要花大量时间学习如何使用 C++ 编程。不幸的是，除非你是天才，否则这不会一夜之间，甚至一周内就完成。一名优秀的 C++ 程序员花了多年时间磨练自己的技艺，所以要有耐心，从小处着手，不断学习。

## 操作系统特定需求

C++ 可在任何操作系统上运行，但将所有必要组件集合在一起对新手来说可能令人困惑。以下是 C++ 的一些操作系统特定信息。

### Linux

Linux 用户很幸运，因为他们的操作系统已经自带编译器和文本编辑器。任何文本编辑器都允许你输入 C++ 代码，保存为 .cpp 扩展名后，使用 g++ 进行编译。

![](img/140ffc487d82ceeb0aea36a604da7885_86_0.png)

### Windows

我们之前提到过，一个好的 IDE 是微软的 Visual Studio。然而，更好的 IDE 和编译器是 Code::Blocks，它会定期更新，每年发布两次新版本。否则，Windows 用户可以在 Notepad++ 中输入代码，然后使用 Code::Blocks 所用的 MinGW 进行编译。

![](img/140ffc487d82ceeb0aea36a604da7885_86_1.png)

### 树莓派

树莓派的操作系统是 Raspbian，基于 Linux。因此，你可以使用文本编辑器编写代码，然后像在任何其他 Linux 发行版中一样使用 g++ 进行编译。

![](img/140ffc487d82ceeb0aea36a604da7885_86_2.png)

### Mac

Mac 用户需要下载并安装 Xcode 才能原生编译 C++ 代码。macOS 的其他选项包括 Netbeans、Eclipse 或 Code::Blocks。注意：最新的 Code::Blocks 不适用于 Mac，因为缺乏 Mac 开发者。

![](img/140ffc487d82ceeb0aea36a604da7885_86_3.png)

## 在 Windows 上设置 C++

在 Windows 上进行 C++ 编程时，用户有很多选择。有许多 IDE 和编译器可用，包括来自微软的 Visual Studio。然而，在我们看来，初学者最好的 C++ IDE 是 Code::Blocks。

### Code::Blocks

Code::Blocks 是一个免费的 C++、C 和 Fortran IDE，功能丰富，可通过插件轻松扩展。它易于使用，自带编译器，并拥有活跃的社区支持。

### 步骤 1

首先访问 Code::Blocks 下载网站，网址为 www.codeblocks.org/downloads。从此处，点击‘下载二进制发行版’链接，即可进入适用于 Windows 的最新可下载版本。

![](img/140ffc487d82ceeb0aea36a604da7885_87_0.png)

### 步骤 2

你可以看到有几个 Windows 版本可供下载。你想要下载的版本在当前版本号末尾带有‘mingw-setup.exe’。撰写本文时，这是 codeblocks-17.12mingw-setup.exe。区别在于，mingw 设置版本包含来自 TDM-GCC（一个编译器套件）的 C++ 编译器和调试器。

![](img/140ffc487d82ceeb0aea36a604da7885_87_2.png)

### 步骤 3

找到文件后，点击行末的 Sourceforge.net 链接，将出现下载通知窗口；点击‘保存文件’开始下载并将可执行文件保存到你的 PC。找到下载的 Code::Blocks 安装程序并双击启动。按照屏幕上的说明开始安装。

![](img/140ffc487d82ceeb0aea36a604da7885_87_1.png)

### 步骤 4

一旦你同意许可条款，有一个较小安装的选项，会省略一些组件，但我们建议你默认选择完整选项。

![](img/140ffc487d82ceeb0aea36a604da7885_87_3.png)

### 步骤 5

接下来为 Code::Blocks 套件选择安装位置，除非你有特殊要求，否则默认位置通常就足够了。当你点击‘下一步’时，安装开始；安装完成后，会弹出通知询问你是否现在启动 Code::Blocks，点击‘是’。

![](img/140ffc487d82ceeb0aea36a604da7885_88_0.png)

### 步骤 6

Code::Blocks 第一次加载时，会自动检测你系统上可能已安装的任何 C++ 编译器。如果你没有，请点击第一个检测到的选项 GNU GCC Compiler，并点击默认按钮将其设置为系统的 C++ 编译器。准备好继续时点击‘确定’。

![](img/140ffc487d82ceeb0aea36a604da7885_88_2.png)

### 步骤 7

程序启动时会出现另一条消息，默认应用程序通知你 Code::Blocks 目前不是 C++ 文件的默认应用程序。你有几个选择：保持现状以允许 Code::Blocks 关联所有 C++ 文件类型。同样，我们建议你选择最后一个选项，将 Code::Blocks 与每种受支持的文件类型关联。

![](img/140ffc487d82ceeb0aea36a604da7885_88_4.png)

### 步骤 8

在开始使用 Code::Blocks 之前，值得了解一下编译器。首先，编译器是一个独立的程序，它读取你的 C++ 代码并将其与最新的可接受编程标准进行检查；这就是为什么你需要最新可用的编译器。目前这是 C++ 17，C++ 20 正在进行中。

![](img/140ffc487d82ceeb0aea36a604da7885_88_1.png)

### 步骤 9

基本上，计算机只能处理和理解二进制编程，即 0 和 1，或者机器语言。例如，直接输出对人类来说无效。例如，在 C++ 中将‘Hello World’输出到屏幕上，在 ASCII 中将显示为：

![](img/140ffc487d82ceeb0aea36a604da7885_88_3.png)

### 步骤 10

因此，编译器将你写的内容转换为机器语言。要执行 C++ 代码，IDE 会‘构建’代码，检查错误，然后将其传递给编译器以检查标准化并将其转换为计算机可执行的 0 和 1。当你停下来思考时，这真是相当巧妙的东西。

![](img/140ffc487d82ceeb0aea36a604da7885_88_5.png)

## 在 Mac 上设置 C++

要在 Mac 上开始 C++ 编码，你首先需要安装 Apple 的 Xcode。这是一个免费的全功能 IDE，旨在创建原生 Apple 应用。然而，你也可以相对轻松地使用它来创建 C++ 代码。

### Xcode

Apple 的 Xcode 主要设计用于用户使用 Swift 或 Objective-C 开发 macOS、iOS、tvOS 和 watchOS 应用程序，但你也可以将其用于 C++。

### 步骤 1

首先在 Mac 上打开 App Store，Apple 菜单 -> App Store。在搜索框中输入‘Xcode’。App Store 窗口中有许多建议，但你需要点击的是第一个选项 Xcode。

![](img/140ffc487d82ceeb0aea36a604da7885_89_0.png)

### 步骤 2

花点时间浏览应用程序的信息，包括兼容性，以确保你拥有正确版本的 macOS。Xcode 需要 macOS 10.12.6 或更高版本才能安装和运行。

![](img/140ffc487d82ceeb0aea36a604da7885_89_2.png)

### 步骤 3

准备就绪后，点击‘获取’按钮，它会变成‘安装 App’。输入你的 Apple ID，Xcode 开始下载和安装。这可能需要一些时间，具体取决于你的互联网连接速度。

![](img/140ffc487d82ceeb0aea36a604da7885_89_1.png)

### 步骤 4

安装完成后，点击‘打开’按钮启动 Xcode。点击‘同意’同意许可条款并输入密码以允许 Xcode 对系统进行更改。完成后，Xcode 开始安装其他组件。

![](img/140ffc487d82ceeb0aea36a604da7885_89_3.png)





### 步骤 5

现在所有内容都已安装完毕，包括附加组件，Xcode 将启动，显示版本号以及三个选项和你最近处理过的任何项目；不过，如果是全新安装，此处为空白。

![](img/140ffc487d82ceeb0aea36a604da7885_90_0.png)

### 步骤 6

首先单击“Create New Xcode Project”；这将打开一个模板窗口，供你选择要为其开发代码的平台。单击 macOS 选项卡，然后单击“Command Line Tool”选项。单击 Next 继续。

![](img/140ffc487d82ceeb0aea36a604da7885_90_2.png)

### 步骤 7

填写各个字段，但请确保从下拉列表中选择。填写完字段，并确认 C++ 为所选语言后，单击 Next 按钮继续。

![](img/140ffc487d82ceeb0aea36a604da7885_90_4.png)

### 步骤 8

下一步会询问你在哪里为未来的所有代码创建 Git 仓库。在 Mac 上选择一个位置，或选择网络位置，然后单击 Create 按钮。完成所有操作后，你就可以开始编码了。左侧窗格详细列出了你正在编写的 C++ 程序中使用的文件。在列表中单击 main.cpp 文件。

![](img/140ffc487d82ceeb0aea36a604da7885_90_1.png)

### 步骤 9

你可以看到，Xcode 已经为你自动完成了一个基本的 Hello World 程序。目前它可能看不太懂，但随着你不断深入，会发现更多内容，这只是 Xcode 在利用 Mac 上可用的资源。

![](img/140ffc487d82ceeb0aea36a604da7885_90_3.png)

### 步骤 10

当你想要运行代码时，单击 Product > Run。系统可能会要求你在此 Mac 上启用开发者模式。这是为了授权 Xcode 执行功能，而无需每次会话都输入密码。程序执行时，输出将显示在 Xcode 窗口底部。

![](img/140ffc487d82ceeb0aea36a604da7885_90_5.png)

## 在 Linux 上设置 C++

Linux 是一个很棒的 C++ 编程环境。大多数 Linux 发行版都预安装了基本组件，例如编译器，而且文本编辑器非常适合输入代码，包括颜色编码；还有大量额外软件可供你使用。

### Linux 简介

如果你不熟悉 Linux，我们建议你查看 BDM Publications 系列中的一本 Linux 书籍。如果你有树莓派，下面使用的命令同样适用，本示例中我们使用的是 Linux Mint。

### 步骤 1

第一步是确保 Linux 已准备好运行你的 C++ 代码，因此请检查系统和软件是否为最新版本。打开终端并输入：sudo apt-get update && sudo apt-get upgrade。然后按 Return 键并输入密码。这些命令会更新整个系统以及任何已安装的软件。

![](img/140ffc487d82ceeb0aea36a604da7885_91_0.png)

### 步骤 2

大多数 Linux 发行版都预安装了开始 C++ 编码所需的所有必要组件；不过，检查一下是否齐全总是值得的。仍在终端中，输入：sudo apt-get install build-essential 并按 Return 键。如果你拥有正确的组件，则不会安装任何内容；如果缺少某些组件，则该命令会安装它们。

![](img/140ffc487d82ceeb0aea36a604da7885_91_2.png)

### 步骤 3

惊人的是，就这样。一切已准备就绪，你可以开始编码了。以下是如何让你的第一个 C++ 程序运行起来。在 Linux Mint 中，主要的文本编辑器是 Xed，你可以通过单击菜单并在搜索栏中输入 Xed 来启动它。单击右侧窗格中的“文本编辑器”按钮将其打开。

![](img/140ffc487d82ceeb0aea36a604da7885_91_1.png)

### 步骤 4

在 Xed 或你可能使用的任何其他文本编辑器中，输入构成你的 C++ Hello World 程序的代码行。它与 Mac 生成的略有不同：

```
#include <iostream>
int main()
{
	//My first C++ program
	std::cout << "Hello World!\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_91_3.png)

### 步骤 5

输入代码后，单击 File > Save As。将文件命名为 helloworld.cpp（只要扩展名为 .cpp，名称可以是任意名称）。单击 Save 继续。

![](img/140ffc487d82ceeb0aea36a604da7885_92_0.png)

### 步骤 6

首先要注意的是，Xed 已自动将其识别为 C++ 文件，因为文件扩展名现已设置为 .cpp。代码中存在颜色编码，如果你打开文件管理器，还可以看到该文件的图标上带有 C++ 标记。

![](img/140ffc487d82ceeb0aea36a604da7885_92_2.png)

### 步骤 7

代码现已保存，再次进入终端。你需要导航到刚才保存的 C++ 文件所在的位置。我们的示例位于 Documents 文件夹中，因此可以通过输入：cd Documents 来导航到该位置。请记住，Linux 终端区分大小写，因此任何大写字母都必须正确输入。

![](img/140ffc487d82ceeb0aea36a604da7885_92_4.png)

### 步骤 8

在执行 C++ 文件之前，你需要使用 C++ 编译器。在 Linux 中，通常使用 g++，这是一个开源 C++ 编译器；由于你现在与 C++ 文件在同一文件夹中，请在终端中输入：g++ helloworld.cpp 并按 Return 键。

![](img/140ffc487d82ceeb0aea36a604da7885_92_1.png)

### 步骤 9

g++ 编译代码需要短暂时间，但只要代码中没有错误或失误，你就会返回到命令提示符。代码编译创建了一个新文件。如果在终端中输入：ls，你可以看到在 .cpp 文件旁边有一个 a.out。

![](img/140ffc487d82ceeb0aea36a604da7885_92_3.png)

### 步骤 10

a.out 文件是编译后的 C++ 代码。要运行它，屏幕上将出现“Hello World”字样。不过，a.out 并不十分友好。要在编译后为其命名其他名称，你可以使用以下命令重新编译：g++ helloworld.cpp -o helloworld。这将创建一个名为 helloworld 的输出文件，可以使用以下命令运行：./helloworld。

![](img/140ffc487d82ceeb0aea36a604da7885_92_5.png)

## 其他可安装的 C++ IDE

如果你想尝试处理 C++ 代码的不同方法，那么有很多选项可供你选择。Windows 是 C++ IDE 最普及的平台，但 Mac 和 Linux 用户也有很多选择。

## C++ 开发

以下是十个值得研究的优秀 C++ IDE。如果你愿意，可以安装其中一个或全部，但请找到最适合你的那个。

## ECLIPSE

Eclipse 是一款非常流行的 C++ IDE，提供出色、简洁的界面，易于使用，并适用于 Windows、Linux 和 Mac。访问 www.eclipse.org/downloads/ 下载最新版本。如果你遇到困难，请单击 Help 链接获取更多信息。

![](img/140ffc487d82ceeb0aea36a604da7885_93_0.png)

## CODELITE

CodeLite 是一款免费开源的 IDE，会定期更新，适用于 Windows、Linux 和 macOS。它轻量、简单且功能极其强大。你可以在 www.codelite.org/ 上了解更多信息，以及如何下载和安装它。

![](img/140ffc487d82ceeb0aea36a604da7885_93_1.png)

## GNAT

GNAT 编程工作室（GPS）是一款功能强大且直观的 IDE，支持测试、调试和代码分析。社区版免费，而专业版收费；不过，社区版适用于 Windows、Mac、Linux，甚至树莓派。你可以在 www.adacore.com/download 上找到它。

![](img/140ffc487d82ceeb0aea36a604da7885_93_2.png)

## NETBEANS

另一个流行的选择是 NetBeans。它功能丰富，使用起来令人愉悦。NetBeans IDE 包含基于项目的 C++ 模板，让你能够构建带有动态库和静态库的应用程序。在 www.netbeans.org/features/cpp/index.html 上了解更多信息。

![](img/140ffc487d82ceeb0aea36a604da7885_93_3.png)

## VISUAL STUDIO

Microsoft 的 Visual Studio 是一款庞大的 C++ IDE，可让你为 Windows、Android、iOS 和 Web 创建应用程序。社区版可免费下载和安装，但其他版本提供免费试用期。访问 www.visualstudio.com/ 了解它能为你做什么。

![](img/140ffc487d82ceeb0aea36a604da7885_94_0.png)

## ANJUTA

Anjuta DevStudio 是一款仅适用于 Linux 的 IDE，通常会出现在付费软件开发工作室中。它拥有 GUI 设计器、源代码编辑器、应用程序向导、交互式调试器等更多功能。访问 www.anjuta.org/ 了解更多信息。

![](img/140ffc487d82ceeb0aea36a604da7885_94_1.png)

## QT CREATOR

这个跨平台 IDE 旨在为桌面和移动环境创建 C++ 应用程序。它附带代码编辑器以及用于测试和调试的集成工具，还可部署到你选择的平台。它不是免费的，但有试用期，试用期过后需要购买：www.qt.io/qt-features-libraries-apis-tools-and-ide/

![](img/140ffc487d82ceeb0aea36a604da7885_94_2.png)

## MONODEVELOP

这款出色的 IDE 允许开发者为所有主要平台的桌面和 Web 应用程序编写 C++ 代码。它拥有高级文本编辑器、集成调试器和可配置的工作台，可帮助你编写代码。它适用于 Windows、Mac 和 Linux，可免费下载和使用。www.monodevelop.com/

![](img/140ffc487d82ceeb0aea36a604da7885_94_3.png)

## DEV C++

Bloodshed Dev C++，尽管名字五彩斑斓，是一款较旧的 IDE，仅适用于 Windows 系统。不过，许多用户称赞其简洁的界面和简单的编码和编译方式。虽然有一段时间没有多少更新了，但如果你想要一些不同的东西，它绝对值得考虑：www.bloodshed.net/devcpp.html。

![](img/140ffc487d82ceeb0aea36a604da7885_94_4.png)

## U++

Ultimate++ 是一款跨平台 C++ IDE，号称 C++ 使用高效。对于初学者来说，它是一个复杂的 IDE，但其复杂性背后隐藏着美感，足以让开发者激动不已。在 www.ultimatepp.org/index.html 上了解更多信息。

![](img/140ffc487d82ceeb0aea36a604da7885_94_5.png)





## C++ 基础

![](img/140ffc487d82ceeb0aea36a604da7885_95_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_96_0.png)

在本节中，你可以开始了解C++代码的结构以及如何编译和执行该代码。这些是C++的基础，教你诸如使用注释、变量、数据类型、字符串以及如何使用C++数学等基础知识。

这些是C++程序的构建块。有了它们，你可以编写自己的代码，向屏幕输出内容，并存储和检索数据。

| 页码 | 主题 |
| --- | --- |
| 98 | 你的第一个C++程序 |
| 100 | C++程序的结构 |
| 102 | 编译和执行 |
| 104 | 使用注释 |
| 106 | 变量 |
| 108 | 数据类型 |
| 110 | 字符串 |
| 112 | C++数学 |

## 你的第一个C++程序

你之前可能跟随过Mac和Linux的示例，但从现在起，你将完全在Windows和Code::Blocks中工作。让我们从编写你的第一个C++程序开始，迈入更广阔编程世界的第一小步。

### HELLO, WORLD!

在编程中，第一段输入的代码向屏幕输出'Hello, World!'一词是传统。有趣的是，这可以追溯到1968年，使用一种名为BCPL的语言。

### 步骤 1

如前所述，在C++书的其余部分中，我们将使用Windows 10和Code::Blocks的最新版本。首先启动Code::Blocks。打开后，单击文件 > 新建 > 空文件，或在键盘上按Ctrl+Shift+N。

![](img/140ffc487d82ceeb0aea36a604da7885_97_0.png)

### 步骤 2

现在你可以看到一个空白屏幕，标签页标记为'Untitled1’，左上角窗口中有数字1。在Code::Blocks窗口中，首先单击主窗口，使光标位于数字1旁边，然后输入：

```
#include <iostream>
```

![](img/140ffc487d82ceeb0aea36a604da7885_97_2.png)

### 步骤 3

目前看起来不像什么，而且过后可能更难理解，但我们现在就来讲解。单击文件 > 另存为。在硬盘上创建或找到一个合适的位置，在文件名框中将其命名为helloworld.cpp。单击"另存为类型"框并选择C/C++文件。单击保存按钮。

![](img/140ffc487d82ceeb0aea36a604da7885_97_1.png)

### 步骤 4

你可以看到Code::Blocks现在已更改C++代码。这意味着代码可以从Code::Blocks存储库中自动选择。删除#include <iostream>行并重新输入它。你可以看到自动选择框出现了。

![](img/140ffc487d82ceeb0aea36a604da7885_97_3.png)

### 步骤 5

命令的自动选择非常方便，在第3行，然后输入：
int main()
注意：括号之间没有空格。

![](img/140ffc487d82ceeb0aea36a604da7885_98_0.png)

### 步骤 6

在int main()的下一行，输入一个花括号：
{
可以通过按住Shift并按英文英国键盘布局中P键右侧的键来完成。

![](img/140ffc487d82ceeb0aea36a604da7885_98_2.png)

### 步骤 7

注意，Code::Blocks已自动在下方创建行，连接这对括号，并带有轻微缩进。这是由于C++的结构，也是代码主体输入的位置。现在输入：
// My first C++ program

![](img/140ffc487d82ceeb0aea36a604da7885_98_4.png)

### 步骤 8

再次注意颜色编码的变化。在上一步行的末尾按Return，然后输入：
std::cout << "Hello, world!\n";

![](img/140ffc487d82ceeb0aea36a604da7885_98_1.png)

### 步骤 9

与之前一样，Code::Blocks在你输入代码时会自动完成引号，包括在你输入第一个引号时在末尾放置一个分号。不要忘记完成该行的元素，这是C++程序中最重要的部分之一，我们将在下一节告诉你原因。目前，将光标移动到右花括号处并按Return。

![](img/140ffc487d82ceeb0aea36a604da7885_98_3.png)

### 步骤 10

目前你只需要做这些。它可能分成小块。目前不要执行代码，因为你需要先了解C++程序的结构；然后你可以构建和运行代码。目前，单击保存，即单个软盘图标。

![](img/140ffc487d82ceeb0aea36a604da7885_98_5.png)

## C++程序的结构

C++有非常明确的结构和做事方式。漏掉任何东西，即使是小小的分号，你的整个程序都将无法编译和执行。许多专业程序员都曾因结构松散而吃过苦头。

### #INCLUDE <C++ 结构>

学习编程基础时，你开始理解程序的结构。命令可能因语言而异，但你将开始看到代码是如何工作的。

C++由丹麦学生Bjarne Stroustrup于1979年发明，作为其博士论文的一部分。最初C++被称为C with Classes，它为已流行的C编程语言添加了功能，同时通过新结构使其成为一个更高效的环境。

![](img/140ffc487d82ceeb0aea36a604da7885_99_0.png)

### #INCLUDE

C++程序的结构非常精确。每个C++代码都以一个指令开头：**#include <>**。该指令指示预处理器包含一段标准C++代码。例如：**#include <iostream>** 包含iostream头文件以支持输入/输出操作。

```
#include <iostream>
```

### INT MAIN()

**int main()** 启动一个名为main的函数的声明，该函数是一组代码语句。所有C++代码都从main函数开始，无论它实际上位于代码的哪个位置。

```
#include <iostream>
int main()
```

### 大括号

开花括号（花括号）是你以前可能没有遇到过的东西，尤其是如果你习惯使用Python。开花括号表示main函数的开始，并包含属于该函数的所有代码。

```
#include <iostream>
int main()
{
}
```

### 注释

以双斜杠开头的行是注释。这意味着它们不会在代码中执行，并被编译器忽略。注释旨在帮助你或查看你代码的另一位程序员解释正在发生的事情。有两种类型的注释：/* 覆盖多行注释，// 单行注释。

![](img/140ffc487d82ceeb0aea36a604da7885_100_0.png)

### <<

这里使用的两个尖括号是插入运算符。这意味着尖括号后面的任何内容都将被插入到std::cout语句中。在这里，它们是'Hello, world!'一词，当你编译和执行代码时，它们将显示在屏幕上。

![](img/140ffc487d82ceeb0aea36a604da7885_100_1.png)

### STD

虽然std代表完全不同的含义，但在C++中它表示Standard。它是C++标准命名空间的一部分，涵盖许多不同的语句和命令。你可以从代码中省略std::部分，但必须在开头使用using namespace std;进行声明，不能两者都用。例如：

```
#include <iostream>
using namespace std;
```

![](img/140ffc487d82ceeb0aea36a604da7885_100_2.png)

### 输出

接下来，"Hello, world!"部分是我们希望在执行代码时出现在屏幕上的内容。你可以输入任何喜欢的内容，只要它在引号内即可。不需要括号，但某些编译器坚持要求括号。\n 表示要插入一个新行。

![](img/140ffc487d82ceeb0aea36a604da7885_100_3.png)

### COUT

在此示例中，我们使用cout，它是标准命名空间的一部分，这就是它存在的原因，因为你要求C++从该特定命名空间使用它。Cout表示字符输出，它将某些内容显示或打印到屏幕上。如果我们省略std::cout，则必须如前所述在代码开头声明它。

![](img/140ffc487d82ceeb0aea36a604da7885_100_4.png)

### ; 和 }

最后你可以看到，函数代码块中的行（注释除外）以分号结尾。这标志着语句的结束，C++中的所有语句都必须在末尾有一个分号，否则编译器无法构建代码。最后一行有右花括号，以指示main函数的结束。

![](img/140ffc487d82ceeb0aea36a604da7885_100_5.png)




## 编译与执行

你已经创建了第一个 C++ 程序，并了解其结构背后的基础知识。现在让我们实际开始操作，编译并执行（或如果你愿意，运行）该程序，看看它的效果。

### 来自 C++ 的问候

在 Code::Blocks 中编译和执行 C++ 代码非常简单；只需点击一个图标并查看结果即可。具体操作如下。

### 步骤 1

打开 Code::Blocks。如果你还没有打开并创建。确保没有可见错误，例如 std::cout 行末尾缺少分号。

![](img/140ffc487d82ceeb0aea36a604da7885_101_0.png)

### 步骤 2

如果你的代码与我们的截图中的类似，那么请查看屏幕顶部的菜单栏。在最顶层菜单的 Fortran 条目下，你可以看到一组图标：一个黄色齿轮、绿色播放按钮以及齿轮/播放按钮组合。这些分别是 Build、Run 和 Build and Run 功能。

![](img/140ffc487d82ceeb0aea36a604da7885_101_2.png)

### 步骤 3

首先点击 Build 图标，即黄色齿轮。此时，你的代码已通过 Code::Blocks 编译器并检查是否有任何错误。你可以通过查看底部窗格来查看 Build 的结果。任何关于代码质量的消息都会显示在这里。

![](img/140ffc487d82ceeb0aea36a604da7885_101_1.png)

### 步骤 4

现在点击 Run 图标，即绿色播放按钮。屏幕上会出现一个命令行框，显示文字：Hello world!，后跟执行代码所用的时间，并提示你按任意键继续。做得好，你刚刚编译并执行了第一个 C++ 程序。

![](img/140ffc487d82ceeb0aea36a604da7885_101_3.png)

### 步骤 5

在命令行框中按任意键会将其关闭，并返回到 Code::Blocks。让我们修改代码，使用 namespace std；

然后，删除 cout 行中的 std. 部分；如下所示：

```
cout << "Hello, world\n";
```

![](img/140ffc487d82ceeb0aea36a604da7885_102_0.png)

### 步骤 6

然而，为了将新更改应用到代码中，你需要重新编译、构建并再次运行它。不过这次，你可以直接点击 Build/Run 图标，即组合的黄色齿轮和绿色播放按钮。

![](img/140ffc487d82ceeb0aea36a604da7885_102_2.png)

### 步骤 7

正如我们在前面页面中提到的，如果你在代码开头已经声明了 using namespace std；，那么使用 using namespace std；时不需要 std::cout。我们本来可以直接点击 Build/Run 图标开始，但了解可用选项也是值得的。你还可以看到，通过构建和运行，文件已被保存。

![](img/140ffc487d82ceeb0aea36a604da7885_102_4.png)

### 步骤 8

在代码中故意制造一个错误。从 cout 行中删除分号，使其读取如下：

```
cout << "Hello, world\n";
```

![](img/140ffc487d82ceeb0aea36a604da7885_102_1.png)

### 步骤 9

现在再次点击 Build and Run 图标以将更改应用到代码。这次 Code::Blocks 由于你插入的错误而拒绝执行代码。在屏幕底部的 Log 窗格中，你会收到错误通知。在这种情况下：Expected ';' before } token，表示缺少分号。

![](img/140ffc487d82ceeb0aea36a604da7885_102_3.png)

### 步骤 10

替换分号，并在 cout 行下方向代码中输入一行新内容：

```
cout << "And greetings from C++\n";
```

\n 只是在输出文本的最后一行下方添加一行新行。构建并运行代码，以展示你的成果。

![](img/140ffc487d82ceeb0aea36a604da7885_102_5.png)

## 使用注释

虽然注释在构成游戏、应用程序甚至整个操作系统的众多代码行中可能看起来是一个次要元素，但实际上它们可能是最重要的因素之一。

### 注释的重要性

代码中的注释基本上是人类可读的描述，详细说明代码在特定点正在做什么。它们听起来可能不太重要，但没有注释的代码是编程中许多令人沮丧的领域之一，无论你是专业人士还是初学者。

简而言之，所有代码都应该以这种方式注释，以有效描述一行、一节或单个元素的目的。你应该养成尽可能多地注释的习惯，想象一下，一个对编程一无所知的人可以拿起你的代码，仅通过阅读你的注释就能理解它将要做什么。

在专业环境中，注释对代码的成功以及最终的注释至关重要。在一个组织中，许多程序员与工程师、其他开发人员、硬件分析师等一起在团队中工作。如果你是为公司编写定制软件的团队成员，那么当出问题时，你的注释可以帮助节省大量时间，另一名团队成员可以接手并跟踪线索以定位问题。

设身处地地想一想，某人的工作就是找出程序哪里出了问题。该程序有超过 800,000 行代码，分布在多个不同的模块中。你很快就会明白，以良好注释的形式获得原始程序员的一点帮助是多么必要。

最好的注释始终简洁且逻辑连贯，详细说明程序到达这一行或这一节时会发生什么。你不需要对每一行都加注释。例如：if x == 0 这种情况不需要你注释“如果 x 等于零，则执行某事”，这对读者来说显而易见。但是，如果 x 等于零会对用户的程序产生重大影响，例如，他们已经没有生命值了，那么它当然需要被注释。

即使代码是你自己的，你也应该像要公开与他人分享一样编写注释。这样，你可以回到该代码，并始终理解你做了什么、哪里出错了或哪里表现出色。

注释是良好的做法，一旦你了解在需要的地方如何添加注释，你很快就会像本能一样去做。

![](img/140ffc487d82ceeb0aea36a604da7885_103_0.png)

```
DEBUG 24h, 70h, 23h, 24h, 19h, 0Ah, 0, 1, 12h, 73h, 71h, 72h, 72h, 75h, 52h
DEFB 60h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 19h, 22h, 42h, 42h, 32h, 42h, 42h
DEFB 42h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 32h, 32h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h
TITLE DEFB 19h, 0h, 1h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h
DEFB 50h, 72h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h
DEFB 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
' Game entry point
;START:
LD A,(RESET).A
LD HL,(STACK).A
LD (SP),A
LD (8000h),A
LD (8041h),A
LD (8040h),A
LD (8042h),A
LD (8043h),A
LD (8044h),A
LD (8045h),A
LD (8046h),A
LD (8047h),A
LD (8048h),A
LD (8049h),A
LD (804Ah),A
LD (804Bh),A
LD (804Ch),A
LD (804Dh),A
LD (804Eh),A
LD (804Fh),A
LD (8050h),A
LD (8051h),A
LD (8052h),A
LD (8053h),A
LD (8054h),A
LD (8055h),A
LD (8056h),A
LD (8057h),A
LD (8058h),A
LD (8059h),A
LD (805Ah),A
LD (805Bh),A
LD (805Ch),A
LD (805Dh),A
LD (805Eh),A
LD (805Fh),A
LD (8060h),A
LD (8061h),A
LD (8062h),A
LD (8063h),A
LD (8064h),A
LD (8065h),A
LD (8066h),A
LD (8067h),A
LD (8068h),A
LD (8069h),A
LD (806Ah),A
LD (806Bh),A
LD (806Ch),A
LD (806Dh),A
LD (806Eh),A
LD (806Fh),A
LD (8070h),A
LD (8071h),A
LD (8072h),A
LD (8073h),A
LD (8074h),A
LD (8075h),A
LD (8076h),A
LD (8077h),A
LD (8078h),A
LD (8079h),A
LD (807Ah),A
LD (807Bh),A
LD (807Ch),A
LD (807Dh),A
LD (807Eh),A
LD (807Fh),A
;Initial lives count
;clear screen image
;fill screen bitmap
; 100h = 500h * 7 + 29
;subroutines for the last room
;(title screen)
;attributes for title screen
;(bottom two-thirds)
BC, 11
BC, 11
84641h
A
E, (C)
;E=0
;E=1
```


## C++ 注释

在 C++ 中，注释涉及使用双正斜杠 '/'，或正斜杠和星号 '/*'。你已经看过一些简短示例，但以下是它们的工作原理。

### 步骤 1

以 Hello World 代码为例，你可以在代码的不同部分使用双正斜杠

```
/* My first C++ program
cout << "Hello, world!\n";
```

```
#include <iostream>
using namespace std;

int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
}
```

### 步骤 2

但是，你也可以在代码行末尾添加注释，以更好地描述正在发生的事情：

cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.

注意，你不必在注释末尾加分号。这是因为这是代码中被编译器忽略的一行。

```
#include <iostream>
using namespace std;

int main()
{
    //My first program
    cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.
}
```

### 步骤 3

你可以使用正斜杠和星号来注释掉多行：

/* This comment can
cover several lines
without the need to add more slashes */

只需记住用相反的星号和正斜杠来结束块注释。

```
/* This comment can
cover several lines
without the need to add more slashes */
```

```
int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
    cout << "And greetings from C++";

    /* This comment can
    cover several lines
    without the need to add more slashes */
}
```

### 步骤 4

注释时要小心，尤其是使用块星号和正斜杠注释时。很容易忘记添加闭合注释块。

```
//helloworld.cpp
//Example illustrating block
//comments and syntax

int main()
{
    //This is my first program
    cout << "Hello, world!\n"; //Outputs 'Hello, world!' from C++

    /* This comment can
    cover several lines
    without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```

### 步骤 5

显然，如果你尝试构建并执行代码，如果出错并抱怨缺少花括号，则需要完成代码块。如果你犯过几次这种错误，那么回去更正会很耗时。幸运的是，Code::Blocks 中的颜色编码有助于区分注释和代码。

```
//helloworld.cpp
//Example illustrating block
//comments and syntax

int main()
{
    //This is my first program
    cout << "Hello, world!\n"; //Outputs 'Hello, world!' from C++

    /* This comment can
    cover several lines
    without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```

### 步骤 6

如果你使用块注释，在 C++ 中最好在注释块的每一行新行上添加一个星号。这也有助于你在继续编写代码之前记住关闭注释块：

```
/* This comment can
cover several lines
* without the need to add more slashes */
```

```
int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
    cout << "And greetings from C++";

    /* This comment can
    cover several lines
    * without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```

## 变量

使用 C++ 时，变量与 Python 略有不同。在 Python 中，你可以简单地声明 'a' 等于 10，即分配了一个变量。然而，在 C++ 中，变量在使用前必须声明其类型。

### 变量声明

你可以通过代码中的语句声明 C++ 变量。你可以声明几种不同类型的变量。其工作原理如下。

### 步骤 1

打开一个新的空白 C++ 文件，输入常规代码头：

```
#include <iostream>
using namespace std;
int main()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_105_0.png)

### 步骤 2

从简单开始，创建两个变量 a 和 b，一个值为 10，另一个值为 5。你可以使用数据类型 int 来声明这些变量。在花括号内，输入：

```
int a;
int b;
a = 10;
b = 5;
```

![](img/140ffc487d82ceeb0aea36a604da7885_105_2.png)

### 步骤 3

你可以构建并运行代码，但它除了将值 10 和 5 存储到输出外，不会做太多事情。要输出变量的内容，请添加：

```
cout << a;
cout << "\n";
cout << b;
```

cout << "\n"; 部分只是在 10 和 5 的输出之间放置一个新行。

![](img/140ffc487d82ceeb0aea36a604da7885_105_1.png)

### 步骤 4

当然，你可以声明一个新变量，将其命名为 int result；并输出一些简单的算术：

```
result = a + b;
cout << result;
```

将上述内容按截图所示插入代码中。

![](img/140ffc487d82ceeb0aea36a604da7885_105_3.png)

### 步骤 5

你可以在声明变量的同时为其赋值。你输入的代码可以如下所示：

```
int a = 10;
int b = 5;
int result = a + b;
cout << result;
```

![](img/140ffc487d82ceeb0aea36a604da7885_106_0.png)

### 步骤 6

特定于 C++，你还可以使用以下方法在声明变量时为其赋值：

```
int a (10);
int b (5);
```

然后，从 C++ 2011 标准开始，使用花括号：

```
int result {a+b};
```

![](img/140ffc487d82ceeb0aea36a604da7885_106_1.png)

### 步骤 7

你可以创建全局变量，即整个代码中任何函数都可以使用的变量，与局部变量不同：局部变量是在函数内部使用的变量。例如：

```
#include <iostream>
using namespace std;
int Startlives = 3;
int main ()
{
startlives = Startlives - 1;
cout << Startlives;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_106_2.png)

### 步骤 8

上一步创建了变量 StartLives，它是一个全局变量。例如，在游戏中会这样做。当玩家重新开始游戏时，StartLives 会恢复到默认状态。这里我们分配了 3 条生命，然后减去 1，剩下 2 条生命。

![](img/140ffc487d82ceeb0aea36a604da7885_106_3.png)

### 步骤 9

现代 C++ 编译器比大多数程序员所认为的要智能得多。虽然不需要为变量声明使用 auto 数据类型，但你可以将 auto 与 using namespace std 一起使用：

```
#include <iostream>
using namespace std;
auto pi = 3.141593;
int main()
{
double area, radius = 1.5;
area = pi * radius * radius;
cout << area;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_106_4.png)

### 步骤 10

这里有几个新元素：首先，除非你进入 Settings > Compiler 并勾选标记为 'Have g++ follow the C++11 ISO C++ Language Standard [std=c++11]' 的框，否则 auto 不会起作用。然后，新数据类型 double，即双精度浮点值。启用 C++11，然后构建并运行代码。结果应为 7.06858。

![](img/140ffc487d82ceeb0aea36a604da7885_106_5.png)

## 数据类型

如前所述，变量存储程序员稍后可以调用并在需要时操作的信息。变量只是保留的内存位置，用于存储程序员根据所用数据类型分配的值。

### 数据的值

C++ 为程序员提供了许多不同的数据类型，例如整数、浮点数、布尔值、字符等。广泛接受的观点是存在七种基本数据类型，通常称为原生内置类型；但是，如果你的代码中有需要，可以创建自己的数据类型。

七种基本数据类型如下：

| 类型 | 命令 |
|---|---|
| 整数 | `int` |
| 浮点数 | `float` |
| 字符 | `char` |
| 布尔值 | `bool` |
| 双精度浮点数 | `double` |
| 宽字符 | `wchar_t` |
| 无值 | `void` |

这些基本类型还可以使用以下修饰符扩展：Long、Short、Signed 和 Unsigned。基本上这意味着修饰符可以扩展每种数据类型的最小和最大范围值。例如，int 数据类型的默认值范围为 -2147483648 到 2147483647，这是一个相当合理的范围，你同意吗？

- 有符号 int = 0 到 4294967295
- 有符号 int = -2147483648 到 2147483647
- 短整型 int = -32768 到 32767
- 无符号短整型 int = 0 到 65,535
- 有符号短整型 int = -32768 到 32767
- 长整型 int = -32768 到 32767
- 有符号长整型 int = -2147483648 到 2147483647
- 无符号长整型 int = -2147483648 到 2147483647
- 有符号长整型 int = 0 到 4294967295

当然，你可以不使用修饰符而直接使用基本类型，因为每种数据类型都提供了足够的范围。但是，在可能的情况下使用修饰符被认为是良好的 C++ 编程实践。

但是，使用修饰符时也存在问题。Double 表示双精度浮点值，你可以使用它来表示极其准确的数字，但这些数字仅精确到小数点后第十五位。在 C++ 中使用 cout 函数显示此类数字时也存在问题，因为 cout 默认只输出前五位小数。你可以通过添加 cout.precision() 函数并在括号内添加一个值来解决这个问题，但即便如此，你仍然受限于 double 数据类型的精度。例如，尝试此代码：

```
#include <iostream>
using namespace std;
double PI = 3.141592653589793238463;
int main()
{
	cout << PI;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_107_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_107_1.png)

构建并运行代码，如你所见，输出仅为 3.14159，代表此示例中 cout 的局限性。

你可以修改代码，包括上述 cout.precision 函数，以获得更高的精度。使用以下代码将精度提高到小数点后 22 位：

```
#include <iostream>
using namespace std;
double PI = 3.141592653589793238463;
int main()
{
```




```cpp
cout.precision(22);
cout << PI;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_108_0.png)

```
D:\Users\david\Documents\C++\DataTypes.exe
3.141592653589793115998
Process returned 0 (0x0)   execution time : 0.047 s
Press any key to continue.
```

再次构建并运行代码；如你从命令行窗口所见，变量 PI 所表示的数字与你告诉 C++ 在变量中使用的数字不同。输出将 Pi 的值读取为 3.141592653589793115998，数字从第十五位小数开始出错。

![](img/140ffc487d82ceeb0aea36a604da7885_108_1.png)

这主要是由于编译器中的二进制转换，以及 IEEE 754 双精度标准占用 64 位数据，其中 52 位专门用于有效数字（浮点数中的有效数字），大约 3.5 位用于保存 0 到 9 的值。如果你将 53 除以 3.5，则会得到 15.142857 循环小数，即 15 位精度。

老实说，如果你创建的代码需要精确到十五位小数以上，那么你不会使用 C++，而是会使用某种科学特定语言，以 C++ 作为两种语言之间的连接组织。

你可以使用名为 typedef 的别名类系统创建自己的数据类型。例如：

![](img/140ffc487d82ceeb0aea36a604da7885_108_2.png)

```cpp
#include <iostream>
using namespace std;
typedef int metres;
int main()
{
    metres distance;
    distance = 15;
    cout << "Distance in metres is: " << distance;
}
```

```
D:\Users\david\Documents\C++\DataTypes.exe
Distance in metres is: 15
Process returned 0 (0x0)   execution time : 0.041 s
Press any key to continue.
```

执行此代码时，会创建一个名为 metres 的新 int 数据类型。然后，在主代码块中，有一个名为 distance 的新变量，它是一个整数，因此你基本上是在告诉编译器 int 还有另一个名称。我们将值 15 赋给 distance 并显示输出：distance in metres is 15。
一开始可能听起来有点令人困惑，但你越使用 C++ 并创建自己的代码，就越容易。

## 字符串

字符串是表示并保存字符序列的对象。例如，你可以在代码中有一个通用的问候语 'Welcome'，并将其作为字符串分配，以便在程序中需要的任何地方调用。

### 字符串理论

创建字符串有不同的方法，这些方法在历史上都源自原始 C 语言，并且仍然得到 C++ 的支持。

#### 步骤 1

要创建字符串，你使用 char 函数。打开一个新的 C++ 文件，以通常的头文件开始：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

#### 步骤 2

很容易将字符串与数组混淆。这是一个数组，可以用空字符终止：

```cpp
#include <iostream>
using namespace std;
int main ()
{
char greet[8] = {'W', 'e', 'l', 'c', 'o', 'm', 'e', '\0'};
cout << greet << "\n";
}
```

#### 步骤 3

构建并运行代码，'Welcome' 就会出现，但这不是一个字符串。字符串是一个类，它定义可以表示为字符流的对象，不需要像数组那样终止。因此代码可以表示为：

```cpp
#include <iostream>
using namespace std;
int main ()
{
char greet[] = "Welcome";
cout << greet << "\n";
}
```

#### 步骤 4

在 C++ 中还有一个 string 函数，其工作方式大致相同。再次使用问候代码，你可以输入：

```cpp
#include <iostream>
using namespace std;
int main ()
{
string greet = "Welcome";
cout << greet << "\n";
}
```

#### 步骤 5

还可以使用 string 函数应用许多不同的操作。例如，要获取字符串的长度，可以使用：

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string greet = "Welcome";
    cout << "The length of the string is: ";
    cout << greet.size() << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_110_0.png)

#### 步骤 6

你可以看到，我们使用 greet.size() 输出长度，即字符串内容中的字符数量。当然，如果你将字符串命名为非 greet，则需要更改命令以反映这一点。始终是 stringname.operation。构建并运行代码以查看结果。

![](img/140ffc487d82ceeb0aea36a604da7885_110_1.png)

#### 步骤 7

你当然可以将字符串相加，或者更确切地说，将它们组合成更长的字符串：

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string greet1 = "Hello";
    string greet2 = " , world!";
    string greet3 = greet1 + greet2;
    cout << greet3 << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_110_2.png)

#### 步骤 8

正如你所料，你可以混合一个整数示例并存储与字符串相关的内容。在此示例中，我们创建了 int length，它存储 string size() 的结果并将其输出给用户：

```cpp
#include <iostream>
using namespace std;

int main ()
{
    int length;
    string greet1 = "Hello";
    string greet2 = " , world!";
    string greet3 = greet1 + greet2;
    length = greet3.size();
    cout << "The length of the combined strings is: " << length << "\n";
}
```

#### 步骤 9

使用 string 函数自带的可用操作，你可以操作字符串的内容。例如，要从字符串中删除字符，可以使用：

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string strg ("Here is a long sentence in a string.");
    strg.erase (10,5);
    cout << strg << "\n";
    strg.erase (strg.begin()+8);
    cout << strg << "\n";
    strg.erase (strg.begin()+9, strg.end()-9);
    cout << strg << "\n";
}
```

#### 步骤 10

值得花些时间摆弄这些数字，它们是字符串中的字符位置。偶尔，你是否做对可能是运气成分，所以熟能生巧。查看截图以查看结果。

![](img/140ffc487d82ceeb0aea36a604da7885_110_3.png)

## C++ 数学

编程本质上是数学的，正如你所料，有大量内置功能可进行相当复杂的数学运算。C++ 为将数学模型实现到代码中的人提供了很多。它可以非常复杂，也可以相对简单。

### C++ = MC²

基本数学符号在 C++ 中适用，如同大多数其他编程语言一样。但是，通过使用 C++ 数学库，你还可以计算平方根、幂、三角函数等。

#### 步骤 1

C++ 的数学运算遵循与学校所教相同的模式，即乘法和除法优先于加法和减法。不过你可以改变这一点。目前，创建一个新文件并包含：

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float numbers = 100;
    numbers = numbers + 10; // This adds 10 to the initial 100
    cout << numbers << "\n";
    numbers = numbers - 10; // This subtracts 10 from the new 110
    cout << numbers << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_111_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_111_1.png)

#### 步骤 2

虽然简单，但这确实能热热身。请注意，我们为 numbers 变量使用了 float。虽然你可以放心地使用整数，但如果你突然开始使用小数，则需要根据所需精度更改为 float 或 double。运行代码并查看结果。

![](img/140ffc487d82ceeb0aea36a604da7885_111_4.png)

![](img/140ffc487d82ceeb0aea36a604da7885_111_5.png)

#### 步骤 3

乘法和除法可以这样应用：

```cpp
#include <iostream>
using namespace std;
int main ()
{
    float numbers = 100;
    numbers = numbers * 10; // This multiplies 100 by 10
    cout << numbers << "\n";
    numbers = numbers / 10; // And this divides 1000 by 10
    cout << numbers << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_111_2.png)

![](img/140ffc487d82ceeb0aea36a604da7885_111_3.png)

#### 步骤 4

再次执行简单代码并查看结果。虽然不特别有趣，但这是 C++ 数学的一个开始。我们在这里使用了 float，因此你可以摆弄代码，按小数位相乘，以及除法、加法和减法。

![](img/140ffc487d82ceeb0aea36a604da7885_111_6.png)

![](img/140ffc487d82ceeb0aea36a604da7885_111_7.png)





### STEP 5

当你调用 C++ 数学库时，有趣的数学内容就来了。在这个头文件中，有几十个数学函数以及更多运算符。从计算余弦到带两个参数的反正切，再到 PI 的值，应有尽有。你可以这样调用这个头文件：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_0.png)

### STEP 8

计算数字的幂可以这样做：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    float number = 12;
    cout << number << " to the power of 2 is " <<
    pow(number, 2) << "\n";
    cout << number << " to the power of 3 is " <<
    pow(number, 3) << "\n";
    cout << number << " to the power of .08 is "
    << pow(number, 0.8) << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_1.png)

### STEP 6

首先获取一个数字的平方根：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    float number = 134;
    cout << "The square root of " << number << "\nis: " << sqrt(number) << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_2.png)

### STEP 9

这里我们创建了一个名为 number 的浮点数用于计算。当然，你可以在不使用变量的情况下计算幂和平方根。例如，pow(12, 2) 输出的值与代码中第一行 cout 相同。

![](img/140ffc487d82ceeb0aea36a604da7885_112_3.png)

### STEP 7

这里我们创建了一个名为 number 的新浮点数，并使用 sqrt(number) 函数显示变量 number（即 134）的平方根。构建并运行代码，你的答案将显示为 11.5758。

![](img/140ffc487d82ceeb0aea36a604da7885_112_4.png)

### STEP 10

PI 的值也存储在 cmath 头文件库中。可以使用 M_PI 函数调用它。在代码中输入 cout << M_PI;，你将得到 3.14159；或者你可以用它来计算：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    double area, radius = 1.5;
    area = M_PI * radius * radius;
    cout << area << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_5.png)

## C++ 输入/输出

![](img/140ffc487d82ceeb0aea36a604da7885_113_0.png)

当你编写代码询问用户输入，然后使用该输入生成用户可以看到的内容时，会有一种令人满意的感觉。即使只是询问某人的姓名并显示个性化的欢迎消息，这也是一个巨大的进步。

用户交互、字符常量、定义常量以及文件输入/输出都将在以下页面中介绍。所有这些都将帮助你更好地理解 C++ 程序的工作原理。

- 116 用户交互
- 118 字符常量
- 120 定义常量
- 122 文件输入/输出

## 用户交互

没有什么比创建一个能响应你的程序更令人满意的了。这种基本的用户交互是任何语言中最常教授的方面之一，有了它，你能做的远不止是按姓名问候用户。

### 你好，戴夫

在我们的代码中，你已经使用过 cout，即标准输出流。现在你将使用 cin，即标准输入流，来提示用户响应。

### STEP 1

任何你希望用户输入到系统内存中的内容都需要存储在系统内存的某个位置，以便可以检索和使用。因此，任何输入都必须首先声明为变量，以便用户可以使用。首先创建一个带有头文件的空白 C++ 文件。

![](img/140ffc487d82ceeb0aea36a604da7885_115_0.png)

### STEP 2

变量的数据类型也必须与你希望从用户那里获取的输入类型匹配。例如，要询问用户的年龄，你可以使用整数，如下所示。

```
#include <iostream>
using namespace std;
int main ()
{
 int age;
 cout << "What is your age: ";
 cin >> age;
 cout << "\nYou are " << age << " years old.\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_115_1.png)

### STEP 3

cin 命令的工作方式与输出（cout 命令）相反。通过第一行 cout，你将 "What is your age: " 输出到屏幕上，如箭头所示。cin 使用方向相反的箭头，表示输入。输入被放入整数 age 中，并在第二行 cout 命令中调用。构建并运行代码。

![](img/140ffc487d82ceeb0aea36a604da7885_115_2.png)

### STEP 4

如果你在提问，需要将输入存储为字符串；要询问用户的姓名，可以使用：

```
#include <iostream>
using namespace std;
int main ()
{
 string name;
 cout << "What is your name: ";
 cin >> name;
 cout << "\nHello, " << name << ". I hope you're well today!\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_115_3.png)

### STEP 5

原理与之前的代码相同，因为包含多个字符的姓名被存储在字符串中。只要变量 'name' 不更改，你就可以在代码中的任何位置调用它。

![](img/140ffc487d82ceeb0aea36a604da7885_116_0.png)

### STEP 6

你可以将用户的输入请求链接在一起，但请确保一开始就有一个有效的变量来存储输入。假设你希望用户输入两个整数。

```
#include <iostream>
using namespace std;

int main ()
{
    int num1, num2;

    cout << "Enter two whole numbers: ";
    cin >> num1 >> num2;

    cout << "You entered " << num1 << " and " <<
    num2 << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_1.png)

### STEP 7

同样，一旦用户输入的两个数字存储在变量中，就可以对输入的数据进行操作。例如，要求用户输入两个数字并对它们进行一些数学运算：

```
#include <iostream>
using namespace std;

int main ()
{
    float num1, num2;

    cout << "Enter two numbers: \n";
    cin >> num1 >> num2;

    cout << num1 << " + " << num2 << " is " <<
    num1 + num2 << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_2.png)

### STEP 8

虽然 cin 对大多数输入任务都很有效，但它确实有一个局限性。cin 始终将空格视为终止符，因此专为单个单词而非多个单词设计。然而：getline 将第一个参数作为输入流，第二个参数作为变量：

```
#include <iostream>
using namespace std;

int main ()
{
    string mystr;

    cout << "Enter a sentence: \n";
    getline(cin, mystr);
    cout << "Your sentence is: " << mystr.size() <<
    " characters long.\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_3.png)

### STEP 9

构建并执行代码，然后输入一个带有空格的句子。完成后，代码将读取字符数。如果你删除 getline 行并将其替换为 cin >> mystr 然后再试一次，结果只会显示到第一个空格之前的字符数。

![](img/140ffc487d82ceeb0aea36a604da7885_116_4.png)

### STEP 10

getline 通常是新 C++ 程序员容易忘记包含的命令。当你无法弄清楚为什么代码无法工作时，终止符空格会很烦人。简而言之，今后最好使用 getline(cin, variable)：

```
#include <iostream>
using namespace std;

int main ()
{
    string name;

    cout << "Enter your full name: \n";
    getline(cin, name);
    cout << "\nHello, " << name << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_5.png)

## 字符常量

在 C++ 中，常量是一个定义后在整个代码中保持不变的对象或变量。然而，字符常量由反斜杠定义，例如你在 cout 语句末尾用来表示换行的 \n。

### 转义序列

当在类似 cout 语句的内容中使用时，字符常量也称为转义序列代码。它们允许你插入引号、警报、换行符等更多内容。

### STEP 1

创建一个新的 C++ 文件并输入相关头文件：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_0.png)

### STEP 3

如果你想在已经使用引号的 cout 语句中插入引号：

```
#include <iostream>
using namespace std;
int main ()
{
    cout << "Hello, user. This is how to use
\"quotes\", \""";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_1.png)

### STEP 2

你已经体验过 \n 字符常量，它会在调用处放置一个新行。行：cout << "Hello\n" << "I'm a C++" << "Program\n" 输出三行文本，每行都在上一个 \n 之后开始。

![](img/140ffc487d82ceeb0aea36a604da7885_117_2.png)

### STEP 4

甚至有一个字符常量可以触发警报，使用时会发出提示音。在 Windows 10 中，使用 \a 时会发出通知声音。尝试此代码，并调大音量。

```
#include <iostream>
using namespace std;
int main ()
{
    cout << "ALARM! \a";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_3.png)





## 实用图表

有许多字符常量（或转义序列代码）可供选择。因此，我们认为为您提供一份方便的图表会很有帮助，以便在您需要插入代码时使用。

| 转义序列代码 | 字符 |
| :--- | :--- |
| \\ | 反斜杠 |
| \' | 单引号 |
| \" | 双引号（引号） |
| \? | 问号 |
| \a | 警报/铃声 |
| \b | 退格 |
| \f | 换页 |
| \n | 换行 |
| \r | 回车 |
| \t | 水平制表符 |
| \v | 垂直制表符 |
| \0 | 空字符 |
| \xxxxxx | Unicode (UTF-8) |
| \xxxxxxxxx | Unicode (UTF-16) |

## Unicode 字符 (UTF-8)

Unicode 字符是跨所有平台标准的符号或字符。例如，版权符号，可以通过键盘输入 Unicode 代码，然后按 ALT-X 来输入。对于版权符号，请输入：00A9 Alt+X。在 C++ 代码中，您将输入：

```cpp
#include <iostream>
using namespace std;
int main ()
{
    cout << "\u00A9";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_118_0.png)

## Unicode 字符表

可用 Unicode 字符的完整列表可在 www.unicode-table.com/en/ 上找到。将鼠标悬停在字符上以查看其在 C++ 中输入的唯一代码。

![](img/140ffc487d82ceeb0aea36a604da7885_118_1.png)

## 定义常量

常量是代码中的固定值。它们可以是任何基本数据类型，但正如名称所示，其值在整个代码中保持不变。在 C++ 中定义常量有两种不同的方法：#define 预处理器和 const。

### #DEFINE

预处理器是编译器在编译代码之前对信息进行预处理的指令。#include 是预处理器，#define 也是。

### 步骤 1

您可以使用 #define 预处理器来定义任何带有常规标头的新 C++ 文件：首先创建一个带有常规标头的文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{

}
```

![](img/140ffc487d82ceeb0aea36a604da7885_119_0.png)

### 步骤 3

请注意定义常量时使用大写字母，将所有常量定义为大写被认为是良好的编程实践。这里，赋值为 50、40 和 60，因此让我们调用它们：

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
int main ()
{
	cout << "Length is: " << LENGTH << "\n";
	cout << "Width is: " << WIDTH << "\n";
	cout << "Height is: " << HEIGHT << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_119_1.png)

### 步骤 2

现在假设您的代码有三个不同的常量：长度、宽度和高度。您可以使用以下方式定义它们：

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
int main ()
{

}
```

![](img/140ffc487d82ceeb0aea36a604da7885_119_2.png)

### 步骤 4

构建并运行代码。正如预期的那样，它显示每个创建的常量的值。值得注意的是，使用 #define 关键字定义常量时不需要分号。

![](img/140ffc487d82ceeb0aea36a604da7885_119_3.png)

### 步骤 5

您还可以将其他元素定义为常量。例如，在 cout 语句中不使用 \n 表示换行，而是可以在代码开头将其定义为常量：

```cpp
#include <iostream>
using namespace std;

#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
#define NEWLINE '\n'

int main ()
{
  cout << "Length is: " << LENGTH << NEWLINE;
  cout << "Width is: " << WIDTH << NEWLINE;
  cout << "Height is: " << HEIGHT << NEWLINE;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_120_0.png)

### 步骤 6

构建并执行代码后，其作用与之前完全相同，使用新常量 NEWLINE 在 cout 语句中插入换行。顺便说一句，创建换行常量不是个好主意，除非您将其设置得比 \n 甚至结束命令更小。

![](img/140ffc487d82ceeb0aea36a604da7885_120_1.png)

### 步骤 7

在代码开始时定义常量是初始化基础值的好方法。您可以定义游戏有三条命，甚至定义 PI 的值，而无需调用 C++ 数学库：

```cpp
#include <iostream>
using namespace std;

#define PI 3.14159

int main ()
{
  cout << "The value of Pi is: " << PI << endl;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_120_2.png)

### 步骤 8

定义常量的另一种方法是使用变量和 const 关键字。将 const 与数据类型、变量和值一起使用：const type variable = value。以 Pi 为例：

```cpp
#include <iostream>
using namespace std;

int main ()
{
  const double PI = 3.14159;
  cout << "The value of Pi is: " << PI << endl;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_120_3.png)

### 步骤 9

因为您在 main 代码块中使用 const，所以需要以分号结束该行。只要名称和值不冲突，两者皆可，但值得注意的是 #define 不需要内存，因此如果您在固定内存量下编码，#define 是您的最佳选择。

![](img/140ffc487d82ceeb0aea36a604da7885_120_4.png)

### 步骤 10

const 的工作方式与 #define 非常相似。您可以创建静态整数甚至换行符：

```cpp
#include <iostream>
using namespace std;

int main()
{
  const int LENGTH = 50;
  const int WIDTH = 40;
  const char NEWLINE = '\n';

  int area;
  area = LENGTH * WIDTH;
  cout << "Area is: " << area << NEWLINE;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_120_5.png)

## 文件输入/输出

标准 iostream 库为 C++ 程序员提供 cin 和 cout 输入输出功能。但是，要读取和写入文件，您需要使用另一个名为 fstream 的 C++ 库。

### 文件流

fstream 库中有两个主要数据类型用于打开文件、从中读取和向其中写入，即 ofstream 和 ifstream。它们的工作原理如下。

### 步骤 1

第一项任务是创建一个新的 C++ 文件，并与常规标头一起包含新的 fstream 标头：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_121_0.png)

### 步骤 3

我们在步骤 2 的屏幕截图中包含了注释，以帮助您理解该过程。您创建了一个名为 name.txt 的字符串（使用 ofstream newfile 和 ofstream.open 行），询问用户姓名并将其存储，然后将数据写入文件。

![](img/140ffc487d82ceeb0aea36a604da7885_121_1.png)

### 步骤 2

首先询问用户姓名并将该信息写入文件。您需要通常的字符串来存储姓名，并使用 getline 接受用户的输入。

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
    string name;
    ofstream newfile;
    newfile.open("name.txt");
    cout << "Enter your name: " << endl;
    getline(cin, name);
    newfile << name << endl;
    newfile.close();
}
```

### 步骤 4

要读取文件内容并将其输出到屏幕，您需要稍微不同地操作。首先需要创建一个字符串变量来存储文件内容（逐行），然后打开文件，使用 getline 逐行读取文件并将这些行输出到屏幕。最后，关闭文件。

```cpp
string line;
ifstream newfile ("name.txt");
cout << "Contents of the file: " << endl;
getline(newfile, line);
cout << line << endl;
newfile.close();
```

![](img/140ffc487d82ceeb0aea36a604da7885_121_2.png)

### 步骤 5

上面的代码非常适合打开只有一两行的文件，但如果有多行怎么办？这里我们打开了罗伯特·E·霍华德的诗《Cimneria》的文本文件：

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimneria.txt");
cout << "Cimneria, by Robert E Howard: \\n" << endl;
while (getline(newfile, line))
cout << line << endl;
newfile.close();
```

![](img/140ffc487d82ceeb0aea36a604da7885_122_0.png)

### 步骤 8

正如您所料，您可以将几乎任何内容写入文件，以便在记事本中或通过 C++ 代码的控制台读取：

```cpp
string name;
int age;
ofstream newfile;
newfile.open("name.txt");
cout << "Enter your name: " << endl;
getline(cin, name);
newfile << name << endl;
cout << "How old are you: " << endl;
cin >> age;
newfile << age << endl;
newfile.close();
```

![](img/140ffc487d82ceeb0aea36a604da7885_122_1.png)

### 步骤 6

毫无疑问，您可以看到我们包含了一个 while 循环，我们将在几页后介绍。这意味着只要文本文件中还有行可读，C++ 就会获取它们。读取所有行后，输出将显示在屏幕上并关闭文件。

![](img/140ffc487d82ceeb0aea36a604da7885_122_2.png)

### 步骤 9

步骤 8 的代码再次有所不同，但仅在于我们使用 cin >> age 而不是添加 age 整数。请注意，我们使用 cin >> age，而不是之前的 getline(cin, variable)。原因是 getline 函数处理字符串而不是整数；因此，当使用非字符串的数据类型时，请使用标准 cin。

![](img/140ffc487d82ceeb0aea36a604da7885_122_3.png)

### 步骤 7

您还可以看到，文本文件 Cimneria.txt 的位置不在与 C++ 程序相同的文件夹中。当我们创建第一个 name.txt 文件时，它被写入代码所在的同一文件夹；这是默认行为。要指定另一个文件夹，您需要使用双反斜杠，如字符常量/转义序列代码所示。

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimneria.txt");
cout << "Cimneria, by Robert E Howard: \\n" << endl;
```

### 步骤 10

这是一个练习：看看您能否创建代码将多个不同的元素写入文本文件。您可以包含用户的姓名、年龄、电话号码等。甚至可以是 PI 的值和各种数学元素。这都是很好的练习。

![](img/140ffc487d82ceeb0aea36a604da7885_122_4.png)





## 循环与决策

![](img/140ffc487d82ceeb0aea36a604da7885_123_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_124_0.png)

Loops and repetition are one of the most important factors of any programming language. Good use of a loop creates a program that does exactly what you want it to and delivers the desired outcome without issues or errors.

Without loops and decision making events within the code, your program will never be able to offer the user any choice. It's this understanding of choice that elevates your skills as a programmer and makes for much better code.

- 126 While 循环
- 128 For 循环
- 130 Do... While 循环
- 132 If 语句
- 134 If... Else 语句

## While 循环

A while loop's function is to repeat a statement, or a group of statements, while a certain condition remains true. When the while loop starts, it initialises itself by testing the condition of the loop and the statements within, before executing the rest of the loop.

### TRUE OR FALSE?

While loops are one of the most popular form of C++ code looping. They repeatedly run the code contained within the loop while the condition is true. Once it proves false, the code continues as normal.

### STEP 1

Clear what you've done so far and create a new C++ moment, so add file. There's no need for any extra headers at the moment, so add the standard headers as per usual:

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/140ffc487d82ceeb0aea36a604da7885_125_0.png)

### STEP 3

First you need to create a condition, so use a variable called num and give it the value 1. Now create the while loop, stating that as long as num is less than 30, the loop is true. Within the loop the value of num is displayed and adds 1 until it's more than 30.

![](img/140ffc487d82ceeb0aea36a604da7885_125_1.png)

### STEP 2

Create a simple while loop. Enter the code below, build and run (we've added comments to the screen shot):

```cpp
int num = 1;

while (num < 30 )
{
    cout << "Number: " << num << endl;
    num = num +1;
}

return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_125_2.png)

### STEP 4

We're introducing a few new elements here. The while loop. First are the opening and closing braces for the while loop. This is because our loop is a compound statement, meaning a group of statements; note also, there's no semicolon after the while statement. You now also have return 0, which is a clean and preferred way of ending the code.

![](img/140ffc487d82ceeb0aea36a604da7885_125_3.png)

### STEP 5

If you didn't need to see the continually increasing value of num, you could have done away with the compound while statement and instead just added num by itself until it reached 30, and then displayed the value:

```cpp
int num = 1;

while (num < 30 )
{
    cout << "Number: " << num << endl;
}

return 0;
```

### STEP 6

It's important to remember not to add a semicolon at the end of a while statement. Why? Well, as you know, the semicolon represents the end of a C++ line of code. If you place one at the end of a while statement, your loop will be permanently stuck until you close the program.

![](img/140ffc487d82ceeb0aea36a604da7885_126_0.png)

### STEP 7

In our example, if we were to execute the code the value of num would be 1, as by the int statement. When the code hits the while statement it reads that while the condition of 1 being less than 30 is true, loop. The semicolon closes the line, so the loop repeats; but it never adds 1 to num, as it won't continue through the compound statement.

![](img/140ffc487d82ceeb0aea36a604da7885_126_1.png)

### STEP 8

You can manipulate the while statement to display the loop. For example, to read the poem, Cimerla, word by word, you would enter:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main ()
{
    string word;
    ifstream newfile ("C:\\Users\\david\\Documents\\Cimerla.txt");
    cout << "Cimerla, by Robert E Howard: \\n" << endl;
    while (newfile >> word)
    {
        cout << word << endl;
    }
    return 0;
}
```

### STEP 9

You can further expand the code to enable each word of the poem to appear every second. To do so, you need to pull in a new library, <windows.h>. This is a Windows only library and within it you can use the Sleep() function:

```cpp
#include <iostream>
#include <fstream>
#include <windows.h>
using namespace std;

int main ()
{
    string word;
    ifstream newfile ("C:\\Users\\david\\Documents\\Cimerla.txt");
    cout << "Cimerla, by Robert E Howard: \\n" << endl;
    while (newfile >> word)
    {
        cout << word << endl;
        Sleep(1000);
    }
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_126_2.png)

### STEP 10

Sleep() works in milliseconds, so Sleep(1000) is one second. Sleep(10000) is ten seconds and so on. Combining the sleep function (along with the header it needs) and a while loop enables you to come up with some interesting countdown code.

```cpp
#include <iostream>
#include <windows.h>
using namespace std;

int main ()
{
    int a = 10;
    while (a != 0)
    {
        cout << a << endl;
        a = a - 1;
        Sleep(1000);
    }
    cout << "\\nBlast Off!!" << endl;
    return 0;
}
```

## For 循环

In some respects, a for loop works in a very similar way to that of a while loop, although it's structure is different. A for loop is split into three stages: an initialiser, a condition and an incremental step. Once set up, the loop repeats itself until the condition becomes false.

### LOOPY STEPS

The initialise stage of a for loop is executed only once and this sets the point reference for the loop. The condition is evaluated by the loop to see if it's true or false and then the increment is executed. The loop then repeats the second and third stage.

### STEP 1

Create a new C++ file, with the standard headers:

```cpp
#include <iostream>
using namespace std;

int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_127_0.png)

### STEP 4

After the loop, you created a compound statement value of the integer num. In braces (curly brackets), that displays the current value of the integer num. Every time the for loop repeats itself, the second and third stages of the loop, it adds 1 until the condition <30 is false. The loop then ends and the code continues, ending neatly with return 0.

```cpp
//For Loop Begins
for( int num = 1; num < 30; num = num + 1 )
{
    cout << "Number: " << num << endl;
}
return 0;
```

### STEP 2

Start simple and create a for loop that counts from 1 to 30, displaying the value to the screen with each increment:

```cpp
//For Loop Begins
for( int num = 1; num < 30; num = num + 1 )
{
    cout << "Number: " << num << endl;
}
return 0;
```

### STEP 5

A for loop is quite a neat package in C++, all elements contained within its own brackets. If you want to create a 10 second countdown, you could use:

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
//For Loop Begins
for( int a = 10; a > 0; a = a - 1 )
{
    cout << a << endl;
    Sleep(1000);
}
cout << "\nBlast Off!" << endl;
return 0;
}
```

### STEP 3

Working through the process of the for loop, begin value of 1. Next, set the condition. In this case num being less than 30. The last stage is where you create the increments, here it's the value of num being added by 1.

```cpp
//For Loop Begins
for( int num = 1; num < 30; num = num + 1 )
```

### STEP 6

With the countdown code, don't forget to include the windows.h library, so you can use the Sleep command. Build and run the code; in the command console you can see the numbers 10 to 1 countdown in one second increments, until it reaches zero and Blast Off! appears.

![](img/140ffc487d82ceeb0aea36a604da7885_128_0.png)

### STEP 7

Naturally you can include a lot more content into a for loop, including some user input:

```cpp
int i, n, fact = 1;
cout << "Enter a whole number: ";
cin >> n;
for (i = 1; i <= n; ++i) {
    fact *= i;
}
cout << "\nFactorial of " << n << " = " << fact << endl;
return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_128_1.png)

### STEP 8

The code from step 7, when built and run, asks for a number, then displays the factorial of that number through the for loop. The user's number is stored in the integer n, followed by the loop, which is used to check if the condition is true or false, adding 1 each time and comparing it to the user's number, n.

![](img/140ffc487d82ceeb0aea36a604da7885_128_2.png)

### STEP 9

Here's an example of a for loop displaying the multiplication tables of a user inputted number. Handy for students:

```cpp
{
int n;
cout << "Enter a number to view its times table: ";
cin >> n;
for (int i = 1; i <= 12; ++i) {
    cout << n << " x " << i << " = " << n * i << endl;
}
return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_128_3.png)

### STEP 10

The value of the integer i can be expanded from 12 to whatever number you want, displaying a course the data multiplication table in the process (a small one). Of course the data type within a for loop doesn't have to be an integer; as long as it's valid, it works:

```cpp
for (float i = 0.00; i < 1.00; i += 0.01)
{
    cout << i << endl;
}
return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_128_4.png)





## do... while 循环

do... while 循环与 for 循环甚至 while 循环略有不同。for 和 while 都会在循环开始处（或者说循环顶部，如果你愿意这么称呼的话）设置并检查条件的状态。然而，do... while 循环与 while 循环类似，但它是在循环底部检查条件。

### DO 循环

do... while 循环的好处在于它保证至少运行一次。它的结构是：do，后跟语句，while 条件为真。其工作原理如下。

### 步骤 1

首先新建一个空白的 C++ 文件，并输入标准头文件：

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/140ffc487d82ceeb0aea36a604da7885_129_0.png)

### 步骤 2

先从一个简单的数字计数开始：

```cpp
int num = 1;

do
{
    cout << "Number: " << num << endl;
    num = num + 1;
}
while (num < 30 );

return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_129_1.png)

### 步骤 3

现在，让我们来看看 do... while 循环的结构。首先创建一个名为 num、值为 1 的整数。现在 do... while 循环开始。循环体内的代码至少执行一次，然后检查条件是真还是假。

```cpp
// Create integer with the value of 1
int num = 1;

do // Do... While loop Begins
{
    cout << "Number: " << num << endl; // Display the current value of num
    num = num + 1; // Adds 1 to the value of num
}
while (num < 30 ); // Tests the condition of num (true or false)
```

### 步骤 4

如果条件为真，则执行循环。如果该条件为假，循环终止，代码继续执行。这意味着你可以创建一个循环，代码会一直运行，直到用户输入某个字符。

![](img/140ffc487d82ceeb0aea36a604da7885_129_2.png)

### 步骤 5

如果你想让代码累加用户输入的数字，直到用户输入零为止：

```cpp
{
    float number, sum = 0.0;
    cout << "****** Program to execute a Do...
    While loop continuously ****** << endl;
    cout << "\nEnter 0 to stop and display the
    sum of all the numbers entered\n" << endl;
    cout << "^_^";
    cout << "\n" << endl;
    do
    cout << "\nPlease enter a number: ";
    cin >> number;
    sum += number;
    } while (number != 0.0);
    cout << "Total sum of all numbers: " << sum;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_130_0.png)

### 步骤 6

步骤 5 中的代码工作原理如下：分配了两个浮点变量 number 和 sum，两者的值均为 0.0。首先向用户显示一段简短的说明，然后 do... while 循环开始。

```cpp
}
First number, sum = 0.0
cout << "****** Program to execute a Do...
While loop continuously ****** << endl;
cout << "\nEnter 0 to stop and display the
sum of all the numbers entered\n" << endl;
cout << "^_^";
cout << "\n" << endl;
```

### 步骤 7

在这个示例中，do... while 循环要求用户输入一个数字，并将其分配给浮点变量 number。计算步骤使用第二个浮点变量 sum，每当用户输入新值时，它就会将 number 的值累加进去。

```cpp
do {
cout << "\nPlease enter a number: ";
cin >> number;
sum += number;
```

### 步骤 8

最后，while 语句检查条件是否为零，然后循环终止。如果用户一直在输入。当用户最终输入零时，会显示 sum 的值，即用户所有输入的总和。然后循环和程序结束。

![](img/140ffc487d82ceeb0aea36a604da7885_130_1.png)

### 步骤 9

使用之前用过的倒计时和“发射！”代码，do... while 循环的样子如下：

```cpp
{
    int a = 10;
    do
    {
    cout << a << endl;
    a = a - 1;
    } while ( a != 0);
    cout << "\nBlast Off!" << endl;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_130_2.png)

### 步骤 10

使用 do... while 循环的主要优势在于它是退出条件循环；而 while 循环是入口控制循环。因此，如果你的代码需要一个至少执行一次的循环（例如，用于检查游戏中的生命值），那么 do... while 循环就非常合适。

![](img/140ffc487d82ceeb0aea36a604da7885_130_3.png)

## if 语句

决策语句 'if' 可能是任何编程语言中最常用的语句之一，无论是 C++、Python、BASIC 还是其他任何语言。它代表代码中的一个分支：如果某个条件为真，则执行此操作；如果为假，则执行那操作。

### 仅使用 if

if 语句中使用布尔表达式。如果布尔表达式为真，则执行语句中的代码。否则，则执行语句后面的代码。

### 步骤 1

首先，像往常一样新建一个 C++ 文件并输入相关的标准头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

### 步骤 2

使用基于数字的条件时，if 语句最容易理解：

```cpp
int num = 1;
if ( num < 30 )
{
    cout << "The number is less than 30." << endl;
}
cout << "Value of number is: " << num << endl;
return 0;
}
```

### 步骤 3

这里发生了什么？首先，创建了一个名为 num、值为 1 的整数。接下来是 if 语句，在此示例中，我们指示代码：如果 num 的值小于 30，则应执行花括号内的代码。

### 步骤 4

第二条 cout 语句显示 num 的当前值，程序安全终止。如果将 num 的初始值从 1 改为 31，就很容易看出 if 语句的工作原理。

```cpp
#include <iostream>
using namespace std;
int main ()
{
    int num = 31; // Change the value of num
    if ( num < 30 ) // If value of num is 1
    {
```

### 步骤 5

当你将值更改为 30 以上的任何值，然后构建并运行代码时，你会看到屏幕上输出的唯一一行是第二条 cout 语句，显示 num 的当前值。这是因为初始 if 语句为假，因此它忽略了花括号内的代码。

![](img/140ffc487d82ceeb0aea36a604da7885_132_0.png)

### 步骤 6

你可以在 do... while 循环中包含一个 if 语句，例如：

```cpp
{   float temp;
    do
    {
        cout << "\nEnter the temperature (or
-10000 to exit): " << endl;
        cin >> temp;
        if (temp < 0 )
        {
            cout << "\nBrrrr, it's really cold!"
        << endl;
        }
        if (temp > 0 )
        {
            cout << "\nAt least it's not
freezing!" << endl;
        }
    } while ( temp != -10000 );
    cout << "\nGood bye\n" << endl;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_132_1.png)

### 步骤 7

步骤 6 中的代码简单但有效。首先，我们有一个 do... while 循环，要求用户输入当前温度。

![](img/140ffc487d82ceeb0aea36a604da7885_132_2.png)

### 步骤 8

第一条语句检查用户输入的值是否小于或等于零。如果是，则输出 "Brrrr, it's really cold!"。否则，如果输入大于零，则代码输出 "At least it's not freezing!"。

![](img/140ffc487d82ceeb0aea36a604da7885_132_3.png)

### 步骤 9

最后，如果用户输入值 -10000，do... while 循环终止，屏幕上会显示友好的 "Good bye"。

![](img/140ffc487d82ceeb0aea36a604da7885_132_4.png)

### 步骤 10

正确使用 if 语句非常强大。只需记住，如果条件为真，则代码执行花括号内的内容。否则，它会继续执行。看看你还能用 if 和循环组合想出什么别的东西。

![](img/140ffc487d82ceeb0aea36a604da7885_132_5.png)

## if... else 语句

在代码中使用 if 语句有一种更好的方法，即 if... else if... else，其工作方式与标准 if 语句非常相似。如果布尔表达式为真，则执行花括号内的代码。否则，则使用下一组花括号内的代码。

### 如果是，否则不是

在 if... else 语句中，根据结果可以执行两段代码。一旦你习惯了它的结构，就很容易理解。

### 步骤 1

首先新建一个 C++ 文件并输入标准头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_133_0.png)

### 步骤 2

让我们扩展上一页 if 语句中的代码：

```cpp
{
int num = 1;
if ( num < 30 )
cout << "The number is less than 30!" <<
endl;
else
cout << "The number is greater than 30!"
<< endl;
}
return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_133_1.png)

### 步骤 3

代码的第一行创建了名为 num 的整数并将其值设为 1。if 语句检查 num 的值是否小于 30，如果是，则向控制台输出 "The number is less than 30"。

```cpp
if ( num < 30 )
{
    cout << "The number is less than 30!" << endl;
}
```

### 步骤 4

if 的 else 伙伴检查数字是否大于 30，如果是，则向控制台显示 "The number is greater than 30!"；最后，代码圆满终止。

```cpp
else
{
    cout << "The number is greater than 30!" << endl;
}
```

### 步骤 5

你可以更改代码中 num 的值，也可以通过要求用户输入一个值来改进代码：

```cpp
{
int num;
cout << "Enter a number: ";
cin >> num;
if ( num < 30 )
{
    cout << "The number is less than 30!" <<
    endl;
}
else
{
    cout << "The number is greater than 30!"
    << endl;
}
return 0;
}
```





### STEP 6

代码的工作方式与你预期的一样，用户输入了一个数字，但如果你想在用户输入数字 30 时显示某些内容，该怎么办？试试这个：

```
{
 int num;
 cout << "Enter a number: ";
 cin >> num;
 if ( num < 30 )
 {
 cout << "The number is less than 30!" <<
 endl;
 }
 else if ( num > 30 )
 {
 cout << "The number is greater than 30!"
 << endl;
 }
 else if ( num == 30 )
 {
 cout << "The number is exactly 30!" <<
 endl;
 }
 return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_134_0.png)

### STEP 7

代码中新增的内容被称为嵌套 if...else 语句。这允许你检查多个条件。在这种情况下，如果用户输入的数字小于 30、大于 30 或正好是 30，会向他们呈现不同的结果。

![](img/140ffc487d82ceeb0aea36a604da7885_134_1.png)

### STEP 8

你可以再进一步，创建一个双人猜数字游戏。首先创建变量：

```
int num, guess, tries = 0;
cout << "****** Two-player number guessing game
****** << endl;
cout << "\nPlayer One, enter a number for
Player Two to guess: " << endl;
cin >> num;
cout << string(50, '\n');
```

### STEP 9

The cout << string(50, '\n') 行会清除屏幕，这样玩家二就看不到输入的数字了。现在你可以创建一个 do...while 循环，并结合 if...else：

```
do {
cout << "\nPlayer Two, enter your guess: ";
cin >> guess;
tries++;
if (guess > num)
{
cout << "\nToo High!\n" << endl;
}
else if (guess < num)
{
cout << "\nToo Low!\n" << endl;
}
else if (guess == num)
{
cout << "Well done! You got it in " <<
tries << "guesses!" << endl;
}
} while (guess != num);
return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_134_2.png)

### STEP 10

找一位第二位玩家，然后构建并运行代码。玩家一输入要猜的数字。玩家二然后猜测所需的次数，直到猜中正确数字。想增加难度吗？也许可以使用小数。

![](img/140ffc487d82ceeb0aea36a604da7885_134_3.png)

## 使用代码

![](img/140ffc487d82ceeb0aea36a604da7885_135_0.png)

到现在，你应该已经掌握了在 Python 和 C++ 中编程的基本构建块。你可以创建代码、存储数据、向用户提问、为他们提供选择，并重复函数直到条件成立并提供正确的输出。接下来呢？

本最终部分将探讨 Python 和 C++ 初学者常见的一些编程错误，以及你可以转向哪里来继续你的编程冒险。

- 138 Common Coding Mistakes
- 140 Beginner Python Mistakes
- 142 Beginner C++ Mistakes
- 144 Where Next?

## 常见编程错误

当你开始做一件新事物时，难免会犯错误，这纯粹是由于缺乏经验，而这些错误本身就是伟大的老师。然而，即使是专家也会偶尔出错。关键是尽可能从中吸取教训。

### X=MISTAKE, PRINT Y

程序员需要注意的陷阱有很多，远多于此处所能列举的。能够识别错误并修复它，就是你开始进入更高级领域的时候。

### SMALL CHUNKS

能像《黑客帝国》电影中的尼奥那样工作该多好。只需提出请求，你的操作员就将知识加载到你的记忆中，你就能立刻对该主题了如指掌。遗憾的是，我们做不到。第一个主要陷阱是有人试图学习太多、太快。所以，要分小块学习编程，并花时间。

![](img/140ffc487d82ceeb0aea36a604da7885_137_0.png)

### EASY VARIABLES

为变量进行有意义的命名是消除常见编程错误的必然条件。使用字母表中的字母没问题，但当代码指出 x 变量有问题时会发生什么呢？给变量命名为 lives、money、player1 等等并不困难。

```
1 var points = 1023;
2 var lives = 3;
3 var totalTime = 45;
4 write("Points: " + points);
5 write("Total Time: " + totalTime);
6 write("Total Time: " + totalTime + " secs");
7 write("Your Total Score is: " + totalScore);
8 var totalScore = 0;
9 write("Your Total Score is: " + totalScore);
```

### //COMMENTS

使用注释。这是一个简单的概念，但对代码进行注释在你下次查看时可以节省很多问题。插入注释行可以帮助你快速浏览导致问题的代码部分；如果你需要审查一段旧代码，这也很有用。

```
53 orig = 4;
54 target = 2;
55 ...
56 #endif
57 if (n == 0)
58 return;
59 ...
60 // loop unrolling...
61 ...
62 ...
63 // (n & -3) is the greatest multiple of 4 <= n
64 // In the while loop ahead, orig will move 4 or
65 // increments (4 elements of 2 bytes).
66 // The following code is not falling over
67 char const *const end = orig + ((n & -3) << 1);
68 ...
69 // See if we're aligned for writing in
70 #if defined __GNUC__ || defined __GNUC__
71 #if defined __amd64__ || defined __x86_64__
```

### PLAN AHEAD

虽然一大早醒来决定编写一个经典文本冒险游戏很棒，但如果没有一个好的计划，这并不总是实际可行的。小段代码可以在不经过太多思考和规划的情况下编写，但更长、更深入的代码需要一个良好的工作计划来遵循，并帮助解决错误。

![](img/140ffc487d82ceeb0aea36a604da7885_137_1.png)

### USER ERROR

用户输入往往是代码中令人瘫痪的错误。例如，当用户本应输入年龄数字，却输入了字母。用户往往可以向输入中输入大量内容，导致某些内部缓冲区溢出，从而使代码崩溃。注意那些用户输入，并清楚地说明你需要他们提供什么。

```
Enter an integer number
abcdefg
You have entered wrong input
You have entered wrong input
You have entered wrong input
You have entered wrong input
abcdefg12121212
You have entered wrong input
1232323232323243243243
You have entered wrong input
12
You have entered wrong input
the number is: 12
Process returned 0 (0x0)   execution time : 21.495 s
Press any key to continue.
```

![](img/140ffc487d82ceeb0aea36a604da7885_138_0.png)

### BACKUPS

始终备份你的工作，并为所做的任何更改准备第二个备份。如果有良好的备份可以回滚，那么当出问题时，错误是可以纠正的。从你中断的地方开始，比从头再来要容易得多。

![](img/140ffc487d82ceeb0aea36a604da7885_138_1.png)

### RE-INVENTING WHEELS

你很容易花几天时间试图弄明白一段代码以实现给定结果，这令人沮丧且往往浪费时间。虽然自己解决问题同样有成就感，但通常相同的代码在互联网上的某个地方。不要试图重新发明轮子，先看看是否有人已经做过了。

![](img/140ffc487d82ceeb0aea36a604da7885_138_2.png)

### SECURE DATA

如果你正在编写处理用户名和密码或其他此类敏感数据的代码，请确保数据不是明文。学习如何创建一个函数来加密敏感数据，然后进入一个可以传输或存储它的例程，以防有人能够查看它。

![](img/140ffc487d82ceeb0aea36a604da7885_138_3.png)

### HELP!

寻求帮助是我们大多数人过去都曾挣扎过的事情。我们请求帮助的人会嘲笑我们吗？我是在浪费每个人的时间吗？有人默默忍受是一个常见的错误。但是，只要你以正确的方式提问，遵守任何论坛规则并保持礼貌，你的问题就不愚蠢。

![](img/140ffc487d82ceeb0aea36a604da7885_138_4.png)

### MATHS

如果你的代码进行多次计算，则需要确保其背后的数学是可靠的。有成千上万的例子表明，程序基于糟糕的数学编码提供了错误的数据，这可能会产生灾难性的影响，具体取决于代码设定的功能。简而言之，仔细检查你的代码方程。

```
set /a hours=1
set /a mins=1
set /a secs=1
set /a hours1=%hours% * 60 * 60
set /a mins1=%mins% * 60
set /a total=%hours1% + %mins1% + %secs%
echo %total%
pause
set /a days=%total% / 86400
set /a hours2=%total% %% 86400 / 3600
set /a mins2=%total% %% 3600 / 60
set /a secs2=%total% %% 60
echo %days% days %hours2% hours %mins2% minutes %secs2% seconds
pause
```





## Python 初学者常见错误

Python 是一门相对容易上手的语言，初学者有充足的空间找到编程的感觉。然而，与其他任何编程语言一样，很容易犯一些常见错误，这些错误会导致你的代码无法运行。

### DEF 初学者(MISTAKES=10)

以下是大多数初学者容易犯的十个常见 Python 编程错误。能够识别这些错误将在未来为你省去许多麻烦。

### 版本

为了增加初学者进入编程时已经面临的困惑，Python 有两个可供下载和使用的活跃语言版本。有 Python 2.7.x 版本和 Python 3.6.x 版本。3.6.x 版本是最新的，也是我们推荐开始学习的版本。但是，2.7.x 版本的代码并不总是与 3.6.x 版本的代码兼容，反之亦然。

![](img/140ffc487d82ceeb0aea36a604da7885_139_0.png)

### 缩进、制表符和空格

Python 在显示代码时使用精确的缩进。缩进表示该部分的代码是前一条语句的一部分，而不是与代码的其他部分相关联的内容。使用四个空格来创建缩进，而不是 Tab 键。

```
>>> four == 4
True
>>> if four == 4:
...     print 'four'
...     print 'hello'
...     print 'there'
  File "<stdin>", line 4
    print 'there'
        ^
IndentationError: unexpected indent
>>> 
>>> if four == 4:
...     print 'four'
...     print 'hello'
... print 'there'
  File "<stdin>", line 5
    print 'there'
        ^
IndentationError: unexpected indent
>>> 
>>> if four == 4:
...     print 'four'
...     print 'hello'
...     print 'there'
... 
four
hello
there
>>> 
```

### 互联网

每个程序员都曾在某个时候上网复制一些代码插入到自己的程序中。使用他人代码本身没有问题，但在盲目地在自己的电脑上运行之前，你需要知道代码的工作原理及其功能。

![](img/140ffc487d82ceeb0aea36a604da7885_139_1.png)

### 注释

我们再次提到注释。它是编程中一个极其重要的因素，即使你是唯一会查看代码的人，你也需要添加注释来说明发生了什么。这个函数是你丢掉一条生命的地方吗？写个注释来帮助你，或任何其他人，了解发生了什么。

```
## set up pygame
pygame.init()

## set up the window
WINDOWWIDTH = 500
WINDOWHEIGHT = 500
windowSurface = pygame.display.set_mode((WINDOWWIDTH, WINDOWHEIGHT), 0, 32)
pygame.display.set_caption('Hello world!')

## set up movement variables
moveLeft = False
moveRight = False
moveUp = False
moveDown = False

## set up direction variables
DOWNLEFT = 1
```

## 计数循环

请记住，在 Python 中，循环不会计算你在 range 中指定的最后一个数字。因此，如果你希望循环从 1 计数到 10，则需要使用：

```
n = list(range(1, 11))
```

这将返回 1 到 10。

![](img/140ffc487d82ceeb0aea36a604da7885_140_0.png)

## 冒号

初学者常忘在结构化语句末尾添加冒号，例如：

```
class Hangman:
    def guess(self, letter):
```

诸如此类。冒号是分隔代码的标志，并创建随后代码所属的缩进。

![](img/140ffc487d82ceeb0aea36a604da7885_140_1.png)

## 区分大小写

Python 是一种区分大小写的编程语言，因此你需要检查分配的任何变量。例如，`Lives=10` 是一个与 `lives=10` 不同的变量，在代码中调用错误的变量可能会产生意外结果。

![](img/140ffc487d82ceeb0aea36a604da7885_140_2.png)

## 运算符

使用错误的运算符也是常见的错误。例如，在对两个值进行比较时，你需要使用相等运算符（双等号，==）。使用单个等号（=）是赋值运算符，它将值赋给变量（例如，lives=10）。

![](img/140ffc487d82ceeb0aea36a604da7885_140_3.png)

## 括号

每个人都会忘记在语句末尾添加应该包含的那个额外括号。Python 依赖于程序具有相同数量的闭合括号和打开括号，因此代码中的任何错误都可能是由于你忘记数括号造成的；包括方括号。

![](img/140ffc487d82ceeb0aea36a604da7885_140_4.png)

## 操作系统

为多个平台编写代码很困难，尤其是当你开始使用操作系统的外部命令时。例如，如果你的代码需要清除屏幕，那么在 Windows 上你会使用 `cls`。而在 Linux 上，你需要使用 `clear`。你需要通过捕获错误并发出替代命令来解决这个问题。

![](img/140ffc487d82ceeb0aea36a604da7885_140_5.png)

## C++ 初学者常见错误

C++ 开发者可能会遇到许多陷阱，尤其是因为这是一门更复杂且往往不宽容的语言，难以掌握。初学者需要一步步学习 C++，并在继续之前消化所学内容。

### VOID(C++, 错误)

诚然，不仅仅是 C++ 初学者会犯我们在这些页面上概述的那种错误，即使是经验丰富的程序员也难免偶尔出差错。以下是一些应尽量避免的常见问题。

### 未声明的标识符

一个常见的 C++ 错误，坦白说也是大多数编程语言的常见错误，就是当你尝试输出一个不存在的变量时。在屏幕上显示 x 的值没问题，但前提是你已经告诉编译器 x 的初始值是什么。

![](img/140ffc487d82ceeb0aea36a604da7885_141_0.png)

### STD 命名空间

在代码中引用标准库对初学者来说很常见，但如果你漏掉了语句中的 `std::` 元素，代码在编译时会出错。你可以通过添加以下内容来解决这个问题：

```cpp
using namespace std;

#ifdef __INCLUDE_PART__
#include <iostream>
using namespace std;

int main()
{
    int a, b, c, d;
    a=10;
    b=20;
    c=30;
    d=40;

    cout << a, b, c, d;
}
```

### 分号

请记住，C++ 程序的每一行都必须以分号结尾。如果没有，编译器会将缺少分号的行视为与下一个分号所在的同一行。这在尝试编译时会造成各种问题，所以不要忘记那些分号。

![](img/140ffc487d82ceeb0aea36a604da7885_141_1.png)

### GCC 或 G++

如果你在 Linux 上编译，无疑会遇到 gcc 和 g++。简而言之，gcc 是 GNU 编译器集合（或曾经被称为 GNU C 编译器），而 g++ 是编译器的 Gnu++（C++ 版本）。如果你在编译 C++，则需要使用 g++，因为会使用不正确的编译器驱动程序。

![](img/140ffc487d82ceeb0aea36a604da7885_141_2.png)

## 注释（再次）

确实，从不在代码中添加注释的错误又一次出现。如前所述，代码中缺乏可读的标识符会使你自己和其他人都很难回顾代码的工作原理。多使用注释。

![](img/140ffc487d82ceeb0aea36a604da7885_142_0.png)

## 引号

缺少引号是各级用户都容易犯的错误。请记住，引号需要将字符串以及任何要输出到屏幕或文件的内容括起来，例如。大多数编译器错误都是由于代码中缺少引号引起的。

![](img/140ffc487d82ceeb0aea36a604da7885_142_1.png)

## 额外分号

虽然每个 C++ 行末尾都需要分号，但这条规则也有例外。分号需要位于每个完整语句的末尾，但有些代码行并不是完整的语句。例如：

```
#include
<iostream>
using namespace std;
int main()
switch
lines
```

如果听起来令人困惑，不要担心，编译器会告诉你哪里出错了。

![](img/140ffc487d82ceeb0aea36a604da7885_142_2.png)

## 过多的大括号

大括号，或花括号，是代码块周围的开始和结束标记。因此，每个 { 都必须有一个 }。在编写代码时，很容易漏掉或多写其中一个面向的大括号，通常是在文本编辑器中编写代码时，因为 IDE 会自动为你添加它们。

![](img/140ffc487d82ceeb0aea36a604da7885_142_3.png)

## 初始化变量

在 C++ 中，变量默认不会初始化为零。这意味着如果你创建一个名为 x 的变量，那么它可能会被赋予 0 到 18,446,744,073,709,551,616 之间的随机数，这在方程中使用可能会很困难。创建变量时，先给它赋值为零：x=0。

![](img/140ffc487d82ceeb0aea36a604da7885_142_4.png)

## A.OUT

在 Linux 上编译时的一个常见错误是编译后忘记为你的 C++ 代码命名。从终端编译时，你输入：

```
g++ code.cpp
```

这会编译 code.cpp 文件中的代码并创建一个可以用 ./a.out 执行的 .out 文件。但是，如果 a.out 中已经有代码，它会被覆盖。使用：

```
g++ code.cpp -o nameofprogram
```

![](img/140ffc487d82ceeb0aea36a604da7885_142_5.png)





## 接下来何去何从？

编程像大多数学科一样，是一个持续学习的过程。你可能不再将自己视为初学者，但你仍然需要测试代码，学习新技巧和窍门来提高效率，甚至涉足其他编程语言。

## #INCLUDE<继续学习>

你可以做些什么来进一步提升技能，学习新的编程实践，尝试并展示你的代码，甚至开始利用迄今积累的经验去帮助他人？

### 推特

推特并不全是网络喷子和挑衅者，在广为人知的恶言中，也有一些真诚的人，他们非常乐意分享编程知识。我们建议你找到几位你能产生共鸣的人并关注他们。他们经常会发布针对常见编程问题的绝佳技巧、窍门和修复方法。

![](img/140ffc487d82ceeb0aea36a604da7885_143_0.png)

### 开源项目

寻找你感兴趣的开源项目，并主动提出贡献代码，使其保持活跃和更新。有数百万个项目可供选择，联系其中几个，看看他们在哪些方面需要帮助。这可能只是一次小的代码更新，但对于程序员来说，这是一项崇高的事业。

![](img/140ffc487d82ceeb0aea36a604da7885_143_1.png)

### 继续编程

如果你已经相当精通 Python，那么可以将注意力转向 C++ 甚至 C#。仍要保持 Python 技能，但学习一门新的编程语言能让大脑保持活跃，并让你了解另一个社区及其不同的做事方式。

![](img/140ffc487d82ceeb0aea36a604da7885_143_2.png)

### 分享技能

在编程和开发知识网站（如 StackExchange）上更加活跃。如果你有能力开始并帮助他人，这不仅会让你感觉很好，而且通过与其他成员互动，你自己也能学到很多东西。

![](img/140ffc487d82ceeb0aea36a604da7885_143_3.png)

## 移动端开发

移动市场是测试你的编程技能并展示你创建的任何游戏或应用的绝佳场所。如果你的应用不错，谁知道呢，它可能就是下一个在应用商店上架的伟大产品。尽管如此，这仍然是一次良好的学习经历，值得考虑。

![](img/140ffc487d82ceeb0aea36a604da7885_144_0.png)

## 作品集

如果你学习编程是为了将来找开发者工作，那么值得开始建立一个在线代码作品集。查看招聘启事，了解他们需要哪些技能，然后利用这些技能学习并编写一些作品，加入到作品集中。申请工作时，附上作品集链接。

![](img/140ffc487d82ceeb0aea36a604da7885_144_1.png)

## 在线学习

在线课程是提升编程技能的好去处，即使你要从初级水平重新开始。通常，在线课程遵循严格的编码规范，因此如果你是自学成才，那么值得看看其他开发者如何组织他们的代码，以及什么被认为是可接受的。

![](img/140ffc487d82ceeb0aea36a604da7885_144_2.png)

## 教授编程

你会教学吗？如果你的编程技术非常精湛，可以考虑联系学院或大学，看看他们是否需要编程语言教师，或许是兼职或晚间课程。如果不想教学，那么可以考虑创建自己的 YouTube 编程频道。

![](img/140ffc487d82ceeb0aea36a604da7885_144_3.png)

## 分享代码

开始分享吧，即使你觉得自己的代码不够好。你收到的批评、建议和评论能帮助你解决代码中的任何问题，并将它们全部加入你的检查清单。或者，你的代码可能非常出色，但除非你分享它，否则你永远不会知道。

![](img/140ffc487d82ceeb0aea36a604da7885_144_4.png)

## 硬件项目

参与硬件项目是与他人验证代码并向其他贡献者学习的绝佳资源。许多开发板都有针对硬件项目的招募帖子，供程序员申请，使用独特的代码来充分发挥正在设计的硬件性能。

![](img/140ffc487d82ceeb0aea36a604da7885_144_5.png)

## 想要掌控你的电脑？

那么现在就不要错过我们在 Readly 上的全新 Windows 11 电脑杂志！

全新必备游戏、应用和小工具评测！

## Windows 用户

掌控你的电脑

第二期 2022年6月 | 100% 独立

## 你的社交账号安全吗？

保护你的数据和自身安全！

Windows 11 深度解析 发现新功能与特性

## 包含超过 311 条顶级技巧和指南

让你有所微笑

摄影师聚焦！

伸出援手，观察他人

是时候扔掉你的手机了！

它们和你记忆中一样好吗？

经典复古应用评测？

![](img/140ffc487d82ceeb0aea36a604da7885_146_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_1.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_2.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_3.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_4.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_5.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_6.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_7.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_8.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_9.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_10.png)

![](img/140ffc487d82ceeb0aea36a604da7885_146_11.png)

## 想要掌控你的 Mac？

那么现在就不要错过我们在数字平台上的全新 Mac & MacBook 杂志！

## 内含全新必备评测！查看我们精选的最佳应用和小工具

## 掌控你的 Mac + MacBook Mac 用户

第二期 2022年6月 | 100% 独立

## 超级强大的工作室

这是终极 Mac 吗？我们的专家深入探究 Mac Studio，看看炒作是否名副其实！

## 完美图片

使用你的 Mac 将摄影提升到新水平。

## 包含超过 285 条顶级技巧和指南

![](img/140ffc487d82ceeb0aea36a604da7885_147_0.png)

### 突破 Apple App Store 的限制

了解如何下载和安装非官方应用

### 你的 Mac 上的密码有多安全？

确保你的个人数据在线上保持安全

### 如何在你的设备上使用 Apple Pencil

了解如何在 Mac 上使用 Apple 的核心设备

