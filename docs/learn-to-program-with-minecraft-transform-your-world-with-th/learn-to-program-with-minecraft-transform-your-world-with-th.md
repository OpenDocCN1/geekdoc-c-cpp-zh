# Minecraft 编程入门指南：Python 的力量 改变你的世界





致那些阅读本书早期草稿、使用我的配方卡并参加我演讲和研讨会的无数成人和儿童：非常感谢你们的热情和支持。这本书是为你们而写。

## 关于作者

Craig Richardson 是一名软件开发人员和 Python 教育工作者。他曾在 Raspberry Pi Foundation 工作，教授过高中计算机课程，并主持过许多关于使用 Minecraft 进行 Python 编程的研讨会。

## 关于技术审稿人

John Lutz 是新奥尔良公立学校系统的一名数学教师，他还在那里教授 Scratch、Arduino 机器人和 3D 打印等课外课程。他试点了学校的计算机科学课程，该课程不断发展并吸引聪明的新人投身编程。自协助本书以来，John 正在开发一个 Python 程序，该程序将永远摧毁他 Minecraft 世界中的所有婴儿僵尸。

## 致谢

衷心感谢 No Starch Press 的优秀人员——Riley Hoffman、Hayley Baker、Tyler Ortman 和 Jennifer Griffith-Delgado，以及非常敬业的技术审稿人 John Lutz。

感谢 David Whale 和 Martin O'Hanlon，在我遇到技术问题时他们提供了巨大帮助。我也要感谢 Mojang 免费发布 Minecraft: Pi Edition（其中包含了 Minecraft Python API 的原始实现）。没有那些将业余时间奉献给 Spigot 和 CanaryMod 的人，这本书就不可能完成。同样，感谢那些将 Minecraft API 更新到 Python 3 的优秀人员，以及为 Raspbian 工作的 Alex Bradbury。

如果你遇到 David Whale、Matthew Timmons-Brown、David Honess、Rachel Rayns、Andrew Robinson 或 Jenny Brennan，请为他们鼓掌，感谢他们在 Minecraft 和 Python 工作坊中的帮助。同样，请为 Tim Richardson、Michael Horne、Alan O'Donohoe 和 Laura Dixon 鼓掌，感谢他们组织活动，帮助这些工作坊在全国范围内接触到年轻人。

没有 Brian Cortell，使用 Flask 的 Minecraft 任务会枯燥得多。Charlotte Godley 借给我她的 Mac，让我能够编写本书的 Mac 安装说明，为此她提供了巨大帮助。

最后，感谢我的朋友、家人和同事，在我各个留胡子隐居的阶段，始终感谢你们的支持。

## 简介

![](img/2b5b059d88b6dd261650731fcdce517a_19_0.png)

欢迎阅读 *使用 Minecraft 学习编程*！在本书中，你将学习如何使用一种名为 Python 的编程语言编写程序，来控制你 Minecraft 世界中发生的事情。你将了解编程的工作原理，然后利用所学知识用代码创建建筑、编写小游戏，并将枯燥的 Minecraft 物品转化为令人兴奋的新玩具。读完本书后，你应该具备将所有最疯狂的想法变为现实所需的技能。

编程富有创造力和想象力，就像 Minecraft 一样。凭借本书所学的技能，你将能够制作各种各样的东西（如游戏、应用程序和实用工具），而不仅仅是使用 Minecraft 的程序。这是你成为一名出色的程序员和 Minecraft 大师旅程的第一步！

## 为什么要学习编程？

学习编程的主要原因之一是它教会你如何解决问题。你会发现如何将大问题分解为更小的部分，使其更容易处理。你尝试解决的许多问题都需要你以创造性的方式思考并测试不同的想法。

编程的另一个好处是，它教会你逻辑思考，以便更好地理解和规划程序的结构和流程。即使你不在处理计算机代码，解决问题、创造力和逻辑思考也是值得拥有的宝贵技能。

编程职业也非常有回报。每天你都能为问题提出创造性的解决方案。即使你不选择成为程序员，编程作为一项爱好也很有趣且令人愉快。事实上，我最初是将编程作为爱好，这最终让我获得了一份全职工作。

最重要的是，编程非常有趣！没有什么比看到你创建的程序做出酷炫的事情更令人满意的了！

## 为什么选择 Python？

那么，为什么你应该使用 Python 学习编程呢？Python 是任何初学者的绝佳第一门语言。它易于读写，并且功能强大，足以创建真正的计算机程序。Python 是世界上最流行的编程语言之一！

## 为什么选择 Minecraft？

Minecraft 非常受欢迎，因为它既有趣又富有创造力。在你的 Minecraft 世界中，你对创造的内容拥有完全的自由。你可以让想象力自由驰骋。通过将 Minecraft 与你自己的 Python 程序相结合，你可以对 Minecraft 拥有更多控制权，并释放更多创造力。你将能够做到一些仅凭 Minecraft 本身无法实现的事情（例如在几秒钟内建造一座巨大的建筑）。

有时开始编程很困难，因为你必须学习一堆不做任何有趣事情的代码。但通过结合 Python 和 Minecraft，你将能够立即在 Minecraft 世界中看到你出色程序的结果。

## 本书包含什么？

每一章都专注于一个 Python 概念。随着你逐章深入，你将在 Python 编程知识的基础上不断构建。每一章都包含 Python 工作原理的解释、展示 Python 实际应用的示例以及 Minecraft 任务。在任务中，你将编写与 Minecraft 交互的程序。我会为你提供一些骨架代码，其余的空白部分和程序的完成将由你来填补。

因此，你将培养任何程序员都必不可少的解决问题的能力。

让我们回顾一下你将在每一章中探索的内容。

- 第 1 章：为你的冒险做好准备，帮助你设置 Python 和 Minecraft，以便你准备好继续前进并开始编程！
- 第 2 章：使用变量传送，教你如何通过操作变量瞬间传送你的玩家。你将学习变量以及它们如何在程序中记住数据。你甚至可以利用你的炫酷传送技能，在你的世界中进行一次神奇的传送之旅。
- 第 3 章：使用数学快速建造和远距离旅行，向你展示如何使用数学来赋予自己超能力，并以超快的速度构建你的作品。你想在不到一秒钟内建造一座 Minecraft 房子吗？数学运算符可以帮助你做到这一点。你想在空中超高跳跃吗？数学运算符会支持你！
- 第 4 章：使用字符串聊天，你将学习关于字符串的所有知识来制作交互式聊天。在编程中，字符串表示文本。你将学习如何编写 Minecraft Python 程序，向你和你的玩家传递消息。
- 第 5 章：使用布尔值判断真假，教你如何使用布尔值和逻辑，使你的程序能够回答问题。换句话说，你将能够让程序告诉你某事是真是假。你的 Minecraft Python 程序可以回答各种问题：我在水下吗？我在树上吗？我靠近我的房子吗？
- 第 6 章：使用 if 语句制作小游戏，将布尔逻辑提升到新水平。使用 if 语句，你将学习如何创建基于给定数据做出决策的程序。你是否曾希望在 Minecraft 中将某个方块放在某个位置时打开一条秘密通道？你可以使用 if 语句来实现！
- 第 7 章：使用 while 循环举办舞会和花车游行，向你展示一种非常酷的方法，使用循环让程序重复。你将能够自动化代码来实现惊人的事情。例如，想象一条跟随玩家的花路，或者一个闪烁不同颜色的神奇舞池。这些是我最喜欢展示给别人的程序。
- 第 8 章：函数赋予你超能力，你将学习如何使用函数瞬间建造整片森林和城市。你还将学习如何通过重用程序的部分来让你的编程生活更轻松。
- 第 9 章：使用列表和字典击打物体，你将学习如何使用列表制作小游戏。列表是一个强大的编程概念，因为它们让你在一个地方存储重要信息。你将使用列表让程序记住你用剑击打的所有方块，并通过几行额外的代码，将其变成一个小游戏。相当不错！





- 第 10 章：使用 for 循环的 Minecraft 魔法将向你展示如何使用 for 循环构建金字塔等结构。你甚至可以使用 for 循环绘制像素艺术或复制你的 Minecraft 建筑。你可以建造一座宏伟的雕像，然后复制它来创建一整支雕像大军！
- 第 11 章：使用文件和模块保存和加载建筑，你将使用程序创建和编辑文件以保存你构建的对象，然后将其加载到不同的游戏世界中。换句话说，你将把建筑转换为可以随处转移的文件。你想保存你建造的那座令人难以置信的豪宅吗？没问题！使用文件，你将能够保存它，并在你去的任何地方加载它。
- 第 12 章：使用面向对象编程变得高级介绍了一些高级主题：类、对象和继承。当你完成本章后，你将成为 Python 大师。在任务中，你将从构建建筑的一些代码开始。然后你将使用类、对象和继承，只需几行额外的代码就能轻松构建副本和变体，例如村庄和旅馆。
- 方块 ID 速查表是一份方便的参考，列出了你可以在程序中使用的 Minecraft 方块 ID。

## 在线资源

本书的所有代码和资源均可在其配套网站 https://www.nostarch.com/pythonwithminecraft/ 上获取。如果你卡住了，想要查看解决方案——或者想要修改代码来创建你自己的精彩程序，请下载 Minecraft 任务的代码！你也可以下载设置文件——我将在第 1 章中带你完成设置。

## 让冒险开始！

我希望你和我一样迫不及待地想要开始。我真的很享受编写这本书以及制作所有将帮助你学习编程的 Minecraft 任务。让我们开始吧！

# 1 为你的冒险做准备

![](img/2b5b059d88b6dd261650731fcdce517a_23_0.png)

在你开始为 Minecraft 世界制作酷炫的 Python 程序之前，你需要在计算机上设置 Minecraft、Python 和其他一些东西。在本章中，我将向你展示如何安装和运行所有必需的软件。

你可以在 Windows PC 或 Mac 上使用 Minecraft，或者在 Raspberry Pi 计算机上使用 Minecraft: Pi Edition。如果你使用的是 Windows PC，请继续阅读。如果你使用的是 Mac，请翻到第 11 页的“设置你的 Mac”。如果你使用的是 Raspberry Pi，请翻到第 18 页的“设置你的 Raspberry Pi”。

**注意** 有关其他平台和这些说明的更新信息，请访问 https://www.nostarch.com/pythonwithminecraft/。

## 设置你的 Windows PC

你需要安装五样东西，以便可以使用 Python 控制 Minecraft：

- Minecraft
- Python 3
- Java
- Minecraft Python API
- Spigot Minecraft Server

在本节中，我将指导你在计算机上安装每一样东西。让我们从 Minecraft 开始。

## 安装 Minecraft

如果你已经拥有 Minecraft 并且已在 PC 上安装了最新版本，请跳至第 3 页的“安装 Python”。如果你不确定是否拥有最新版本的 Minecraft，请按照本节中的步骤安装最新版本。

如果你还没有拥有该游戏，可以从官方 Minecraft 网站 https://minecraft.net/ 购买一份副本。你可能需要找个大人帮你办理！记住你购买 Minecraft 时使用的用户名和密码——稍后登录时需要用到。

购买 Minecraft 后，按照以下步骤在 PC 上安装 Minecraft：

1. 访问 https://minecraft.net/download。
2. 在“适用于 Windows 的 Minecraft”部分下，找到 Minecraft.msi 链接并单击它以下载。如果系统提示你保存或打开文件，请选择“保存文件”。
3. 等待文件下载完成，然后打开它。如果弹出对话框询问你是否要运行此文件，请单击“运行”。别担心，我们知道这个文件是安全的！
4. 当 Minecraft 安装向导打开时，单击“下一步”。然后再次单击“下一步”。然后单击“安装”。
5. 系统可能会询问你是否要安装 Minecraft。当然要！单击“是”。等待片刻，让 Minecraft 安装。我在游戏安装时倒了一杯水，吃了一块饼干。
6. 安装完成后，单击“完成”。

Minecraft 现在应该已安装。

你知道什么是个好主意吗？当然是玩 Minecraft。花几分钟时间让它运行起来：

1. 要打开 Minecraft，请单击 **开始菜单**（或按键盘上的 Windows 键），在程序列表中找到 Minecraft，然后单击图标。
2. Minecraft 将启动并可能安装更新。
3. 接下来将打开登录窗口。输入你购买 Minecraft 时使用的用户名和密码，然后单击 **登录**。
4. 单击 **游玩**。Minecraft 在打开之前会再下载几个更新。
5. 最后，单击 **单人游戏** ▶ **创建新世界**。随意为你的世界命名，然后单击 **创建新世界**。世界将生成，你可以随心所欲地畅玩。

玩得开心！如果你以前从未玩过 Minecraft，试着玩一会儿，直到你的 Minecraft 世界天黑。当心怪物！请注意，当你将 Minecraft 与 Python 一起使用时，你将使用多人游戏世界，这将与这个世界不同。我们将在第 7 页的“运行 Spigot 和创建游戏”中介绍这一点。

回到工作！是时候安装 Python 了。要从 Minecraft 中释放光标，只需按键盘上的 `esc`。在继续其余安装之前，请先关闭 Minecraft。

## 安装 Python

Python 是你将在本书中学习的编程语言。现在就安装它。

1. 访问 http://www.python.org/downloads/。
2. 单击标记为 **下载 Python 3.5.0** 的按钮。（这是撰写本书时 Python 3 的最新版本，但你可能会看到更高版本。安装最新版本。）
3. Python 将开始下载。如果系统提示你在保存或打开文件之间进行选择，请选择 **保存文件**。
4. 安装程序下载完成后，单击它。如果弹出对话框询问你是否要运行该文件，请单击 **运行**。
5. 当安装程序打开时，选择 **将 Python 3.5 添加到 Path** 复选框，如图 1-1 底部所示。然后单击 **立即安装**。

![](img/2b5b059d88b6dd261650731fcdce517a_26_0.png)

图 1-1：确保你选择了将 Python 3.5 添加到 Path。

6. 对话框可能会询问你是否允许程序在计算机上安装软件。单击 **是**，然后等待 Python 安装。我在安装时站起来关上了窗户，等我坐下时安装已经完成了。

7. 单击 **完成**。Python 现在已安装。

## 安装 Java

现在 Minecraft 和 Python 都已安装，你需要设置它们以便相互通信。你将使用一个名为 Spigot 的程序来实现这一点，但为了让 Spigot 工作，你首先需要确保计算机上已安装 Java。现在就来做。首先，检查 Java 是否已安装：

1. 单击 **开始菜单**（或按键盘上的 Windows 键），并在搜索框中输入 **cmd**。打开名为 cmd 的程序。
2. 你将看到一个黑色背景的窗口和一个提示符（我的显示为 `C:\Users\Craig>`）。在提示符处，输入 **java -version** 并按 ENTER。
3. 如果你看到类似图 1-2 中的消息，则 Java 已安装。跳至第 6 页的“安装 Minecraft Python API 和 Spigot”。
4. 如果你看到一条消息，说 Java 未被识别，请按照以下说明进行安装。

![](img/2b5b059d88b6dd261650731fcdce517a_27_0.png)

图 1-2：输入 java -version 命令后，我可以看到 Java 已安装。

要安装 Java，请按照以下步骤操作：

1. 访问 http://www.java.com/en/download/。
2. 单击“免费下载 Java”按钮。然后单击“同意并开始免费下载”按钮。
3. 安装程序下载完成后，单击它。如果弹出对话框询问你是否允许程序对计算机进行更改，请选择“是”。
4. 当安装程序打开时，单击“安装”。
5. 这一点非常重要！如果打开一个页面询问你是否要安装另一个程序，例如 Ask Search App、Yahoo! 搜索栏或其他内容，请取消选中该框，以便不会安装这个额外程序。那只是你不需要的另一个程序。
6. 系统可能会询问你是否要将 Yahoo! 设为主页。你可能不想这样做。选择“不更新浏览器设置”并单击“下一步”。
7. 等待 Java 安装。我在安装前给朋友写了一条简短消息。安装完成后单击“关闭”。

现在让我们检查 Java 是否已正确安装：

1. 单击“开始”菜单，在搜索框中输入 cmd。打开 cmd 程序。
2. 在 cmd 窗口中，在提示符处输入 java -version 并按 ENTER。
3. 如果你看到类似图 1-2 中的消息，则 Java 已正确安装。如果出现错误，提示“Java 不是内部或外部命令，也不是可运行的程序或批处理文件”，则 Java 未正确安装。要解决此问题，请尝试重新安装 Java 并再次运行。如果重新安装后仍出现此错误，请访问 http://www.java.com/en/download/help/path.xml 获取更多信息。





搞定！Java 已经设置完毕，可以运行 Minecraft 服务器了！我们接下来进行这项工作。

## 安装 Minecraft Python API 和 Spigot

接下来，你需要在计算机上安装 Minecraft Python API 和 Minecraft 服务器。

API 是应用程序编程接口的缩写。它允许程序与其他人创建的应用程序进行通信。在此示例中，Minecraft Python API 允许你用 Python 编写的程序与 Minecraft 进行通信。例如，你可以编写一个 Python 程序，使用 API 指示 Minecraft 在游戏中生成一个方块，或更改玩家的位置。

标准的 Minecraft 单人游戏不支持 API。相反，你的程序将与 Minecraft 服务器交互，服务器允许使用 API。Minecraft 服务器主要用于在线，以便多人可以在同一个游戏世界中一起游戏。你也可以在自己的计算机上运行服务器并独自游戏。多人和单人 Minecraft 服务器都允许你将 API 与 Minecraft 一起使用。在本书中，你将在计算机上使用一个名为 Spigot 的单人 Minecraft 服务器。

既然你知道 API 和服务器的作用，让我们在计算机上安装它们。我创建了一个方便的下载，让你可以快速设置这些内容。只需按照以下步骤操作：

- 1. 访问 https://www.nostarch.com/pythonwithminecraft/ 并下载适用于 Windows 的 Minecraft Tools.zip 文件。
- 2. 文件下载完成后，右键单击它并选择“全部提取”。系统会询问你想将提取的文件放在哪里。单击“浏览”按钮，进入“我的文档”文件夹。单击“新建文件夹”按钮，将新文件夹命名为 Minecraft Python。选择该文件夹并单击“确定”。单击“提取”以提取文件。
- 3. 进入“我的文档”文件夹中的 Minecraft Python 文件夹，你应该能看到提取的文件。
- 4. 打开 Minecraft Tools 文件夹。其内容如图 1-3 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_29_0.png)

Figure 1-3: Minecraft Tools 文件夹

- 5. 双击名为 Install_API.py 的文件。这将打开一个新窗口并安装 Minecraft API。如果出现警告消息，请单击“无论如何运行”。
- 6. 安装完成后，按任意键完成。

> 如果出现一条错误消息，指出 pip 无法识别，这意味着你没有正确安装 Python。返回第 3 页的“安装 Python”并重新安装 Python。确保选择标有“将 Python 3.5 添加到路径”的复选框。

Minecraft Python API 和 Minecraft 服务器现已安装。最后一步是运行服务器。我们将在下一节中完成此操作。

## 运行 Spigot 并创建游戏

Spigot 第一次运行时，会为你创建一个 Minecraft 世界。要启动 Spigot，请按照以下步骤操作：

- 1. 进入你的 Minecraft Python 文件夹并打开 Minecraft Tools 文件夹。
- 2. 在 Minecraft Tools 文件夹中，双击 Start_Server 文件。如果出现一条消息询问你是否允许访问，请单击“允许”。
- 3. Spigot 将启动你的 Minecraft 服务器。在 Spigot 为你生成游戏世界时，你会看到一个弹出窗口，里面包含大量文本。当 Spigot 完成后，你的屏幕将如图 1-4 所示。保持此窗口打开。

![](img/2b5b059d88b6dd261650731fcdce517a_29_1.png)

Figure 1-4: Spigot 服务器已就绪

- 4. 打开 Minecraft 并单击“多人游戏”。
- 5. 单击“添加服务器”按钮。
- 6. 在“服务器名称”框中，将服务器命名为 Minecraft Python World，在“服务器地址”框中输入 localhost，如图 1-5 所示。然后单击“完成”。

![](img/2b5b059d88b6dd261650731fcdce517a_30_0.png)

Figure 1-5: 设置服务器

- 7. 双击 Minecraft Python World，Spigot 创建的世界将打开。

让我们快速看看 Spigot 服务器上的新 Minecraft 世界。世界设置为创造模式，因此你可以四处飞行。双击空格键开始飞行。按住空格键会让你飞得更高，按住 SHIFT 键会让你降落到地面。如果你想停止飞行，只需再次双击空格键。

## 使用新世界重新开始

使用服务器创建全新的 Minecraft 世界与在单人模式下创建新世界略有不同。按照以下步骤创建新世界：

- 1. 进入 Minecraft Python 文件夹。右键单击 Minecraft Tools 文件夹并单击“复制”。
- 2. 在 Minecraft Python 文件夹中的任意位置右键单击并单击“粘贴”。这将创建 Minecraft Tools 文件夹的副本，名为 Minecraft Tools - Copy。
- 3. 右键单击 Minecraft Tools - Copy 文件夹并单击“重命名”。我将新文件夹命名为 New World，但你可以随意命名你的文件夹。
- 4. 打开 New World 文件夹（或你命名的任何名称），然后打开 server 文件夹。
- 5. 在 server 文件夹中，选择 world、world_nether 和 world_the_end 文件夹，如图 1-6 所示。按 DELETE 键删除这些文件夹。

![](img/2b5b059d88b6dd261650731fcdce517a_31_0.png)

Figure 1-6: 我已突出显示你需要删除的文件夹。

- 6. 仍在 server 文件夹中，单击 start 文件。（注意，重要的是要单击 server 文件夹内的这个 start 文件，而不是原始的 Start_Server 文件。）这将再次启动服务器并生成一个新世界。
- 7. 现在，当你打开 Minecraft 并打开 Minecraft Python World 时，你将看到一个新生成的世界。

你可以重复此过程创建任意多次新世界。如果你想打开旧世界，仍可以通过单击 Minecraft Tools 文件夹中的 Start_Server 文件来运行它。

要删除世界并用新世界替换它，只需删除要替换的世界文件夹中的 world、world_nether 和 world_the_end 文件夹即可。

## 离线游戏

如果你无法访问 Internet 连接，当你尝试从 Minecraft 游戏连接到 Minecraft 服务器时，会出现错误。你可以通过更改服务器属性来解决此问题。首先，确保已关闭服务器窗口。然后打开 Minecraft Python 文件夹，接着打开 Minecraft Tools 文件夹，再打开 server 文件夹。在文本编辑器（例如 Notepad）中打开 server.properties 文件，并将 online-mode 设置（图 1-7）从 true 改为 false。保存更改。然后返回 Minecraft Tools 文件夹并双击 Start_Server 以再次启动服务器。现在你就可以离线游戏了。

![](img/2b5b059d88b6dd261650731fcdce517a_32_0.png)

Figure 1-7: 将突出显示的设置从 true 改为 false。

## 切换到生存模式

我已将 Minecraft 服务器的默认游戏模式设置为创造模式。在编写和运行 Python 程序时，这会让事情变得更容易，因为你不必担心玩家失去健康、感到饥饿或受到攻击。

但你可能想出于娱乐目的在生存模式下测试一些程序。将服务器从创造模式切换到生存模式，再切换回来，都很容易。

要将服务器从创造模式切换到生存模式，请按照以下步骤操作：

- 1. 打开 Minecraft Tools 文件夹。在该文件夹内打开 server 文件夹。
- 2. 找到 server.properties 文件，并使用文本编辑器（例如 Notepad）打开它。
- 3. 在文件中，找到写有 gamemode=1 的行，并将其更改为 gamemode=0，如图 1-8 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_33_0.png)

Figure 1-8: 我已通过将 gamemode 设置为 0 切换到生存模式。

- 4. 保存文件并关闭它。
- 5. 通过单击 Minecraft Tools 文件夹中的 Start_Server 文件启动服务器。当你加入 Minecraft Python World 游戏时，它现在将处于生存模式。

你可以随时切换回创造模式。只需重复这些步骤，但在步骤 3 中，将 server.properties 文件中的 gamemode=0 改为 gamemode=1。

你的 PC 现已设置完毕！接下来让我们认识 IDLE，你将在那里编写代码。翻到第 20 页的“认识 IDLE”。

## 设置你的 Mac

你需要安装五样东西，以便用 Python 控制 Minecraft：

- Minecraft
- Python 3
- Java 开发工具包
- Minecraft Python API
- Spigot Minecraft 服务器

在本节中，我将指导你在计算机上安装每一项。让我们从 Minecraft 开始。





## INSTALLING MINECRAFT

如果你已经拥有 Minecraft 并在 Mac 上安装了最新版本，请跳至第 13 页的“安装 Python”。如果不确定是否安装了最新版本的 Minecraft，请按照本节中的步骤安装最新版本。

如果你还没有购买该游戏，可以从官方 Minecraft 网站 https://minecraft.net/ 购买一份。你可能需要找个大人帮忙！记住购买 Minecraft 时使用的用户名和密码——稍后登录需要用到。

购买 Minecraft 后，按照以下步骤在 Mac 上安装 Minecraft：

- 1. 访问 https://minecraft.net/download。
- 2. 在“Minecraft for Mac OS X”部分下，找到 Minecraft.dmg 链接并点击下载。（如果“Minecraft for Mac OS X”部分不可见，点击“显示所有平台”。）
- 3. 等待文件下载完成。（我朝窗外看了一会儿）然后打开它。当窗口弹出时，如图 1-9 所示，将 Minecraft 图标拖到“应用程序”文件夹中。

![](img/2b5b059d88b6dd261650731fcdce517a_34_0.png)

图 1-9. 将 Minecraft 图标拖入“应用程序”文件夹以安装。

Minecraft 应该现在已经安装好了。

你知道什么是个好主意吗？当然是玩 Minecraft。花几分钟时间让它运行起来：

- 1. 要打开 Minecraft，点击 Dock 上的 Finder 图标打开文件浏览器。
- 2. 在侧边栏中，点击“应用程序”。
- 3. 在“应用程序”文件夹中找到 Minecraft，如图 1-10 所示。双击它并选择“打开”。
- 4. 系统可能会询问你是否要打开 Minecraft，因为它是从互联网下载的。点击“打开”。
- 5. Minecraft 将启动并可能安装更新。
- 6. 接下来将打开登录窗口。输入购买 Minecraft 时使用的用户名和密码，然后点击“登录”。

![](img/2b5b059d88b6dd261650731fcdce517a_35_0.png)

图 1-10: 在“应用程序”文件夹中找到 Minecraft。

- 7. 点击“游玩”。Minecraft 将下载几个更新，然后打开。
- 8. 最后，点击“单人游戏” > “创建新世界”。为你的世界起个名字，然后点击“创建新世界”。世界将生成，你可以随心所欲地玩。

玩得开心！如果你以前从未玩过 Minecraft，试着玩一会儿，直到你的 Minecraft 世界天黑。小心怪物！请注意，当你将 Minecraft 与 Python 一起使用时，你将使用多人游戏世界，这将与这个世界不同。我们将在第 16 页的“运行 Spigot 和创建游戏”中介绍这一点。回到工作！是时候安装 Python 了。要从 Minecraft 中释放光标，只需按键盘上的 ESC。在继续其余安装之前，先关闭 Minecraft。

## INSTALLING PYTHON

Python 是你将在本书中学习的编程语言。现在就安装它。

- 1. 访问 https://www.python.org/downloads/mac-osx/。
- 2. 点击写着“最新 Python 3 版本 - Python 3.5.0”的链接。（这是撰写本书时 Python 3 的最新版本，但你可能会看到更高版本。安装最新版本。）Python 将开始下载。
- 3. 安装程序下载完成后，点击它。
- 4. 安装程序打开后，点击“继续”三次。系统会要求你同意软件许可协议条款。点击“同意”。
- 5. 点击“安装”，然后等待 Python 安装完成。我等的时候查看了天气预报。
- 6. 点击“关闭”。Python 现在已安装。

## INSTALLING JAVA

既然 Minecraft 和 Python 都已安装，你需要设置它们以便相互通信。你将使用一个名为 Spigot 的程序来实现这一点，但为了让 Spigot 工作，你首先需要在计算机上安装最新的 Java 开发工具包 (JDK)。现在就来做：

- 1. 访问 `http://www.oracle.com/technetwork/java/javase/downloads/index.html` 并点击 **Java 下载** 按钮。
- 2. 选择 **接受许可协议**，然后点击 **Mac OS X x64**。
- 3. 安装程序下载完成后，点击它。
- 4. 安装程序打开后，双击 **安装** 图标。
- 5. 要求输入密码时，输入密码。
- 6. 等待 Java 安装完成。完成后点击 **关闭**。

现在让我们测试一下 JDK 是否安装正确：

- 1. 点击 **系统偏好设置**。
- 2. 你应该在 **系统偏好设置** 下看到 Java 图标，如图 1-11 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_36_0.png)

图 1-11: Java 已安装。

搞定！Java 已设置好，可以运行 Minecraft 服务器了！我们接下来就做这个。

## INSTALLING THE MINECRAFT PYTHON API AND SPIGOT

接下来，你需要在计算机上安装 Minecraft Python API 和 Minecraft 服务器。

API 代表应用程序编程接口。它允许程序与其他人创建的应用程序进行通信。在此示例中，Minecraft Python API 允许你用 Python 编写的程序与 Minecraft 进行通信。例如，你可以编写一个 Python 程序，使用 API 让 Minecraft 在游戏中生成一个方块或更改玩家的位置。

标准的 Minecraft 单人游戏不支持 API。相反，你的程序将与 Minecraft 服务器交互，该服务器允许使用 API。Minecraft 服务器主要用于在线，以便许多人可以在一个游戏世界中一起玩。你也可以在自己的计算机上运行服务器并独自游玩。多人和单人 Minecraft 服务器都允许你将 API 与 Minecraft 一起使用。在本书中，你将在计算机上使用一个名为 Spigot 的单人 Minecraft 服务器。

既然你知道 API 和服务器的作用，让我们将它们安装到你的计算机上。我创建了一个方便的下载，让你可以快速设置这些内容。只需按照以下步骤操作：

- 1. 访问 https://www.nostarch.com/pythonwithminecraft/ 并下载 MinecraftTools Mac.zip 文件。
- 2. 文件下载完成后，打开“下载”文件夹并点击“在 Finder 中显示”。
- 3. 在 Finder 中，按住 Control 键点击该文件并选择“复制 MinecraftTools Mac.zip”。
- 4. 进入“文稿”文件夹，按住 Control 键点击文件夹并选择“新建文件夹”。将新文件夹命名为 MinecraftPython。确保文件夹名称中不包含空格。
- 5. 打开 MinecraftPython 文件夹。按住 Control 键点击文件夹并选择“粘贴项目”。MinecraftTools Mac.zip 文件将被复制到这里。
- 6. 按住 Control 键点击并选择“用打开” > “归档实用工具”。当归档实用工具打开 zip 文件后，你将得到一个名为 MinecraftTools 的新文件夹。
- 7. 打开 MinecraftTools 文件夹。其内容如图 1-12 所示。
- 8. 按住 Control 键点击名为 Install_API.command 的文件并选择“打开”。这将打开一个新窗口。输入你的密码以安装 Minecraft Python API。

注意 如果出现错误，提示 Install_API.command 无法打开，因为它来自分开发者，请点击 **系统偏好设置**，然后点击 **安全性与隐私**。你将看到一条消息，提示“Install_API.command 未打开，因为它来自分开发者。”点击 **无论如何打开**。然后窗口应该会弹出。

![](img/2b5b059d88b6dd261650731fcdce517a_38_0.png)

图 1-12: MinecraftTools 文件夹的内容

- 9. 安装完成后，关闭窗口。

Minecraft Python API 和 Minecraft 服务器现已安装。最后一步是运行服务器。我们接下来就做这个。

## RUNNING SPIGOT AND CREATING A GAME

当 Spigot 第一次运行时，它会为你创建一个 Minecraft 世界。要启动 Spigot，请按照以下步骤操作：

- 1. 进入你的 MinecraftPython 文件夹并打开 MinecraftTools 文件夹。
- 2. 在 MinecraftTools 文件夹中，按住 Control 键点击 Start_Server 文件并选择“打开”。如果出现错误消息，请进入 **系统偏好设置**，然后进入 **安全性与隐私**，点击 **无论如何打开**。
- 3. Spigot 将启动你的 Minecraft 服务器。你会看到一个窗口弹出，里面有一大堆文本，Spigot 正在为你生成游戏世界。完成后，请确保保持此窗口打开。
- 4. 打开 Minecraft 并点击“多人游戏”。
- 5. 点击“添加服务器”按钮。
- 6. 在“服务器名称”框中，输入你的服务器 Minecraft Python World，在“服务器地址”框中，输入 localhost，如图 1-13 所示。然后点击“完成”。
- 7. 双击 Minecraft Python World，Spigot 创建的世界将打开。

让我们快速看看 Spigot 服务器上的新 Minecraft 世界。世界设置为创造模式，因此你可以飞行。双击空格键飞行。按住空格键会让你飞得更高，按住 SHIFT 会让你向地面降落。如果你想停止飞行，只需再次双击空格键。





![](img/2b5b059d88b6dd261650731fcdce517a_39_0.png)

图 1-13: 添加服务器，以便将来可以轻松访问它。

## 重新开始一个新世界

使用服务器创建全新的 Minecraft 世界与在单人模式下创建新世界略有不同。按照以下步骤创建新世界：

- 1. 进入 MinecraftPython 文件夹。按住 CONTROL 键单击 MinecraftTools 文件夹，然后点击 复制。
- 2. 在文件夹中的任意位置按住 CONTROL 键单击，然后点击 粘贴。这将创建一个名为 Minecraft Tools copy 的 MinecraftTools 文件夹副本。
- 3. 按住 CONTROL 键单击 MinecraftTools copy 文件夹，然后点击 重命名。我将新文件夹命名为 New World，但你可以随意命名。
- 4. 打开 New World 文件夹（或你命名的任何名称），然后打开 server 文件夹。
- 5. 在 server 文件夹中，选择 world、world_nether 和 world_the_end 文件夹。按住 SHIFT 键并按 delete 键以删除这些文件夹。
- 6. 返回 New World 文件夹，然后点击 Start_Server 文件。这将重新启动服务器并生成一个新世界。
- 7. 现在当你打开 Minecraft 并打开 Minecraft Python World 时，你将看到一个新生成的世界。

你可以重复此过程创建任意多个新世界。如果你想打开旧世界，可以点击 MinecraftTools 文件夹（而非 New World 文件夹）中的 Start_Server 文件来运行它。

要删除一个世界并用新世界替换它，只需删除要替换的世界文件夹中的 world、world_nether 和 world_the_end 文件夹即可。

## 离线游玩

如果你无法连接到互联网，从 Minecraft 游戏尝试连接到 Minecraft 服务器时会出现错误。你可以通过更改服务器属性来解决此问题。首先，确保已关闭服务器窗口。然后打开 Minecraft/Python 文件夹，接着打开 MinecraftTools 文件夹，再打开 server 文件夹。在文本编辑器（如 TextEdit）中打开 server.properties 文件，并将 online-mode 设置从 true 改为 false（参见第 10 页的图 1-7）。保存更改。然后返回 MinecraftTools 文件夹，点击 Start_Server 重新启动服务器。现在你就可以离线游玩了。

## 切换到生存模式

我已将你的 Minecraft 服务器的默认游戏模式设置为创造模式。在编写和运行 Python 程序时，这会让事情变得更容易，因为你不需要担心玩家会掉血、饥饿或受到攻击。

但你可能想出于娱乐目的在生存模式下测试一些程序。将服务器从创造模式切换到生存模式，再切换回来，都很容易。

要将服务器从创造模式切换到生存模式，请执行以下步骤：

- 1. 打开 MinecraftTools 文件夹。在该文件夹中打开 server 文件夹。
- 2. 找到 server.properties 文件，并使用文本编辑器（如 TextEdit）打开它。
- 3. 在文件中，找到写有 gamemode=1 的行，并将其改为 gamemode=0（参见第 11 页的图 1-8）。
- 4. 保存文件并关闭它。
- 5. 通过点击 MinecraftTools 文件夹中的 Start_Server 文件启动服务器。当你加入 Minecraft Python World 游戏时，它现在将处于生存模式。

你可以随时切换回创造模式。只需重复这些步骤，但在步骤 3 中，将 server.properties 文件中的 gamemode=0 改为 gamemode=1。现在你的 Mac 已经设置好了！接下来让我们认识 IDLE，你将在其中编写代码。翻到第 20 页的“认识 IDLE”。

## 设置你的树莓派

登录到你的树莓派，并使用 startx 命令启动桌面。（如果你使用的是最新版本的树莓派操作系统，则无需输入此命令。）

取决于你的树莓派，你可能安装了两个或三个不同版本的 Python。对于本书，你将使用最新版本的 Python，即 Python 3。

默认情况下，树莓派电脑预装了一个名为 Minecraft: Pi Edition 的简化版 Minecraft。使用 Python 编程 Minecraft 世界所需的一切都已预装。如果你是树莓派新手，可以在官方网站 http://www.raspberrypi.org/ 上找到入门说明。

如果你使用的是较旧的 SD 卡镜像（2014 年 8 月之前创建的），可能会发现未安装 Minecraft。如果未安装，很容易安装。首先，你需要让树莓派连接到互联网。你可以在 http://www.raspberrypi.org/ 上找到将树莓派连接到互联网的指南。

连接到互联网后，请执行以下步骤：

- 1. 在桌面上，双击 LXTerminal。
- 2. 打开 LXTerminal 后，输入以下命令：

```
$ sudo apt-get update
```

- 3. 更新完成后，输入以下命令：

```
$ sudo apt-get install minecraft-pi
```

- 4. 等待安装完成。Minecraft 现已安装。

与桌面版相比，树莓派上的 Minecraft 存在一些限制。游戏世界要小得多，许多方块和其他功能（例如生存模式）都缺失，但你仍然可以编写和运行本书中的所有精彩程序。

在继续之前，让我们创建一个文件夹来存放你的 Python 程序。在任务栏上，点击文件浏览器图标。打开 Documents 文件夹，然后在文件浏览器背景处右键点击，选择 新建 > 文件夹。将文件夹命名为 Minecraft Python，然后点击 确定。

> 如果你使用的是原始树莓派，你会发现本书中的一些程序因树莓派的限制而运行缓慢。树莓派 2 的速度问题会少一些。

要打开 Minecraft，请点击桌面左上角的“开始”菜单。（如果你使用的是较旧版本的树莓派操作系统，“开始”菜单将在左下角。）进入 Games，然后点击 Minecraft。Minecraft 将打开。第一次打开 Minecraft 时，你需要点击 Create World。

一般来说，不要调整窗口大小，否则可能会遇到一些问题。

有时，当你打开其他窗口或对话框（例如确认要在 Python 中保存文件）时，它们会隐藏在 Minecraft 窗口后面。当你想使用其他窗口时，只需最小化 Minecraft 即可。如果遇到任何问题，请尝试在安装 Minecraft 后重新启动树莓派。

## 认识 IDLE

现在你已经安装并设置好了一切，让我们来看看 IDLE，这是你将用来编写和运行 Python 程序的软件。你的 Python 安装包中已包含 IDLE，因此无需单独安装。现在让我们打开 IDLE！

- **Windows** 打开“开始”菜单，在搜索框中输入 IDLE。
- **Mac** 打开“应用程序”文件夹，然后点击 IDLE 图标。
- **树莓派** 在桌面上，双击标记为 Python 3 的 IDLE 图标。

将打开一个 IDLE 窗口，如图 1-14 所示。这个窗口称为 Python shell。Python shell 非常棒，当我学习使用 Python 编程时，它让我大开眼界！

![](img/2b5b059d88b6dd261650731fcdce517a_42_0.png)

图 1-14: 用于编写 Python 程序的 IDLE 窗口

## 认识 Python shell

Python shell 允许你一次编写和运行一行程序。你可以写一行代码，立即运行它并查看结果，然后再写另一行。这很棒，因为你可以轻松地玩耍和测试代码。

在窗口中，你应该会看到行首有三个尖括号 (>>>)。这称为命令提示符。命令提示符是 Python shell 告诉你它已准备好接收你的命令。让我们从一个非常基本的命令开始：让 Python 将两个数字相加。

在 Python shell 中，点击命令提示符旁边，然后输入 2 + 2。请注意，你不需要输入命令提示符本身 (>>>)。你应该会看到类似这样的内容：

```
>>> 2 + 2
```

输入此命令后，按 ENTER 键。Python shell 将输出结果。在此例中，结果是 4：

```
>>> 2 + 2
4
```

你也可以在 shell 中使用文本。将此代码输入 Python shell 并按 ENTER 键：

```
>>> "w" + "o" * 5
Wooooo
```

如你所见，这段代码输出单词 Wooooo。命令末尾的数字决定单词中有多少个 o。通过更改此数字，你可以改变单词的长度。尝试将其更改为 20（或任何你想要的其他数字）：

```
>>> "w" + "o" * 20
Wooooooooooooooooooooo
```

Wooooooooooooooooooooo！Python shell 非常有趣。请注意，IDLE 会对代码着色。这称为语法高亮，它使代码的不同部分更容易看到。本书中的所有代码颜色都与 IDLE 中相同，因此当你编写程序时，颜色会匹配。

接下来让我们看看 IDLE 的文本编辑器。

## 欢迎使用 IDLE 的文本编辑器

说到编写更长的程序，你不能使用 shell。IDLE 的文本编辑器就是解决方案！与 shell 不同，它不会在你输入代码后立即运行一行代码。相反，它会在你指示时运行整个程序。

在 IDLE 中，点击菜单栏上的 File，然后选择 New File。将打开一个新窗口，外观如图 1-15 所示。这就是文本编辑器。





![](img/2b5b059d88b6dd261650731fcdce517a_44_0.png)

图 1-15: IDLE 的文本编辑器

“嘿！”我听到你说。“文本编辑器看起来就像 IDLE 的 Python shell。”嗯，是的，它确实如此，但有一个非常大的区别。新窗口甚至在每一行的开头都没有命令提示符 (>>>)。

让我们看看这意味着什么。在文本编辑器的第一行，输入以下代码并按 ENTER 键：

```
print(2 + 2)
```

你期待会发生什么吗？在这里按 ENTER 键不会运行代码——它只是创建一行新行。因为文本编辑器在你按 ENTER 键时不会运行代码，所以你可以在运行之前写任意多行。让我们再添加几行。完成后，你的文件应该如下所示：

```
print(2 + 2)
print("M" + "o" * 20)
print("PYTHON!")
print("<<<")
print("Minecraft")
```

在从 IDLE 的文本编辑器运行 Python 代码之前，你需要先保存它。要保存程序，请点击“文件”，然后点击“另存为”。在你的 Minecraft Python 文件夹中创建一个名为 Setting Up 的文件夹。将此程序保存为 Setting Up 文件夹中的 pythonLovesMinecraft.py。

现在让我们运行它。转到菜单中的 RUN，然后点击“运行模块”。shell 窗口将打开，你的程序将在其中运行。输出如图 1-16 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_45_0.png)

图 1-16: Python 程序的输出

与 shell 不同，从文本编辑器运行的命令不会自动输出其结果。这就是为什么你使用 print() 来输出代码的结果。现在不用太担心细节——你将在本书后面学习所有相关内容。

每当你从 IDLE 的文本编辑器运行程序时，shell 都会打开来运行程序。尽管你在单独的窗口中编写程序，但 IDLE 始终使用 shell 来运行你的程序。

## 何时使用 Python shell 以及何时使用文本编辑器

现在你已经了解了 IDLE 的 Python shell 和 IDLE 的文本编辑器之间的区别，你可能会想知道什么时候该使用其中一个而不是另一个。作为一般规则，当我只想测试几行代码且不打算重复使用它们时，我会使用 Python shell。随着你跟随本书学习，我建议你使用 Python shell 来运行简短的示例。对于代码行数较多或我想重复使用的程序，我会使用文本编辑器。本书中的所有任务都使用文本编辑器，以便你可以保存进度，但你随时可以在 shell 中尝试一些东西。

## 本书使用的提示符

在本书中，每当你看到一段在 IDLE 的 Python shell 中编写的代码时，它将以命令提示符 (>>>) 开头，如下所示：

```
>>> print("Wooooo Minecraft")
```

我建议你在阅读时将代码复制到 IDLE 中，以便熟悉它。shell 的任何输出都将写在下一行：

```
>>> print("wooooo Minecraft")
Wooooo Minecraft
```

在文本编辑器中编写的代码不会以命令提示符开头，如下所示：

```
print("Adventures")
```

代码的输出不会自动显示在你的计算机上。为了向你展示运行时输出应该是什么样子，我会对其进行解释或在新框中显示它。例如，运行上面的代码应该输出：

Adventures

为了让你更容易跟上本书中代码的解释，我加入了标记来指出我正在讨论的内容。每当你在代码中看到一个标记时，文本中会有相应的解释，反之亦然。标记如下所示：

![](img/2b5b059d88b6dd261650731fcdce517a_46_0.png)

## 测试你的 Minecraft Python 设置

让我们确保你已正确安装所有软件。为此，我们将快速深入了解一个非常基本的 Python 程序，该程序将与 Minecraft 进行交互。

首先：如果你使用的是 PC 或 Mac，则需要打开三个软件。请按照以下步骤操作：

- 1. 进入 Minecraft Tools 文件夹并点击 Start_Server 来打开 Spigot。
- 2. 打开 Minecraft，并在多人游戏菜单中选择 Minecraft Python 世界以连接到 Spigot 服务器。
- 3. 在键盘上按 ESC 键以将光标从 Minecraft 窗口释放出来，然后在 IDLE 中打开 Python shell。

每当你编写与 Minecraft 交互的程序时，都需要打开这三个软件。

如果你使用的是树莓派，请打开 IDLE 和 Minecraft。

现在将此行输入到你的 shell 中。确保输入的大小写字母完全匹配！

```
>>> from mcpi.minecraft import Minecraft
```

按 ENTER 键以在 shell 中进入下一行。然后输入此行：

```
>>> mc = Minecraft.create()
```

此时，如果你看到类似图 1-17 的错误消息，则表示出了问题。

![](img/2b5b059d88b6dd261650731fcdce517a_47_0.png)

图 1-17: 表示我尚未启动 Spigot 的错误消息

按顺序检查以下事项：你是否打开了 Minecraft？Spigot 是否在运行？你是否在多人游戏世界中？你是否使用了正确的 Python 版本（3 而不是 2）？如果在输入第一行后出现错误，这意味着你没有正确安装 API。请重新执行安装 API 的步骤。如果在输入第二行后出现错误，则可能是 Java 或 Spigot 未正确安装。请逐一尝试重新安装这些内容。

如果你收到 ImportError: No module named 'mcpi' 错误，则可能使用了较旧版本的 Python。请确保已安装最新版本！

如果你没有收到错误消息，请在 IDE 中的程序里添加以下行：

```
mc.player.setTilePos(0, 120, 0)
```

这样做时，玩家会高高飞入空中！此代码将玩家传送到新位置。你将在第 2 章中了解更多相关内容。翻页开始吧！

# 2 使用变量进行传送

![](img/2b5b059d88b6dd261650731fcdce517a_49_0.png)

你准备好用 Python 的力量控制你的 Minecraft 世界了吗？在本章中，你将快速浏览 Python 的基础知识。然后你将运用新技能，为你的 Minecraft 世界创建自己的传送之旅！

本章中描述的概念并不特定于 Minecraft Python，因此你可以将它们用于创建的任何 Python 程序中。

## 什么是程序？

程序是一组指令，用于让计算机执行特定任务或任务。想象一下手机上的秒表应用。秒表程序有指令，告诉它当你按下开始和停止时该做什么。它还有指令，在计时时在屏幕上显示时间。某个人编程让那个秒表能够工作。

全世界每天都有数百万个程序在使用。手机的消息应用是一个程序，交通灯由程序控制，甚至像 Minecraft 这样的计算机游戏也是程序。

在本书中，你将学习编程的基础知识以及如何编写程序，让你的想法在 Minecraft 中栩栩如生。

## 使用变量存储数据

让我们先学习如何使用变量存储数据。变量允许你存储数据以便在程序中稍后使用。数据是你可能想要记录的任何信息，例如数字、名称、任何类型的文本、项目列表等等。例如，这里有一个名为 pickaxes 的变量，它存储数值 12：

```
>>> pickaxes = 12
```

变量可以存储数字、单词，甚至完整的句子，例如“滚开，苦力怕！”你也可以更改变量，这让你在 Minecraft 中可以做一些非常酷的事情。事实上，很快你就会使用变量来利用传送的力量！

要在 Python 中创建变量，你将使用变量名、等号 (=) 和值。假设你即将开始一场穿越众多 Minecraft 生物群系的宏大冒险；你会想要带很多食物。你可以将食物表示为变量。例如，在以下 Python shell 中，bread 是变量名，145 是值：

```
>>> bread = 145
```

变量名始终位于等号的左侧，而你想要存储的值始终位于右侧，如图 2-1 所示。这一行 Python 代码声明了变量 bread 并将值 145 赋给它。

![](img/2b5b059d88b6dd261650731fcdce517a_50_0.png)

图 2-1: 变量声明的各个部分。如果你有 145 条面包，那你一定非常饿。

在声明变量并为其赋值后，你可以将变量名输入到 Python shell 中以查看它持有的内容：

```
>>> bread
145
```

你可以为变量使用几乎任何名称，但最好使用描述变量用途的名称，以便你了解程序中正在发生的事情。虽然这不是一条规则，但你应该用小写字母而不是大写字母开头命名变量。这是 Python 程序员遵循的一种风格，你也最好遵循，这样如果你想共享代码，其他人就可以轻松阅读。





虽然变量的值被存储，但并未保存。变量的值存储在计算机的临时内存中，这意味着当计算机关闭或程序停止运行时，变量的值不再被存储。尝试关闭 IDLE 然后再次打开它。当你尝试获取 bread 的值时，会发生什么？

## 编程语言的结构

语法是描述编程语言语法和标点的规则集合，类似于人类语言中的语法和标点。一旦你理解了 Python 的语法，你就能更好地编写计算机可以遵循的程序；但是，如果你不使用正确的语法，计算机就不会理解你让它做什么。

将代码中的一条指令视为一个句子。要在英语中结束一个句子，你使用句号（在英国称为句点）。Python 不使用句号，而是使用新行来指示一条指令的结束和下一条指令的开始。每行新行上的指令称为语句。

例如，假设你想记录你有多少把镐、多少铁矿石方块和多少圆石方块。在 Python shell 中，你会这样写：

```
>>> pickaxes = 12
>>> iron = 30
>>> cobblestone = 25
```

图 2-2 显示了这在 Python shell 中的样子。

![](img/2b5b059d88b6dd261650731fcdce517a_51_0.png)

图 2-2：在 Python shell 中输入代码

请注意，每条语句都在其自己的行上。由于新行，Python 将理解你想跟踪三个不同的项目。但是，如果你不将每条语句放在新行上，Python 会感到困惑并给你一个语法错误：

```
>>> pickaxes = 12 iron = 30 cobblestone = 25
SyntaxError: invalid syntax
```

SyntaxError 是 Python 告诉你它不理解的方式。Python 将无法遵循这些指令，因为它不知道一条语句在哪里结束，另一条语句在哪里开始。

如果你以空格开头行，Python 也不知道该怎么办：

```
>>> iron = 30
SyntaxError: unexpected indent
```

仔细看，你会发现代码行开头有空格。当你得到像这里这样的意外缩进语法错误时，你就会知道你的代码行不应该以空格开头却以空格开头了。Python 对如何编写代码非常挑剔。如果你在输入本书中的示例时遇到语法错误，请仔细检查你的工作。很可能，你会发现一个小错误。

## 变量的语法规则

你需要知道一些命名变量的语法规则，以便 Python 能够理解它们：

- 变量名中不要包含符号，下划线（_）除外，否则你会得到一个语法错误。
- 不要以数字开头变量名，例如 9bread。在变量名的其他位置使用数字是可以的，例如 bread9。
- 等号两边不需要添加空格：没有它们，你的程序也能正常运行。但它们确实使代码更易读，因此添加它们是个好主意。

变量非常方便。接下来，你将学习如何更改变量的值，然后你就可以传送你的玩家了！

## 更改变量的值

你可以随时以声明变量的相同方式更改变量的值。例如，假设你遇到了五只 Minecraft 猫，并想将此值保存为变量。首先你声明一个变量 cats，并将值 5 赋给它，在 Python shell 中看起来是这样：

```
>>> cats = 5
>>> cats
5
```

后来你又遇到了五只猫，并决定要更新这个值。如果你将 cats 的值更改为 10，会发生什么？

```
>>> cats = 10
>>> cats
10
```

当你向 Python 询问 cats 的新值时，它不再是 5 了！现在当你在程序中使用 cats 变量时，它将使用新值 10。

你可以在变量中存储许多类型的数据。数据类型告诉计算机如何处理特定的数据。我将首先讨论你将最常使用的一种类型：整数。本章稍后，我还将介绍浮点数数据类型。

## 整数

整数是正或负的整数。诸如 10、32、-6、194689 和 -5 这样的值是整数，但 3.14 和 6.025 不是。

你可能每天都在使用整数，甚至没有意识到，即使在 Minecraft 中也是如此！例如，你可能在去开采 5 颗钻石的途中，背包里有 2 个新鲜苹果，看到山坡上有 12 头牛。所有这些数字都是整数。

假设你在 Minecraft 世界中有五头猪，并想编写一个以某种方式使用猪的数量的程序。在 Python 中，你会声明一个整数变量来表示猪的数量：

```
>>> pigs = 5
```

你也可以在变量中存储负值。例如，要说温度是零下五度，你会这样设置变量：

```
>>> temperature = -5
```

要将 Python 变量和整数与 Minecraft 一起使用，请完成第一个任务。

## 任务 #1：传送玩家

在这个任务中，你将通过使用整数将玩家传送到新位置来探索变量的工作原理。

如图 2-3 所示，你的玩家在 Minecraft 世界中有一个位置，由三个坐标表示：x、y 和 z。字母 y 表示高度，x 和 z 表示平面上的水平位置。

![](img/2b5b059d88b6dd261650731fcdce517a_54_0.png)

图 2-3：3D 坐标

如果你使用的是游戏的 Raspberry Pi 版本，玩家的位置由游戏窗口左上角的三个数字给出，如图 2-4 所示。如果你使用的是游戏的桌面版，你可以通过按 F3 并找到左侧第二个文本块中标记为 XYZ 的第一行来查看玩家的坐标，如图 2-5 所示。

在游戏中移动你的玩家并观察位置数字的变化；随着玩家行走，坐标应该实时更新。很酷，对吧？但是步行长距离需要很长时间。当你可以使用 Python 瞬间更改位置时，为什么要花那么多时间步行呢？让我们看看如何做到这一点。

![](img/2b5b059d88b6dd261650731fcdce517a_54_1.png)

图 2-4：Minecraft: Pi Edition 中显示的玩家位置

![](img/2b5b059d88b6dd261650731fcdce517a_55_0.png)

图 2-5：Minecraft 桌面版中显示的玩家位置

打开你的计算机或 Raspberry Pi，并按照以下步骤操作：

- 打开 IDLE 并单击 File ▶ New File（某些计算机上为 New Window）。你可以在图 2-6 中看到空白文本编辑器窗口。如果你使用的是 Raspberry Pi 或计算机上安装了多个 Python 版本，请确保使用 Python 3，而不是 Python 2.7。
- 当新窗口出现时，单击 File > Save As。
- 在你在第 1 章中创建的 Minecraft Python 文件夹内创建一个名为 variables 的新文件夹。
- 打开 variables 文件夹，将文件命名为 teleport.py，然后单击 Save。

![](img/2b5b059d88b6dd261650731fcdce517a_55_1.png)

图 2-6：IDLE 中的新文本编辑器窗口

现在你正在 IDLE 的文本编辑器中工作，在程序顶部添加以下两行代码：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
```

这些行将你的程序连接到 Minecraft；你将在每个与 Minecraft 交互的程序中使用它们。接下来，创建名为 x、y 和 z 的三个整数变量。

```
x = 10
y = 110
z = 12
```

这些变量表示你想要传送玩家到的位置。目前，将这些变量设置为 10、110 和 12，如所示。然后输入以下代码行，它将传送玩家：

```
mc.player.setTilePos(x, y, z)
```

程序中的 setTilePos() 部分是一个函数，即一段预先编写且可重复使用的代码。setTilePos(x, y, z) 函数告诉 Minecraft 使用你刚刚设置的三个变量来更改玩家的位置。括号内的值称为参数。你将刚刚创建的变量作为参数传递给了函数，以便函数在运行时可以使用 x、y 和 z 的值。

> 警告 如果你使用的是 Raspberry Pi，请不要为 x 和 z 变量使用大于 127 或小于 -127 的值。Minecraft Pi 世界很小，此范围外的数字会导致游戏崩溃。

清单 2-1 包含传送玩家的完整代码，你也可以在图 2-7 中看到：

```
### Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Set x, y, and z variables to represent coordinates
x = 10
y = 110
z = 12
```





### 更改玩家位置
mc.player.setTilePos(x, y, z)

### 清单 2-1: 完成的传送代码

为了让这个程序更易于理解，我加入了一些注释。注释是代码中有用的语句，用于描述代码的作用，但会被 Python 忽略。换句话说，当你运行程序时，Python 会跳过带注释的行而不执行任何操作。单行注释以井号（#）开头。我的注释描述了 teleport.py 中每个部分的作用。在代码中编写注释是一个好习惯，这样当你以后回到程序时，还能记得各个部分的作用。

图 2-7 显示了在 IDLE 文本编辑器中编写的完成程序。

![](img/2b5b059d88b6dd261650731fcdce517a_57_0.png)

图 2-7: IDLE 文本编辑器中的完成程序

现在让我们运行程序！请按照以下步骤操作：

- 1. 单击桌面图标打开 Minecraft。
- 2. 如果你使用的是树莓派，请单击 **开始游戏** 和 **创建新世界**。如果你使用的是 Minecraft 桌面版，请使用第 7 页（Windows）和第 16 页（Mac）中“运行 Spigot 和创建游戏”所述的说明打开游戏世界。
- 3. 世界生成后，按 ESC 键（如果你使用的是树莓派，则按 TAB 键）释放鼠标。现在你可以将鼠标移出 Minecraft 窗口，或双击 Minecraft 窗口重新选中游戏。图 2-8 显示了我电脑上的 IDLE 和 Minecraft 窗口。

![](img/2b5b059d88b6dd261650731fcdce517a_58_0.png)

图 2-8: 这是我喜欢安排 Minecraft 和 IDLE 文本编辑器窗口的方式。

- 4. 单击包含你 teleport.py 程序的 IDLE 文本编辑器窗口。
- 5. 单击 运行 ▶ 运行模块 或按 F5。如果你尚未保存程序，IDLE 将始终询问你是否要在运行前保存。单击 OK 保存程序。如果你单击 Cancel，程序将不会运行。

> **注意** 当你在树莓派上从 IDLE 运行程序时，可能会出现一个要求保存程序的对话框，并且它可能隐藏在 Minecraft 窗口后面。如果你认为 IDLE 已经冻结，可能是该对话框正在隐藏。只需最小化 Minecraft 窗口，然后在 IDLE 对话框中单击 OK。单击 OK 后，最大化 Minecraft 窗口。

干得好！你的程序现在应该可以运行了，几秒钟后，你的玩家应该会被传送到坐标 (10, 110, 12)，如图 2-9 所示。你的世界与我的不同，所以在你的电脑上运行时会看到一些差异。

> **附加目标：四处跳跃**
> 
> 你觉得已经掌握传送诀窍了吗？试着用其他整数替换 x、y 和 z，看看你的玩家会出现在哪里！也试试负值！

![](img/2b5b059d88b6dd261650731fcdce517a_59_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_59_1.png)

图 2-9: 我从房子传送到了位置 [10, 110, 12]，那里位于一片沼泽上方。当心下方！

## 浮点数

并非所有数字都是整数。小数点用于表示无法用整数描述的值。例如，你可能有半个（0.5）苹果。使用小数点的数字称为浮点数，或浮点数（floats）。这是 Python 使用的另一种数据类型。当你需要更精确时，会使用浮点数而不是整数。浮点数也可以表示整数（例如 3.0），但整数无法表示带有小数位的数字。

你可能已经注意到，你的玩家位置坐标（如图 2-4 和 2-5 所示）包含小数，这意味着它们是浮点数！

在 Python 中，声明浮点数变量的方式与声明整数变量相同。例如，要将变量 x 设置为 1.34，你可以这样写：

```
>>> x = 1.34
```

要创建负浮点数，请在值前加上负号（-）：

```
>>> x = -1.34
```

在下一个任务中，你将通过使用浮点数将玩家传送到精确位置，从而对传送能力拥有更多控制权。

## 任务 #2: 精确传送到你想去的地方

你学习了如何使用整数设置玩家位置，但如果你使用浮点数，可以更准确地设置玩家位置。在这个任务中，我们将修改任务 #1 中的程序，以使用浮点数值传送玩家：

- 1. 在 IDLE 中，单击 文件 ▶ 打开，并从你的变量文件夹中选择文件，打开 teleport.py 程序（第 34 页）。
- 2. 将程序的副本另存为 teleportPrecise.py，保存在你的变量文件夹中。
- 3. 在 teleportPrecise.py 文件中，将 x、y 和 z 变量改为使用浮点数而不是整数。也就是说，将 x、y 和 z 的值从 10、110 和 12 改为 10.0、110.0 和 12.0。
- 4. 将代码的最后一行改为 mc.player.setPos(x, y, z)，方法是删除单词 tile。
- 5. 保存程序。
- 6. 打开一个 Minecraft 世界并运行代码。

最终结果应如下所示：

```
### Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Set x, y, and z variables to represent coordinates
x = 10.0
y = 110.0
z = 12.0

### Change the player's position
mc.player.setPos(x, y, z)
```

注意此处使用的 mc.player.setPos(x, y, z) 与清单 2-1 中使用的 mc.player.setTilePos(x, y, z) 之间的区别。setTilePos() 函数使用整数告诉游戏你想要传送到的方块的位置。setPos() 函数略有不同——它使用浮点数告诉游戏方块的位置，以及你想要在该方块上传送到的精确位置。使用我的程序，我传送到了我塔楼的顶部，如图 2-10 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_61_0.png)

图 2-10: 我使用浮点数将自己传送到了塔楼顶部，以实现非常精确的定位。

### 附加目标：精确传送

使用正负浮点数的混合值更改 x、y 和 z 变量的值，然后运行程序。接着，将小数值从你的新值稍微更改一下。会发生什么？

## 使用时间模块减慢传送速度

Python 会尽可能快地运行你的代码。但你可以通过让程序等待一定秒数后再继续，来减慢动作速度。

要在程序中使用时间，你需要 time 模块，它包含一组与时间相关的预写函数。要使用 time 模块，请在程序顶部添加以下代码行：

```
import time
```

当你使用 time 模块和 sleep() 函数（time 模块的一部分）时，顺序非常重要。sleep() 函数会让程序在继续之前等待指定的秒数。你必须始终在使用 sleep() 函数之前导入 time 模块。如果不这样做，Python 将无法找到 sleep() 函数，并且会感到如此困惑以至于停止你的程序运行。这就是为什么最好在代码顶部导入你使用的任何模块。你的所有 import 语句都将放在程序顶部。例如，我通常先包含连接到 Minecraft 的代码行，然后在第 3 行添加 import time 语句。

以下是使用 sleep() 函数的示例：

```
time.sleep(5)
```

这行代码会暂停你的程序五秒钟。你可以使用任何数字，包括整数和浮点数，如以下示例所示：

```
time.sleep(0.2)
```

当你的程序到达这行代码时，它将等待 0.2 秒。既然你可以控制时间流逝，你就准备好迎接下一个任务了！

## 任务 #3: 传送之旅

Minecraft 传送的妙处在于你可以将玩家发送到任何地方。运用你迄今学到的所有技能，你将让玩家对你的整个 Minecraft 世界进行自动导览！

在这个任务中，你将通过修改任务 #1（第 31 页）中的代码来练习更改变量的值，以将玩家传送到地图上的多个位置。玩家将传送到一个位置，等待几秒钟，然后传送到另一个位置。

- 1. 在 IDLE 中，单击 文件 ▶ 打开，并从你的变量文件夹中选择文件，打开 teleport.py 程序（第 34 页）。
- 2. 将程序的副本另存为 tour.py，保存在你的变量文件夹中。
- 3. 在连接程序到 Minecraft 的代码之后立即添加 import time
- 4. 在程序末尾添加 time.sleep(10)。
- 5. 复制包含 x、y 和 z 变量以及 setTilePos() 函数的行，并将它们粘贴到程序末尾，使这些行出现两次。





- 6. 将两组 x、y 和 z 变量的值更改为任意数字。你可以通过移动到游戏中的任何位置并记下玩家的坐标（就像本章前面所做的那样）来找到该位置的坐标。

- 7. 保存程序。

- 8. 打开一个 Minecraft 世界并运行代码。

The final result should look like this, with new coordinates filled in:

```
### Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

### Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

### Change the player's position
mc.player.setTilePos(x, y, z)

### Wait 10 seconds
time.sleep(10)

### Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

### Change the player's position
mc.player.setTilePos(x, y, z)
```

The player should teleport to the first location, wait 10 seconds, and then teleport to the second location, as shown in Figure 2-11.

> **BONUS OBJECTIVE: MORE TELEPORTATION**
> 
> Copy the tour.py code to move the player as many times as you want. Replace the 10 in the function time.sleep(10) with a different value. You could even use a different number for each sleep() function so your player waits a different amount of time at each location.
> 
> Then edit the code so that between teleports, only one of the x, y, and z variables changes. You don't have to change every variable every time! Try using floats instead of integers, too.

![](img/2b5b059d88b6dd261650731fcdce517a_64_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_64_1.png)

Figure 2-11: I've set the coordinates in my program to teleport to my house and then to teleport to the desert.

## DEBUGGING

Everyone makes mistakes; often, even the best programmers don't get their code right the first time. Writing a program that works is just one skill that a good programmer needs. Fixing programs when they don't work is another essential skill. This process is called *debugging*, and each problem in a misbehaving program is called a *bug*. In this section, you'll learn tips and tricks to fix all your future programs.

Bugs can completely stop a program from running, or they can make the program behave in an unexpected way. When a program doesn't run, Python will show you an error message, such as the one in Figure 2-12.

![](img/2b5b059d88b6dd261650731fcdce517a_65_0.png)

Figure 2-12: Python gives me an error message because I didn't stick to Python's syntax.

In Figure 2-12 you can see that I've entered some code in the Python shell, and it has returned an error message. A lot of information is displayed in the error message, but based on the last line `<NameError: name 'x' is not defined>` I can tell that something is wrong with my x variable. Specifically, the x variable has not been defined. To fix this, I need to add an extra line of code that defines the x variable, like so:

```
>>> x = 10
```

This line will fix the error message, but it doesn't mean all errors will be fixed.

Bugs that allow the program to run but cause it to behave strangely won't show an error message, but you'll know something is wrong when your program produces an unexpected result. For example, if you forgot to write a line of code in your teleportation programs, such as `setTilePos(x, y, z)`, the program will run without any errors, but the player won't change position. That's not a very useful teleportation program!

> **WARNING** Typos are among the most common causes of bugs. Spelling something in a way the computer doesn't expect can stop your program from running. Be careful, and make sure your spelling and capitalization are correct!

## MISSION #4: FIX THE BUGGY TELEPORTATION

In this mission, you'll debug two programs. The first program, Listing 2-2, is similar to `teleport.py` (page 34), but this version has five mistakes. Open a new file in the IDLE text editor, copy Listing 2-2 into it, and save it as `teleportBug1.py`.

```
from mcpi.minecraft import Minecraft
### mc = Minecraft.create()

x = 10
y = 11
z = 12
```

### Listing 2-2: A broken version of the teleport program

To debug this program, complete the following steps:

- 1. Run `teleportBug1.py`.
- 2. When you get an error message, read the last line for a hint about what's wrong.
- 3. Correct the bug and run the code again.
- 4. Keep correcting the bugs until the program teleports the player to a new location.

> Don't forget to double-check that you're actually calling the setTilePos() function!

Let's try debugging another program. The version of `teleport.py` in Listing 2-3 runs, but for some reason, the player doesn't teleport to the specified position. Copy Listing 2-3 into an IDLE file and save it as `teleportBug2.py`.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 10
y = 110
z = -12

mc.player.setPos(x, z, y)
```

### Listing 2-3: The teleport program with bugs

Unlike with `teleportBug1.py`, you won't get any error messages when you run the program. To fix this program, you'll need to read the code until you find the mistake. The program should teleport the player to position (10, 110, -12). Run the program and check the coordinates that the player has teleported to. This might help you debug the program and identify the problem with it.

When you've squashed all the bugs in these two programs, add a comment to each to explain what the problems were. Jotting down problems you encounter in debugging can help you remember to watch out for similar bugs in the future.

## WHAT YOU LEARNED

Congratulations! You've written your first Python programs to control a Minecraft player through the power of variables and functions. You explored two data types (integers and floats), controlled time, and debugged broken programs. You also learned two useful functions specific to the Minecraft Python API: setPos() and setTilePos().

In Chapter 3, you'll master the art of speed building in Minecraft, using mathematical operations and functions that set blocks!

# 3. BUILDING QUICKLY AND TRAVELING FAR WITH MATH

![](img/2b5b059d88b6dd261650731fcdce517a_69_0.png)

In Chapter 2, you learned how to create a variable and change its value. In this chapter, you'll learn how to use math in Python to generate any block you want and quickly build complex structures in your Minecraft world. You'll even give yourself superpowers to make the player super jump!

## EXPRESSIONS AND STATEMENTS

When you're having a conversation with someone, you want them to understand what you're telling them. You use short phrases, such as "three diamonds" or "behind a tree," to give information to the person you're talking to. However, the phrases don't make sense on their own unless they're combined into sentences, such as "I found three diamonds behind a tree."

Python programming has concepts similar to phrases and sentences, which are called expressions and statements.

You can combine values, variables, and operators to create small pieces of code called expressions, like 2 + 2. Expressions can be combined into statements, which you learned about in Chapter 2. Statements are single lines or short blocks of code that do something in a program, such as zombies = 2 + 2. In this example, 2 + 2 is an expression and is part of the statement zombies = 2 + 2.

For longer programs that use a text editor instead of the Python shell, be sure to write entire statements. For example, the Python shell and a program written in a text editor will treat the expression 2 + 2 entirely differently. When you're using the Python shell in IDLE, Python will output 4 as the result of 2 + 2, as shown here:

```
>>> 2 + 2
4
```

However, when you're using a text editor, Python won't do anything with the expression because it's not part of a complete statement. To turn this expression into a complete statement, you could assign its value to a variable, like this:

```
zombies = 2 + 2
```

Then print that variable to see its value:

```
print(zombies)
```

When you run this code, it will print 4.

Again, when writing programs in the text editor, it's very important that you use full statements, not just expressions.

## OPERATORS

In math, operators are used to alter and combine numbers. For example, the addition operator lets you add two (or more) numbers, and the subtraction operator is used to subtract one number from another.

Python uses all the basic math operators that you already know—addition, subtraction, multiplication, and division—as well as more advanced operators, like exponents. Let's start with addition.

## ADDITION

In Python, addition looks like you would normally write it using the plus sign (+). For example, if you have two flowers and you pick two more, you could describe that with a statement using addition:

```
>>> flowers = 2 + 2
```





Python 会计算等号右侧表达式的结果，然后将其赋值给左侧的变量。在此示例中，右侧表达式的结果是 4。在这段特定代码使用的剩余时间里，变量 flowers 的值将为 4。

你可以在 Minecraft 中使用加法来瞬间搭建东西。准备好迎接下一个任务了吗？让我们开始吧！

## 任务 #5：堆叠方块

你可以使用 setBlock() 函数在 Minecraft 中创建并放置一个方块。与 setPos() 和 setTilePos() 类似，setBlock() 以 x、y 和 z 坐标作为参数，但它还需要一个第四个值：方块类型。这个值标识了你想在游戏中放置的方块种类。

无论是草方块、岩浆、西瓜还是其他任何方块，每种类型都由一个特定的整数表示。例如，草方块是 2，空气是 0，水是 8，西瓜是 103。有关方块及其整数值的完整列表，请参见第 285 页的“方块 ID 速查表”。

要使用 setBlock()，请将 x、y 和 z 坐标的值以及表示方块类型的整数以逗号分隔传递给该函数。例如，让我们在坐标 (6, 5, 28) 处放置一个西瓜方块（类型 103）：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
mc.setBlock(6, 5, 28, 103)
```

在所有 Minecraft Python 程序中都会看到的前两行熟悉代码之后，只需使用你想要的所有值调用 setBlock() 即可。你也可以使用变量而不是数字来达到相同的效果，如清单 3-1 所示。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
x = 5
y = 5
z = 28
blockType = 103
mc.setBlock(x, y, z, blockType)
```

### 清单 3-1：创建西瓜方块的程序

首先，创建变量来表示方块坐标（x、y 和 z）和类型（blockType）。然后，将所有变量传递给 setBlock() 函数，Minecraft Python API 就会施展魔法。现在你可以在程序中的任何地方再次使用这些变量，如果你决定以后更改它们的值，只需在一个地方更改即可。

当你将这段代码与数学运算符结合使用时，可以做一些非常酷的事情。让我们来创建一个方块堆叠。

在 `Minecraft Python` 文件夹中创建一个名为 `math` 的新文件夹。打开 IDLE，使用 IDLE 的文本编辑器创建一个空程序。将此文件保存为 `math` 文件夹中的 `blockStack.py`。将清单 3-1 中的代码复制到编辑器中，并添加清单 3-2 中的两行代码，在你刚刚设置的方块上方再堆叠一个西瓜方块。

```
y = y + 1
mc.setBlock(x, y, z, blockType)
```

### 清单 3-2：在第一个西瓜方块上方堆叠第二个西瓜方块的额外代码

你正在给 y 的值加 1，并使用 setBlock() 函数创建另一个新方块。通过将 y 的值增加 1，第二个方块在 y 轴上的位置比第一个方块更高，因此第二个方块堆叠在第一个方块之上。

从现在起，你的任务是向堆叠中再添加两个方块。尝试修改你的 blockStack.py 程序，使其堆叠四个方块而不是两个！当你运行程序时，应该会出现一个由四个西瓜方块组成的堆叠，如图 3-1 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_72_0.png)

图 3-1：我制作了一个西瓜方块堆叠。

> **提示** 要在第一个方块上方添加第二个方块，我们将 y 变量增加 1，然后再次使用 setBlock() 函数。如果你在程序末尾重复使用这两条语句，你认为会发生什么？如果使用三次呢？这会是创建四个方块堆叠的解决方案吗？

## 附加目标：创建彩虹

你可以编写 blockStack.py 程序的许多变体。通过修改方块类型，你可以创建彩虹或岩浆塔！尝试更改方块类型，看看你能创造什么。

## 任务 #6：超级跳跃

在第 2 章中，你学习了如何更改玩家的位置。让我们进一步运用这项技能，利用加法的力量将玩家送入高空。首先，通过调用 getTilePos() 找出玩家的位置，如清单 3-3 所示。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

position = mc.player.getTilePos()
x = position.x
y = position.y
z = position.z
```

### 清单 3-3：查找玩家位置的代码

position 变量与 x、y、z 之间的点称为点表示法。点表示法被某些变量和函数使用，例如你在 Minecraft Python API 中使用的所有函数（如 mc.setTilePos()）。你将在第 11 章和第 12 章中了解更多关于点表示法的内容。

一旦你获得了玩家的位置，就可以将 x、y 和 z 变量设置为玩家当前的坐标，它们分别由 position.x、position.y 和 position.z 表示。然后，你可以根据当前坐标将玩家传送到任何你想要的位置，如清单 3-4 所示。

```
x = x + 5
mc.player.setTilePos(x, y, z)
```

### 清单 3-4：将玩家 x 位置向上移动 5 个方块的代码

在这里，我沿 x 轴将玩家传送了 5 个方块，但这并不特别；你可以在 Minecraft 中随时水平移动玩家。让我们给玩家一个超级跳跃吧！

你的任务是让玩家在当前位置上方跳入空中 10 个方块。你应该能够使用清单 3-3 和 3-4 中的代码来实现这一点，但需要做一些细微的更改。将清单 3-3 和 3-4 中的代码复制到 IDLE，将其保存为 superjump.py，并以类似我更改 x 变量的方式更改 y 变量。当你运行程序时，玩家应该跳入空中，如图 3-2 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_74_0.png)

图 3-2：超级跳跃的实际效果！

## 减法

Python 处理减法的方式与处理加法类似。假设你正在探索洞穴，一只蜘蛛攻击了你，你失去了一些生命值：

```
health = 20
health = health - 2
```

语句中 health 的值现在是 18。与加法运算一样，Python 会计算等号右侧运算的结果，并将变量设置为该值。

让我们在 Minecraft 中用减法玩点有趣的东西吧！

## 任务 #7：更改你脚下的方块

你是否曾想在 Minecraft 中为某人设置陷阱？想象一下，当玩家毫无防备时，脚下的地面突然变成了岩浆。你可以使用 Python 实现你的愿望。使用减法，你可以在玩家当前位置下方放置方块。事实上，只需几行代码就可以将任何你想要的方块直接放置在玩家正下方！

在这个任务中，你将使用 getTilePos() 和 setBlock() 将玩家下方的方块更改为岩浆。但这是一个危险的任务，因此在测试时要小心：如果你不能足够快地将玩家移动到新位置，他们可能会掉进岩浆里！

清单 3-5 中的程序在玩家当前位置创建岩浆。将此代码复制到 IDLE 中的新文件，并将其保存为 blockBelow.py。然后，利用你对减法运算符的了解，修改代码，使其在玩家脚下直接放置一个岩浆方块，如图 3-3 所示。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
blockType = 10
mc.setBlock(x, y, z, blockType)
```

### 清单 3-5：此代码在玩家当前位置放置一个方块。

请注意，我将存储玩家位置的变量命名为 pos。我选择这个名字是因为我经常使用这个变量，这个名字很容易理解其含义，而且比 position 更短、输入更快。

y 坐标决定方块的高低。你的任务是想出如何更改 y 变量，以在玩家下方放置一个方块。

![](img/2b5b059d88b6dd261650731fcdce517a_75_0.png)

图 3-3：在我下方的方块改变后，我掉进了岩浆里。

## 附加目标：四周都是方块

你已经学会了如何在玩家下方放置方块。你能想出如何在玩家上方放置方块吗？一旦你弄明白了如何做到这一点，尝试一次在玩家周围放置多个方块。然后你就可以开始在玩家周围创建建筑了！

尝试将此程序与任务 #6（第 51 页）中的程序结合起来。你能想出如何让玩家跳入空中，然后在其正下方立即放置一个方块，这样他们就不会掉下来吗？想作恶吗？你可以编写一个程序，让玩家从高处掉进岩浆池里。





## 在参数中使用数学运算符

当你使用函数（例如 `setBlock()` 或 `setTilePos()`）时，你会向函数传递参数，这些参数指定了函数运行时你希望它使用的值。

到目前为止，你已经了解了加法和减法运算符。你可以在函数的括号内使用这些运算符来设置参数的值。让我们重新审视一下任务 #5（第 49 页）中的堆叠方块。我们可以在 `setBlock()` 函数的括号内使用加法运算符，如清单 3-6 所示，这样它就会在括号内将两个值相加，而不需要额外的语句。

```
blockStack1.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 6
y = 5
z = 28
blockType = 103
mc.setBlock(x, y, z, blockType)
mc.setBlock(x, y + 1, z, blockType)
```

清单 3-6：带有参数中运算符的方块堆叠程序

清单 3-6 与堆叠方块程序几乎相同。不过，它在 `setBlock()` 函数的括号内使用加法运算符，而不是在单独的语句中使用。最后一行使用 `y + 1` 作为函数的参数 ①。虽然该参数的值是 6（5 + 1），但 `y` 的值仍然是 5。参数允许你对 `y` 变量进行加法运算而不实际改变其值，如果你想在代码的其他地方再次使用 `y`，这非常有用。

你也可以将两个变量相加，并将其作为单个参数使用。清单 3-7 与清单 3-6 相同，但多了一个名为 `up` 的变量，用于确定新方块在 y 轴上放置的距离。

```
blockStack2.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 6
y = 5
z = 28
blockType = 103
up = 1
mc.setBlock(x, y, z, blockType)
mc.setBlock(x, y + up, z, blockType)
```

清单 3-7：在参数中使用加法运算符的另一个堆叠程序版本

在最后一行，`y` 和 `up` 变量被相加 ①。与清单 3-6 类似，这使得 `setBlock()` 函数的第二个参数为 6。变量很有用，因为如果你想将新方块在 y 轴上放置得高两个方块，你只需修改代码并将 `up` 设置为 2 即可。你可以在图 3-4 中看到该程序所有三个版本（清单 3-1 和 3-2、3-6 以及 3-7）的效果。

![](img/2b5b059d88b6dd261650731fcdce517a_77_0.png)

图 3-4：尽管这三个版本的程序不同，但它们的效果相同。

## 任务 #8：快速建造

通常，你会在 Minecraft 的第一天花时间建造一个庇护所。凭借你迄今所学的知识，你可以建造一座简单的房子，并体面地度过第一个夜晚！本任务中的程序将帮助你快速生成建筑的墙壁、天花板和地板。与其花大量时间手动放置每个方块，不如用几行代码构建建筑的基本结构。

你已经使用 `setBlock()` 来创建单个方块，但 `setBlocks()` 有一个名为 `setBlocks()` 的朋友，它可以创建长方体形状的多个方块。长方体是一个 3D 矩形。长方体的长度、宽度和高度都可以是不同的值。

`setBlocks()` 函数允许你在大面积区域内创建许多方块。要使用 `setBlocks()`，只需向其传递两组坐标和方块类型即可。第一组坐标标识你希望长方体一个角所在的位置，第二组坐标指定你希望对角所在的位置。图 3-5 显示了长方体的角点，并标注了它们的坐标。

![](img/2b5b059d88b6dd261650731fcdce517a_77_1.png)

图 3-5：长方体及其用于设置尺寸的坐标

让我们创建图 3-5 中的长方体。如清单 3-8 所示，我的长方体由圆石制成，但你可以使用任何喜欢的方块类型。嗯，除了岩浆、水或空气之外，任何东西都可以——那些会让你的房子变得非常奇怪！

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z
width = 10
height = 5
length = 6
blockType = 4
air = 0
mc.setBlocks(x, y, z, x + width, y + height, z + length, blockType)
```

清单 3-8：构建方块长方体的代码

请注意，我使用了 `getPos()` ① 而不是 `getTilePos()`。`getPos()` 函数与 `getTilePos()` 函数相同，但它返回三个浮点数而不是三个整数作为坐标。

这个长方体的宽度、高度和长度分别为 10、5 和 6，我使用了方块 ID 4 来生成圆石 ②。你可以在图 3-6 中看到完成的建筑。

![](img/2b5b059d88b6dd261650731fcdce517a_78_0.png)

图 3-6：程序创建的建筑

不过，这座房子有一个小问题：它是完全实心的！运行程序后，我在建筑的一侧打了一个洞，这样你就可以看到它的中心是实心的。不过，这个长方体是一个很好的开端，现在你将负责将其挖空，以便玩家可以实际进入内部。

你的任务是修改程序，在玩家位置创建一座带有墙壁、天花板和地板的建筑。为了实现这一目标，你将在刚才制作的实心长方体内部创建一个由空气组成的长方体。这两个长方体合在一起应该形成一个空心盒子。你可以在图 3-7 中看到完成程序的效果。我在一侧创建了一个洞，这样你就可以看到中空的中心。

![](img/2b5b059d88b6dd261650731fcdce517a_79_0.png)

图 3-7：当你的程序完成时，它应该创建一个空心长方体。长方体非常适合快速创建建筑！

清单 3-8 已经包含一个名为 `air` 的变量，你可以使用它将建筑内部的方块设置为空气。将清单 3-8 复制到 IDLE，将其保存为 `building.py`，并对其进行调整以创建第二个由空气组成的长方体。你需要在最后一行添加一个额外的 `setBlocks()` 函数来创建这个空气长方体。空气长方体应该在四周墙壁内部一个方块的位置，你需要使用加法和减法来弄清楚如何实现这一点。要有耐心：如果第一次尝试不成功，就试试别的方法！

> 要在墙壁内部一个方块的位置创建空气长方体，你可以使用加法和减法运算符。使用 `setBlocks()` 创建空气长方体，并将第一个 x、y 和 z 参数各增加 1。然后从 x + width、y + height 和 z + length 参数中各减去 1。

## 奖励目标：构建各种东西

你可以随时重复使用编写的代码来创建建筑。如果你想构建不同尺寸的建筑怎么办？你能想出如何更改建筑的宽度、高度和长度吗？只需做一些小改动，你的程序还可以有许多其他用途。你能想出如何用它来生成一个游泳池吗？提示：你需要将内部长方体的方块类型更改为水（方块 ID 8），并移除外部长方体的顶部，以便玩家可以进入泳池。

## 乘法

在 Python 代码中，乘法的写法可能与你习惯看到的略有不同。你不再使用 x 来相乘两个数字，而是使用星号（*）。除了符号不同之外，乘法的工作方式与通常一样。表达式 2 * 2 等于 4，就像 2 x 2 一样。

想象你的 Minecraft 房子外面有四棵树，突然树的数量翻了一番。你可以在 Python 中这样表示这个计算：

```
trees = 4
trees = trees * 2
```

在这个示例中，`trees` 的值是 8，即 4 乘以 2。

## 除法

在 Python 中，除法使用正斜杠（/）表示，而不是 ÷ 符号。

除法运算符用一个数除以另一个数。只需将要被除的数字放在正斜杠（/）的左侧，将除数放在右侧。

假设你的 Minecraft 要塞外面有八个骷髅，但其中一半走开了。要找出还剩下多少个，你需要用 8 除以 2。以下是使用 Python 中的除法运算符表示此计算的方法：

```
skeletons = 8
skeletons = skeletons / 2
```

现在你的要塞外面只剩下 4 个骷髅了。太好了！让我们在 Minecraft 中尝试这两个运算符。

## 任务 #9：壮观的尖塔

变量的一个优点是，你可以更改单个变量的值，该变量在程序中出现的每个地方都会随之改变。你可以通过使用数学运算符（如乘法和除法）更改单个变量，就能让程序做出完全不同的事情。

在本任务中，你将学习如何使用除法和乘法来建造一座非常高且细的塔，也称为尖塔。

图 3-8 显示了程序完成后尖塔的样子。





![](img/2b5b059d88b6dd261650731fcdce517a_81_0.png)

图 3-8：由石块构成的尖塔

该程序将使用一个变量来设置尖塔的高度。通过乘法和除法，你可以设置不同的尖塔高度。

在清单 3-9 中，我开始编写创建尖塔的程序，但尚未使用高度变量或数学运算符来设置每个部分的高度。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

height = 2
blockType = 1

### Spire sides: should be same as height
mc.setBlocks(x + 1, y, z + 1, x + 3, y + sideHeight - 1, z + 3, blockType)

### Spire point: should be two times the height
mc.setBlocks(x + 2, y, z + 2, x + 2, y + pointHeight - 1, z + 2, blockType)

### Spire base: should be half the height
mc.setBlocks(x, y, x + 4, y + baseHeight - 1, z + 4, blockType)
```

清单 3-9：尖塔建造程序

将清单 3-9 复制到 IDLE 中的新文件，并将其保存为 `spire.py`，位于 `math` 文件夹中。该程序会创建一个尖塔，但更改高度变量并重新运行程序不会影响尖塔所有部分的高度。

要修复此程序，使当你更改高度变量时尖塔所有部分的高度都随之改变，你需要将 pointheight 和 baseheight 变量改为包含使用高度变量及乘法或除法运算符的表达式。你希望 pointheight 是 height 的两倍，baseheight 是 height 的一半。例如，如果我希望尖塔顶点的高度是尖塔侧面高度的三倍，我会将代码更改为 `pointheight = height * 3` 和 `baseheight = height / 2`。

做出这些更改后，当你更改高度变量时，尖塔的所有部分都会改变大小。

你不需要更改程序的其他任何部分。

你可以通过更改原始高度变量并重新运行程序来测试该程序。如果将高度变量更改为 3，你的尖塔将如图 3-9 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_82_0.png)

图 3-9：只需更改高度变量，就可以让尖塔变得更高。

因为你使用高度变量来设置 pointheight 和 baseheight 的值，所以更改尖塔非常简单。尝试将原始高度变量更改为几个不同的数字来玩玩这段代码。每次都重新运行程序，看看会发生什么！

## 指数

你可以使用指数来表示一个数字应该乘以自身多少次。例如，3^4（三的四次方）是 3 * 3 * 3 * 3 的简写形式。

在 Python 中，** 是指数运算符。你想相乘的数字（底数）放在运算符左边，而你想乘以自身的次数（指数）放在右边。

假设你想开始一个 Minecraft 农场。你需要耕种四块土地。你希望每块土地都是四个方块，这样就能种很多小麦。从数学上讲，你可以将其写为 4 * 4 * 4，或 4**3。以下是计算你种了多少小麦的代码：

```
wheat = 4 ** 3
```

你的答案应该是 64 块小麦地，因为 4 * 4 等于 16，而 16 * 4 等于 64。

## 括号与运算顺序

当你在一个表达式中使用多个数学运算符时，需要小心如何安排它们。不同的运算符具有不同的优先级。当使用多个运算符时，除法和乘法会先从左到右求值，然后再计算加法和减法。让我们看看这个表达式是如何求值的：

```
mooshroom = 5 * 2 - 1 + 4 / 2
```

因为乘法和除法总是在加法和减法之前进行，Python 先从左边开始，将 5 乘以 2 得到 10，然后将 4 除以 2 得到 2。这样就得到了 10 - 1 + 2。接下来，Python 再次从左边开始，用 10 减去 1，然后将 2 加到结果上，将 mooshroom 设置为 11。

但你可以通过使用括号来控制运算顺序。带有括号的表达式中的运算符会先对括号内的操作求值，然后再处理其他内容。让我们看看括号如何改变运算顺序。首先，这里是一个不使用任何括号的语句：

```
zombiePigmen = 6 * 3 - 2
```

这样写，zombiePigmen 最终的值为 16，因为 6 乘以 3 等于 18，18 减去 2 等于 16。但是，加上括号后，结果会改变：

```
zombiePigmen = 6 * (3 - 2)
```

zombiePigmen 现在的值是 6 了！不遵循通常的顺序，Python 先用 3 减去 2，结果为 1，然后将 6 乘以 1 得到 6。

当你希望计算按特定顺序进行时，使用括号告诉 Python 先做什么。这能让你对 Python 有更多的控制权。

## 实用数学技巧

在接下来的章节中，我将教你另外两项数学技能来提升你的 Python 编程水平，然后我们将把迄今所学的内容结合起来，进行最后一次任务。

### 简写运算符

你经常会想对一个变量使用运算符，然后将结果存回同一个变量。例如，你可能想给现有的羊群增加五只羊：

```
sheep = 6
sheep = sheep + 5
```

但不断输入 sheep = sheep + 5 久而久之可能会让人厌烦。别担心，有一种更短的方法！Python 有简写运算符，允许你对变量使用数学运算符，并将结果重新赋值给同一个变量。以下是四个简写运算符：

- 加法（+=）
- 减法（-=）
- 乘法（*=）
- 除法（/=）

例如，你可以使用加法简写运算符重写羊的示例：

```
sheep = 6
sheep += 5
```

sheep 的值等于 11，和之前一样。

### 玩转随机数

使用随机数是为程序增添神秘感和乐趣的一种方法。你永远不知道最终会得到什么！许多现实世界的棋盘游戏都依赖随机数：想想你玩过多少次需要掷骰子来决定能移动多少格的游戏。掷骰子是随机数在行动中的经典示例。

Python 可以轻松为你生成随机数，所以让我们模拟掷骰子。生成的数字应在 1 到 6 之间：

```
import random
diceValue = random.randint(1, 6)
```

当你想要创建随机数时，请确保在程序开头包含 import random。randint() 函数生成一个整数值，程序可以像使用任何其他数字一样使用它。你放在括号内作为参数的数字告诉 randint() 在第一个数字和第二个数字之间生成值。在此示例中，生成的数字可以是 1、2、3、4、5 或 6。

你可以使用 randint() 将随机数添加到变量的值中，甚至可以生成负数。让我们来看看！

```
import random
score = 0
score += random.randint(0, 99)
points += random.randint(-99, 99)
```

Python 可以添加到 score 中的最小数字是 0，最大是 99。另一方面，由于负数参数，points 可能会被设置为低至 -99 的数字！

## 任务 #10：前往新地点超级跳跃！

在本章的最后一次任务中，你将通过存储玩家当前位置，然后向三个坐标中的每一个添加随机数，让玩家在 x、y 和 z 轴上跳跃随机距离。使用 -10 到 10 之间的随机数来更改 x 和 z 值，并确保 y 的随机值在 0 到 10 之间。

要开始，将清单 3-10 复制到 IDLE 中的新文件，并将其保存为 randomjump.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import random

pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z

❶ x = x + random.randint(-10, 10)
mc.player.setPos(x, y, z)
```

清单 3-10：不完整的随机跳跃程序

y 和 z 变量的随机数生成代码缺失，由你来添加。一旦添加完成，玩家就能跳到任何地方，就像我在图 3-10 中所做的那样。让随机性带你前往新奇刺激的地方！

目前，代码没有使用简写运算符来更改变量的值。尝试将 ❶ 处的加法表达式改为使用简写运算符。





![](img/2b5b059d88b6dd261650731fcdce517a_86_0.png)

图 3-10：我朝一个随机方向跳去，结果落在了这棵树的顶上。你最终到了哪里？

附加目标：随机方块传送

让我们让 randomJump.py 程序变得更加随机！玩家跳到随机位置后，在他们下方放置一个随机方块。你也可以改编任务 #1 中的传送之旅程序（参见第 34 页的 teleport.py），让玩家每次都传送到随机位置。如果你不小心传送到某个地方并被困住，你随时可以重新运行 teleport.py，它应该会把你传送到安全的地方。

## 你学到了什么

在本章中，你学习了如何在 Python 中进行数学运算。在本书其余部分的 Python 程序以及你未来创建的程序中，你将频繁使用加法、减法、乘法和除法。你还学习了如何生成随机数，并在一路上在 Minecraft 中创建了一些非常有用的程序。做得好！

在第 4 章中，你将学习 Python 中的字符串数据类型，它用于包含字母、符号和数字。字符串在 Minecraft 中非常有用，因为你可以使用它们向 Minecraft 的聊天窗口发布消息。你还将探索字符串来操纵 Minecraft 的聊天并做其他酷炫的事情。

# 使用字符串聊天

![](img/2b5b059d88b6dd261650731fcdce517a_87_0.png)

在第 2 章和第 3 章中，你使用了整数和浮点数，它们都是数字类型。在本章中，你将使用一种称为字符串的另一种数据类型。你可以使用字符串来处理字母和符号以及数字。

字符串可以帮助你向使用你程序的人显示数据——这是编程的重要部分。使用字符串，你可以告诉 Python 将数据输出到屏幕上，屏幕会向用户显示和传达信息。

在 Minecraft 中，你可以在各种地方使用字符串，例如向聊天窗口发布消息，这是在多人模式下与其他玩家通信的一种方式。虽然发布消息是其他版本 Minecraft 中的标准功能，但在树莓派版本中是一个隐藏功能。但你可以通过编程的力量访问此功能。你将能够与朋友分享秘密信息并炫耀你的宝藏！

你还将在本章中学习函数。如果你目光敏锐，你会注意到你已经见过一些函数了：setPos()、setTilePos()、setBlock()、setBlocks()、getPos() 和 getTilePos() 都是函数——可重复使用的代码块，可以让你更轻松地完成任务。很酷，对吧？

在本章的任务中，你将在迄今所学知识的基础上进行构建。你将使用字符串向 Minecraft 聊天窗口打印消息，并练习输入数据以在你的 Minecraft 世界中创建对象。

## 什么是字符串？

字符串数据类型包括任意数量的文本，从单个字母或符号（如 "a" 或 "8"）到大块文本。字符串中的每个字母、数字或符号都称为字符。当你想在程序中包含字母、符号、单词、句子或这些内容的组合时，你使用字符串。

使用字符串数据类型，你可以存储字母、数字和符号。所有字符串都用引号括起来。例如，这是一个字符串：

```
"Look out! There's a zombie behind you!"
```

以下也是一个字符串：

```
'Welcome to my secret base!'
```

你注意到这些示例的写法有细微差别了吗？编写字符串时，可以使用单引号或双引号：' 或 "。小心不要混用引号！如果你用单引号开始字符串，必须用单引号结束。如果你用双引号开始，必须用双引号结束。在 Python 编程语言中同时包含这两个选项是有充分理由的：例如，如果你想在字符串中使用撇号，可以安全地将其包含在双引号括起来的字符串中。

## print() 函数

向用户显示文本和其他信息对于用户交互非常重要；否则，用户将不知道你的程序中发生了什么。你向用户显示的信息称为输出。要将数据输出到用户的屏幕，你使用 print() 函数。

要输出一条消息，将字符串作为参数传递给 print() 函数：

```
>>> print("String")
```

这告诉 Python 你想向用户显示单词 String。因此，要在 Python shell 中打印 chocolate，你需要写：

```
>>> print("chocolate")
```

输出将是：

```
chocolate
```

你也可以使用 print() 打印变量的值。例如，如果你有一个名为 name 的变量，它将名称存储为字符串，并且你想将其显示到屏幕上，你可以这样做：

```
>>> name = "Steve the Miner"
```

将字符串 "Steve the Miner" 存储在 name 之后，你可以简单地写 print(name) 来显示此输出：

```
>>> print(name)
```

```
Steve the Miner
```

现在你已经了解字符串的基础知识，完成任务以向你的 Minecraft 世界说你好！

## 任务 #11：你好，Minecraft 世界

如果你想在 Minecraft Pi 中与其他玩家聊天，Minecraft Python API 允许你使用 postToChat() 函数向聊天窗口发送消息。postToChat() 函数将字符串作为参数，并将该字符串发布到 Minecraft 聊天窗口。例如，清单 4-1 将 "Hello, Minecraft World!" 发布到聊天窗口。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
mc.postToChat("Hello, Minecraft World!")
```

清单 4-1：使用 Python 在 Minecraft 聊天中发送问候。

回顾一下，参数是你在调用函数时传递给函数的信息。函数需要这些信息才能完成工作。例如，在上一章中，我们需要将数字传递给函数来定义我们希望它们做什么。在这种情况下，postToChat() 需要一个字符串，例如 "Hello, Minecraft World!"。

postToChat() 函数与 print() 函数类似。两者都可以在屏幕上显示字符串，并且两者都可以将存储字符串的变量作为参数。区别在于 print() 函数将字符串输出到 Python shell，而 postToChat() 将输出显示在 Minecraft 聊天中。

将清单 4-1 中的代码复制并保存为 `message.py`，保存在名为 `strings` 的新文件夹中。运行程序时，你应该会看到消息发布到聊天窗口中，如图 4-1 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_90_0.png)

图 4-1：我的消息已发布到聊天窗口。

尝试将不同的字符串传递给 `postToChat()`，以使其显示不同的聊天消息。

> **附加目标：你在哪里？**
> 
> 你可以使用 `mc.postToChat()` 函数向聊天窗口发布各种信息。尝试显示玩家当前的 x 坐标或他们站立的方块类型。回顾一下，`mc.player.getTilePos()` 函数获取玩家当前位置，而 `mc.getBlock()` 函数告诉你某些坐标处的方块类型。

## input() 函数

到目前为止，你的所有变量都在程序中设置，或者 *硬编码*。要更改变量的值，你需要编辑程序。如果能在程序运行时更改这些变量或接受来自玩家的 *用户输入*，那将非常方便。

向程序添加这种交互性的一种方法是使用 `input()` 函数。它将字符串打印到控制台（以告诉用户应该输入什么类型的信息），然后等待用户输入响应。尝试将此代码输入 Python shell 以查看会发生什么：

```
>>> input('what is your name? ')
```

你会看到传递给 input() 的字符串，并能够输入响应。

```
What is your name?
```

当你输入响应时，你应该会看到类似这样的内容：

```
What is your name? Craig
'Craig'
```

很棒！但是，如果你想在程序中某处使用此输入，你需要将其保存到变量中。与 Python shell 不同，在文本编辑器中创建的程序不会自动输出语句的结果。例如：

```
>>> name = input("What is your name? ")
What is your name? Craig
```

请注意，这次在输入姓名并按下 ENTER 后，程序不会自动显示你的输入。要查看保存的输入，只需将变量名作为参数传递给 print() 函数：

```
>>> print(name)
Craig
```

太棒了！现在你已将输入保存在变量中并打印了变量的值。这非常方便，因为它让你可以从用户那里获取输入并在程序的任何地方使用。让我们使用此技术将聊天消息写入 Minecraft 聊天窗口！

## 任务 #12：编写你自己的聊天消息

让我们让聊天更具交互性！你可以使用 Python shell 在 Minecraft 聊天窗口中写入消息，就像在任务 #11 中所做的那样。在本任务中，我们将编写一个略有不同的程序，将你想要发布到聊天窗口的字符串保存在名为 message 的变量中。

清单 4-2 将帮助你入门。将其复制到 IDLE 中的新文件，并将其保存为 messageinput.py，保存在你的 strings 文件夹中。

```
messageinput.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
message = "This is the default message."
mc.postToChat(message)
```

清单 4-2：如何将字符串输出到 Minecraft 聊天窗口

该程序将你想要输出到聊天窗口的消息存储在名为 message 的变量中。在这种情况下，该变量是一个字符串，内容为 "This is the default message." 然后程序将 message 传递给 postToChat() 函数，该函数将字符串输出到 Minecraft 聊天窗口。





在这个程序中，字符串是硬编码的，这意味着每次运行程序时它都会相同。但只需做一个更改，你就可以让它打印用户写的任何内容！换句话说，你可以每次运行程序时编写自己的自定义消息。你将创建你自己的聊天程序。

要使程序接受输入，请将字符串“This is the default message.”替换为 input() 函数。为 input() 函数提供一个参数，例如“Enter your message: ”。请记住将此字符串放在 input() 函数的括号内：对程序进行更改后，运行它。你应该在 Python shell 中看到显示“Enter your message: ”的提示。输入你的消息并按 ENTER。该消息将显示在 shell 和 Minecraft 聊天中，如图 4-2 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_92_0.png)

图 4-2：当我在 IDLE shell 中输入一条消息时，它会被发布到 Minecraft 的聊天中。

现在你的程序让你可以编写一条消息显示到聊天中，而不是必须在程序中编写消息。看看使用 input() 聊天是多么容易？

### 附加目标：更多消息

程序要求输入一条消息，但你能想出如何让它要求输入一条消息，等待几秒钟（使用 sleep() 函数），然后再要求输入第二条消息吗？

## 连接字符串

通常，你需要打印一组字符串的组合。这称为连接或串联字符串，而 Python 使其变得简单。

在第 3 章中，我们使用加法运算符（+）来添加数字，但你也可以使用它来串联字符串。例如：

```python
firstName = "Charles"
lastName = "Christopher"
print(firstName + lastName)
```

print() 的输出将是 "CharlesChristopher"。如果你想在值之间添加一个空格字符，可以使用加法运算符像这样添加空格：

```python
print(firstName + " " + lastName)
```

Python 通常提供多种方法来实现相同的结果。在这种情况下，你可以使用逗号来创建空格，而不是：

```python
print(firstName, lastName)
```

这两条语句都将输出 "Charles Christopher"。你还可以将硬编码字符串与碰巧是字符串的变量串联起来。只需像编写任何其他字符串一样编写该值：

```python
print("His name is " + firstName + " " + lastName)
```

这将输出 "His name is Charles Christopher"。将文本块拼合在一起很有用，但有时你会想将字符串与另一种数据类型（如整数）连接起来。Python 不允许你将字符串与整数串联；在这种情况下，你需要告诉 Python 先将整数转换为字符串。让我们试一下。

## 将数字转换为字符串

将一种变量类型转换为另一种类型很方便。例如，想象你将拥有的金苹果数量（一个整数）存储在名为 myGoldenApples 的变量中。你想向朋友炫耀你有多少个金苹果，因为它们很稀有，而且你喜欢炫耀。你可以打印一条消息，如 "My not-so-secret golden apple stash: "，后跟 myGoldenApples 中存储的值。但在将 myGoldenApples 的值包含在打印的消息之前，你必须告诉 Python 将 myGoldenApples 中的整数更改为字符串。

str() 函数将非字符串数据类型（如整数和浮点数）转换为字符串。要转换为字符串，请将要转换的值放在 str() 函数的括号内。

让我们回到你的金苹果储备。假设你已将 myGoldenApples 设置为 2，并且希望 Python 将该 2 视为字符串而不是整数。以下是打印消息的方法：

```python
print("My not-so-secret golden apple stash: " + str(myGoldenApples))
```

该语句输出字符串 "My not-so-secret golden apple stash: 2"。你也可以将浮点数转换为字符串。假设你吃掉了半个金苹果，现在 myGoldenApples 存储了 1.5 个苹果。str(myGoldenApples) 对 1.5 的作用与对 2 相同。它将 1.5 转换为字符串，以便你可以将其包含在消息中。

在将数字转换为字符串后，你可以随心所欲地串联它们！让我们享受将数字转换为字符串并串联它们的乐趣！

## 串联整数和浮点数

如果要串联两个数据片段，它们必须是字符串。但是加号既用于加法也用于串联，因此如果你串联整数、浮点数和其他数字，Python 会尝试将它们相加。你必须将数字值更改为字符串，才能使用串联将它们连接起来。

要连接两个数字而不是将它们相加，只需使用 str() 方法：

```python
print(str(19) + str(84))
```

因为你告诉 Python 将数字 19 和 84 视为字符串并串联它们，所以该语句输出 1984，而不是 103（19 和 84 的和）。

你可以在语句中随意多次使用串联。例如：

```python
print("The year is " + str(19) + str(84))
```

这行代码输出 The year is 1984。

现在你已经稍微练习了串联的使用，让我们在下一个任务中测试你的新技能！

## 任务 #13：为聊天添加用户名

当你与两人以上一起玩游戏时，很难弄清楚谁在 Minecraft 聊天中写消息。显而易见的解决方案是在消息开头包含用户的名字。在这个任务中，你将修改任务 #12 的程序，为所有发送到聊天的消息包含用户名。

在 IDLE 中打开 messageInput.py，并将其另存为同一文件夹中的名为 userChat.py 的新文件。然后添加代码，在获取消息之前先获取用户的名字作为输入。发布到聊天的消息应采用以下格式："Anna: I need TNT." 你需要使用串联来完成这个任务。

在程序中，找到这行代码：

```python
message = input("Enter your message: ")
```

在它上面一行，你需要添加另一个名为 username 的变量，并将其值设置为 input("Please enter a username: ")。添加 username 变量后，找到这一行：

```python
mc.postToChat(message)
```

使用串联，在 postToChat() 函数内连接 username 和 message 字符串。在两个字符串之间添加 ": "，以便输出在 username 变量和 message 变量之间有一个冒号和一个空格。图 4-3 显示了完成程序的输出应该是什么样子。

![](img/2b5b059d88b6dd261650731fcdce517a_95_0.png)

图 4-3：现在当我使用我的程序发布到聊天时，它会显示我的用户名。

保存你更新的程序并运行它。在 Python shell 中，系统会要求你输入用户名。输入你的名字并按 ENTER。然后系统会提示你写一条消息，也请这样做。你的用户名和消息应该显示在 Minecraft 聊天中。

### 附加目标：没有名字的用户

如果你将用户名留空并按 ENTER，会发生什么？你认为这是为什么呢？

## 使用 INT() 将字符串转换为整数

与将非字符串数据类型转换为字符串的 str() 函数类似，int() 函数将非整数数据类型转换为整数。

int() 函数与 input() 函数一起使用时很有用。input() 函数将用户输入作为字符串返回，但你通常希望在数学运算中使用此输入。为此，你首先需要使用 int() 将输入转换为整数类型。

它的工作原理如下。假设我们已经将一个整数值赋给名为 cansOfTunaPerCat 的变量，并且我们想要一个程序，告诉我们根据用户拥有的猫的数量会吃掉多少金枪鱼。以下是我们可以编写的一个程序示例：

```python
cansOfTunaPerCat = 4
cats = int(input("How many cats do you have? "))
cats = int(cats)
dailyTunaEaten = cats * cansOfTunaPerCat
```

你可以通过将一个函数放在另一个函数内部，在一行中完成同样的事情：

```python
cats = int(input("How many cats do you have? "))
dailyTunaEaten = cats * cansOfTunaPerCat
```

现在你知道如何将输入转换为整数，你可以使用它将块类型输入到 Minecraft 程序中。

## 任务 #14：使用输入创建方块

Minecraft 中有大量的方块类型。虽然你可以在创造模式中选择许多方块，但许多其他方块无法使用。然而，Minecraft 的 Python API 让你可以访问所有方块类型，并允许你使用 setBlocks() 函数设置它们。

你以前使用过 setBlocks() 函数，但你必须将方块类型硬编码到程序中。这意味着你无法在程序运行时更改它。现在你可以使用 input() 函数。通过编写接受输入的程序，每次运行程序时你都可以选择要创建的方块类型。你第一次运行程序时可以创建一个羊毛方块，第二次运行时可以创建铁矿石。

在这个任务中，你将编写一个程序，让用户决定他们想要设置哪种方块。将清单 4-3 复制到一个新文件中，并将其保存为 strings 文件夹中的 blockInput.py。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
blockType = # Add input() function here
pos = mc.player.getTilePos()
```





```
x = pos.x
y = pos.y
z = pos.z
mc.setBlock(x, y, z, blockType)
```

### 清单 4-4: 在玩家位置设置方块的代码

此程序在玩家当前位置设置一个方块。修改它，使 blockType 变量使用 input() 函数 ① 进行设置。我建议包含一个问题或其他文本提示，让用户知道要输入方块编号，而不是其他类型的输入。如果不包含提示，IDLE 只会在空行上等待，直到用户输入内容，而你希望明确程序需要用户提供一个数字。

请记住，input() 会将你的输入作为字符串返回，若要将其作为整数输入，则需要使用 int() 函数。用于收集方块类型输入的表达式应如下所示：

```
blockType = int(input("Enter a block type: "))
```

保存修改后的程序，运行它，并输入你喜欢的任何方块编号。图 4-4 显示了程序的运行结果。

![](img/2b5b059d88b6dd261650731fcdce517a_97_0.png)

图 4-4：我现在可以创建任何想要的方块了！

## 附加目标：更多交互式游戏

你可以在程序中使用任意数量的输入。目前，程序在玩家当前位置创建方块。想办法如何使用 input 来设置 x、y 和 z 变量。如果你觉得非常大胆，可以尝试使用 input 将玩家传送到特定坐标。

## 从错误中恢复

Python 使用异常处理来确保程序在发生错误时能够恢复并继续运行。例如，异常处理是管理错误用户输入的一种方法。

假设你的程序请求一个整数，但用户输入了一个字符串。通常，程序会显示一条错误消息（也称为抛出异常），然后停止运行。

使用异常处理，你可以自行管理该错误：你可以让程序平稳运行，向用户显示一条有用的错误消息——例如“请改为输入一个数字”——并给他们一个机会来修复问题，而无需重新启动程序。

try-except 语句是你可用来处理错误的一种工具。当用户输入错误时，它特别适合提供有用的反馈，并且可以在发生错误时防止程序停止。

该语句由两部分组成：try 和 except。第一部分 try 是你希望在没有错误发生时运行的代码。这段代码可能会获取输入或打印字符串。语句的 except 部分仅在 try 部分发生错误时才会运行。

想象一段询问你拥有多少副墨镜的代码（我拥有三副）：

```
try:
    noOfSunglasses = int(input("How many sunglasses do you own? "))
except:
    print("Invalid input: please enter a number")
```

此程序需要一个数字。如果你输入字母或符号，它将打印“Invalid input: please enter a number”。错误发生的原因是 int() 函数只能转换仅包含整数的字符串 ①。如果你输入一个数字，代码将正常工作，但如果你输入一个不是数字的东西（例如 many sunglasses），该输入将在 int() 函数中导致错误。

顺便说一句，你注意到这段代码有什么不同之处了吗？这是我们第一次使用需要缩进的语句，缩进是指在输入任何文本之前先输入几个空格。我将在第 6 章介绍 if 语句以及在第 7 章和第 9 章介绍 for 循环时更详细地讨论缩进。目前，只需确保你输入的代码与此书中显示的完全一致。

通常，当发生错误时，Python 会显示一条难以理解的消息，并且不会清楚地告诉用户如何修复问题。但是使用 try-except，你可以阻止 Python 的错误消息在用户输入错误数据类型时显示给用户；相反，你可以向用户提供简单、有用的操作指南。有时用户会直接按下 ENTER 键而不是输入内容。通常，这会导致错误，但使用 try-except 语句 ② 内的代码，将改为打印字符串“Invalid input: please enter a number” ②。

你可以在 try-except 语句中放入几乎任何代码，甚至包括其他 try-except 语句。在下一个任务中尝试一下！

## 任务 #15：仅允许数字

还记得你在任务 #14 中编写的程序吗？当你输入整数值时，程序完全按预期工作并创建了一个方块。但如果你输入一个字符串，程序将停止工作并显示错误，如图 4-5 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_99_0.png)

图 4-5：cake 不是一个数字，因此程序没有创建方块。

当你习惯使用 Python 时，这个错误消息很合理。但是，如果一个从未使用过 Python 的人尝试输入字符串而不是整数，会怎样？他们会收到一条无法理解的错误消息。你的任务是使用错误处理来编写一条易于理解的消息。

打开你在任务 #14 中创建的程序 blockInput.py。将程序另存为 strings 文件夹中的 blockInputFix.py。

你将修改程序，使其在请求方块编号时使用 try-except 语句。找到程序中的最后一行代码。它应该如下所示：

```
mc.setBlock(x, y, z, blockType)
```

在上述行的上方添加一个 try 语句，并在 mc.setBlock() 函数所在行的开头添加四个空格。接下来，在 setBlock() 上方添加以下代码以获取用户输入：blockType = int(input("Enter a block type: "))。

然后，在 setBlock() 函数之后的下一行编写一个 except 语句。在 except 语句内添加一行代码，将消息发布到 Minecraft 聊天中，说明方块必须是一个数字：例如，“You didn't enter a number! Enter a number next time.”。修改后的代码应该如下所示（注意行首 ① 和 ② 处的四个空格，即缩进）：

```
try:
    blockType = int(input("Enter a block type: "))
    mc.setBlock(x, y, z, blockType)
except:
    mc.postToChat("You did not enter a number! Enter a number next time.")
```

int() 函数期望将用户输入转换为整数 ①。由于我们已将 try-except 语句添加到程序中，如果用户输入包含非数字内容（例如字母或符号）的输入，将会发生错误。程序不会显示常规的 Python 错误消息，而是会向聊天输出一条字符串，要求用户仅输入数字 ②。你可能希望将聊天消息改得更礼貌一些！

当你输入完更友好的错误消息后，保存 blockInputFix.py 文件并运行它，欣赏你的成果。结果应该类似于图 4-6。

![](img/2b5b059d88b6dd261650731fcdce517a_100_0.png)

图 4-6：聊天中显示的错误消息要容易理解得多。

## 任务 #16：冲刺记录

本章的最终任务结合了你所学的关于变量（第 2 章）和数学运算符（第 3 章）的所有内容，以及向聊天发布消息。你的任务是创建一个记录保存程序：该程序将计算玩家在 10 秒内移动的距离，并在聊天中显示结果。

请记住，你可以使用以下代码使程序等待或休眠一定秒数：

```
import time    # Place this somewhere near the top of your program
time.sleep(30) # Makes the program wait 30 seconds
```

使用这个 sleep() 示例，输入以下代码以开始编写这个新程序：

```
import time
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### pos1 = mc.player.getTilePos()
x1 = pos1.x
y1 = pos1.y
z1 = pos1.z

time.sleep(10)

### pos2 = mc.player.getTilePos()
x2 = pos2.x
y2 = pos2.y
z2 = pos2.z

### Compare the difference between the starting position and ending position
xDistance = x2 - x1
yDistance =
zDistance =

### Post the results to the chat
mc.postToChat("")
```

让我们分解一下这段代码。程序获取玩家的起始位置 ①，等待 10 秒，然后在 ② 获取玩家的结束位置。要完成程序，你需要计算起始位置和结束位置之间的差值。为此，请设置 yDistance 和 zDistance 变量的值，它们从 ③ 开始。为了帮助你，我已包含 xDistance 变量的值，它应该是 x2 - x1。yDistance 和 zDistance 变量的值应该与此类似，但使用不同的变量而不是 x1 和 x2。
在最后一行，将结果输出到 Minecraft 聊天 ④。结果应采用以下格式："The player has moved x: x, y: 6, and z: -3"。使用字符串、连接以及 xDistance、yDistance 和 zDistance 变量的值来完成此操作。
将此程序保存在 strings 文件夹中，文件名为 sprint.py，并运行它。图 4-7 显示了程序的运行结果。





![](img/2b5b059d88b6dd261650731fcdce517a_102_0.png)

图 4-7: 程序结束时会显示我行进的距离。

如果程序正在运行，但你发现难以在命令行和 Minecraft 之间快速切换，请尝试在第 2 步之前添加一个三秒倒计时。将此倒计时发布到聊天中。

## BONUS OBJECTIVE: AS THE CROW FLIES

此时，程序会分别显示沿每个轴行进的距离：x 方向、y 方向和 z 方向。你如何创建并显示行进的总距离（即直线距离）作为一个整数？提示：你需要使用三角函数，具体来说是勾股定理。如果你现在不确定如何做到这一点，不用担心；你将在第 40 任务（第 141 页）中看到一个类似的程序，其中包含计算行进总距离的代码。

## WHAT YOU LEARNED

恭喜！你在本章学到了很多知识。你创建了字符串，使用 print 语句显示字符串，并使用连接将它们连接起来。你编写了接受用户输入、更改值的数据类型并处理异常的程序。在此过程中，你运用 Python 知识让你的 Minecraft 聊天更加生动。

在第 5 章中，你将学习如何控制程序的流程，并告诉你的程序如何做出决策。

# 5

# FIGURING OUT WHAT'S TRUE AND FALSE WITH BOOLEANS

![](img/2b5b059d88b6dd261650731fcdce517a_103_0.png)

你不断地在询问是非问题：下雨了吗？我的头发太长了吗？一旦你知道答案是“是”还是“否”，你就可以决定接下来做什么：带伞，或不带；剪头发，或不剪。在所有这些情况下，你的行为取决于问题的答案是“是”还是“否”。根据问题的答案决定做什么在编程中也很重要。在本章中，你将学习如何在 Python 中提问。

在编程中，你提出的问题通常涉及比较值。一个值是否等于另一个值？一个值是否比另一个值大或小？这种是非问题称为条件，答案不是“是”或“否”，而是 True 或 False。假设你问“我的金块比朋友多吗？”，换句话说，“我的金块储备是否大于朋友的金块储备？”要将该问题转化为 Python 可以理解的条件，我们必须将其表述为一个可以为真或假的陈述（例如“我的金块储备大于朋友的”）。

在 Python 中，测试条件是否为真或假非常有用，因此有一种特殊的数据类型专门用于存储 True 和 False 值。到目前为止，你已经见过几种其他数据类型：整数、浮点数和字符串数据类型。存储 True 和 False 值的数据类型是布尔数据类型。布尔值只能是 True 或 False。当你使用 Python 提问时，结果要么是 True，要么是 False。当条件为真或假时，程序员说它求值为 True 或求值为 False。

在本章中，你将使用布尔值、比较运算符和逻辑运算符来测试涉及值的不同条件。然后你将准备好进入第 6 章，在那里你将使用问题的答案来决定程序中接下来做什么。

## BOOLEAN BASICS

布尔值有点像灯开关：它要么是 True（开），要么是 False（关）。在 Python 中，你可以像这样声明一个布尔变量来表示灯是开的：

```
light = True
```

这里你将值 True 赋给变量 light。要关闭灯，你可以将值 False 赋给 light：

```
light = False
```

始终将 True 和 False 的首字母大写。如果不这样做，Python 将不会将该值识别为布尔值，而是会抛出异常，而不是对你的计算求值！

在下一个任务中，你将使用布尔值来防止玩家在游戏世界中砸碎方块。

## MISSION #17: STOP SMASHING BLOCKS!

在 Minecraft 中，砸碎方块很容易，这在你想要开采资源时很棒。但花很长时间建造一个非常酷的结构，然后不小心砸碎并摧毁它，这很令人恼火！在这个任务中，你将使你的 Minecraft 世界变得不可摧毁。

通过使用 setting('world_immutable', True) 你可以使方块不可变，这意味着它们不能被更改。setting() 代码行是一个函数，就像你见过的 setFilePos() 和 setPos() 函数一样。清单 5-1 展示了如何使世界不可变。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
mc.setting("world_immutable", True)
```

清单 5-1：防止方块被破坏的代码

setting() 函数有可以设置为 True 以打开的选项。其中一个选项是 "world_immutable"。要打开 setting() 选项，你需要在括号内的设置名称后写 True。

将清单 5-1 输入 IDLE 并将其保存为 immutableOn.py，保存在名为 booleans 的新文件夹中。运行它时，你不应该能够砸碎大多数方块，如图 5-1 所示。但当你想要再次破坏方块时会发生什么呢？将你的程序复制到一个新文件中，并将其修改为允许玩家砸碎方块。（提示：使用布尔值！）将新文件保存为 booleans 文件夹中的 immutableOff.py。

![](img/2b5b059d88b6dd261650731fcdce517a_105_0.png)

图 5-1：无论我怎么努力，方块都不会破碎！

## CONCATENATING BOOLEANS

与整数和浮点数一样，布尔值在连接之前必须转换为字符串。例如，当你想要使用 print() 函数输出布尔值时，会连接布尔值和字符串。为此，请使用 str() 函数：

```
>>> agree = True
>>> print("I agree: " + str(agree))
I agree: True
```

agree 变量存储一个布尔值。它在第二行使用 str(agree) 转换为字符串，与 "I agree: " 字符串连接，然后打印。

## COMPARATORS

你非常擅长比较值。你知道 5 大于 2，8 和 8 是同一个数字，6 和 12 不是同一个数字。计算机也擅长比较值；你只需要输入一个称为 _比较器_ 的符号来告诉它你想要哪种比较。例如，你想让它检查一个值是否大于另一个值，还是想让它检查是否小于另一个值？

Python 中的比较器（或比较运算符）让你可以比较数据。Python 使用六个比较器：

- 等于 (==)
- 不等于 (!=)
- 小于 (<)
- 小于或等于 (<=)
- 大于 (>)
- 大于或等于 (>=)

每个比较器都返回一个布尔值（True 或 False），指示条件是否满足。让我们来看看这些比较器，并探讨如何使用它们！

## EQUAL TO

当你想要知道两个值是否相同时，可以使用等于比较器 (==)。当值相同时，比较返回布尔值 True。当值不同时，比较返回 False。

例如，让我们为两个变量赋值，然后使用等于运算符来比较它们：

```
>>> length = 2
>>> width = 2
>>> length == width
True
```

结果是 True，因为 `length` 和 `width` 变量的值相同。

但如果它们不同，结果是 False：

```
>>> length = 4
>>> width = 1
>>> length == width
False
```

你可以在所有变量类型上使用等于比较器：字符串、整数、浮点数和布尔值。

注意我使用 == 来比较 `length` 和 `width`，而不是 =，后者用于设置变量。Python 使用 == 运算符来区分比较（询问两个值是否相等）和设置变量（使变量等于某个值）。请记住这个区别，以避免代码中的错误。不用担心；即使我偶尔也会犯用 = 而不是 == 的错误！

## MISSION #18: AM I SWIMMING?

现在你将使用比较器来创建一个程序，该程序会说明你是否站在水中。结果将发布到 Minecraft 聊天中。

要查找特定坐标处的方块类型，你将使用 `getBlock()` 函数。该函数将坐标作为三个参数，并将方块类型作为整数返回。例如：

```
blockType = mc.getBlock(10, 18, 13)
```

这里，我将 `mc.getBlock(10, 18, 13)` 的结果存储在名为 `blockType` 的变量中。如果坐标 (10, 18, 13) 处的方块类型是西瓜（方块值 103），则 `blockType` 变量将保存值 103。

让我们让 `getBlock()` 函数发挥作用。清单 5-2 检查玩家是否站在陆地上。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z

blockType = mc.getBlock(x, y, z)
mc.postToChat(blockType == 0)
```

清单 5-2：此代码检查玩家腿部所在处的方块类型。

这里，我获取玩家位置的三个坐标，并将这些坐标作为参数传递给 `getBlock()`。我将 `mc.getBlock(x, y, z)` 的结果存储在 `blockType` 中。表达式 `blockType == 0` 检查方块是否为空气；如果是空气，你知道你只是站在 Minecraft 世界的某个地方，表达式为 True，True 会发布到聊天中。如果不是空气，False 会发布到聊天中，所以你一定在水下，或者可能正在沙子中溺水！

复制清单 5-2 并将其保存为第 5 章目录中的 `swimming.py`。然后修改代码，使其检查玩家是否站在水中（方块类型 9）并运行它。

尝试站在水中并运行程序。确保当玩家在水中时，聊天显示 True。当玩家不在水中时，聊天应显示 False。

程序的输出应如图 5-2 所示。

> **注意** 此时，你无法连续运行此程序。每次想要检查玩家下方的方块时，都必须运行程序。这也适用于本章中的所有其他任务。





![](img/2b5b059d88b6dd261650731fcdce517a_108_0.png)

图 5-2：虽然我能看到自己站在水里，但 Python 友好地确认了这一点。

### 附加目标：我正在飞行！

对代码做一些修改，你就可以检查你下方的方块是否为空气。这将告诉你你是在飞行还是在跳跃。你要怎么做呢？

## 不等于

不等于比较器是等于比较器的相反。它不检查两个值是否相同，而是检查它们是否不同。当两个值不同时，比较结果为 True。当它们相同时，比较结果为 False。

假设你想确保一个对象是矩形但不是正方形。因为非正方形矩形的长和宽不同，你可以写一个比较来检查长和宽是否不相等：

```
>>> width = 3
>>> length = 2
>>> width != length
True
```

width != length 表达式询问 width 和 length 的值是否不同。

这个比较的结果是 True，因为 width 变量和 length 变量的值不同。

但如果这些值相同，比较将返回 False：

```
>>> width = 3
>>> length = 3
>>> width != length
False
```

不等于比较器也适用于字符串、整数、浮点数和布尔值，这与等于比较器一样。

## 任务 #19：我站在的不是空气吗？

假设你想检查你是否站在空气以外的东西里，比如水、岩浆、泥土、砾石或任何其他类型的方块。在任务 #18 中，你检查了当前位置的方块是否为空气，并想出了如何检查你是否站在水里。你可以多次复制粘贴程序，每次稍微修改一下，逐个检查岩浆、泥土、砾石等。但那会非常无聊。相反，使用不等于比较器来检查你是否在地下、被困在沙子里、在海底，甚至在岩浆中溺水！

打开任务 #18 的程序（swimming.py），并将其另存为 book3s 文件夹中的 notAir.py。删除程序的最后一行，并用清单 5-3 替换它。

```
notAir = blockType == 0
mc.postToChat('The player is not standing in air: ' + str(notAir))
```

清单 5-3：对游泳程序的修改

这段代码的最后一行将打印你是否不在空气中。比较结果存储在 notAir 变量中。当比较结果为 True 时，notAir 变量的值为 True；当比较结果为 False 时，notAir 变量的值为 False。

但第一行的比较不太正确。它目前使用等于比较器（==）检查 blockType 是否等于空气。相反，它应该使用不等于比较器（!=）检查 blockType 变量是否不等于空气。将第一行改为使用不等于比较器，而不是等于比较器。这将检查玩家当前位置的方块是否不等于空气。

运行程序时，请确保它在你站在空气中、水下、岩浆中、砾石中、沙子里，或被传送到地下时都能正常工作。当条件为真时发布到聊天中的消息如图 5-3 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_110_0.png)

图 5-3：正在水中悠闲地游泳，而水不是空气。

## 大于和小于

当你需要判断一个值是否大于另一个值时，使用大于比较器。当左边的值大于右边的值时，大于比较器将返回 True。如果左边的值小于或等于右边的值，比较将返回 False。

假设我们有一个矿车，不能提升超过 99 个黑曜石方块。只要矿车的提升限制大于它试图提升的黑曜石方块数量，这些方块就可以被提升：

```
>>> limit = 100
>>> obsidian = 99
>>> limit > obsidian
True
```

太棒了！我们的矿车可以承载任何少于 100 个黑曜石方块的数量，而 99 小于 100，所以 `limit > obsidian` 的结果为 True。但如果有人往堆里又加了一个黑曜石方块呢？

```
>>> limit = 100
>>> obsidian = 100
>>> cantlift = limit > obsidian
False
```

糟糕，限制已达到！结果现在是 False：100 不大于 100；它们相同。我们的矿车无法提升黑曜石。小于比较器的工作方式相同。

一辆在桥下行驶的货车需要知道它是否足够小，能够从桥下通过：

```
>>> vanheight = 8
>>> bridgeheight = 12
>>> vanheight < bridgeheight
True
```

在这种情况下，货车可以通过，因为它比桥高小：8 小于 12。在旅程的后面，同一辆货车可能会遇到另一座太低无法通过的桥：

```
>>> vanheight = 8
>>> bridgeheight = 7
>>> vanheight < bridgeheight
False
```

因为 8 不小于 7，结果为 false。

## 大于或等于和小于或等于

与大于比较器一样，大于或等于比较器判断一个值是否大于另一个值。与大于比较器不同的是，当值相同时，它也会评估为 True。

假设我要给所有来看我精彩程序演示的人发贴纸。我需要检查我是否有足够的贴纸给每个人：

```
>>> stickers = 30
>>> people = 30
>>> stickers >= people
True
```

我有足够的贴纸：30 等于 30，所以 stickers >= people 的结果为 True。但假设我的一个朋友觉得贴纸很酷，想要一个。现在，51 个人想要贴纸：

```
>>> stickers = 30
>>> people = 51
>>> stickers >= people
False
```

我不够贴纸：30 不大于或等于 31。看来我的朋友不能有一个贴纸。

到现在，你已经准备好应对几乎任何比较了。在 IDLE 中，也试试小于或等于比较器（<=），看看它是如何工作的。

**注意** 大于、大于或等于、小于和小于或等于比较器不适用于字符串，尽管它们适用于整数、浮点数和布尔值。

## 任务 #20：我在地面上方吗？

Minecraft 中玩家的 y 坐标显示他们在游戏中的高度。方块也使用坐标存储，这允许你使用 getBlock() 获取特定坐标的方块类型，并使用 setBlock() 在特定坐标创建方块。

要获取 Minecraft 中最高的方块，可以使用 getHeight() 函数。该函数接受 x 和 z 坐标，并返回该位置最高方块的 y 坐标，如清单 5-4 所示。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
highestBlockY = mc.getHeight(x, z)
mc.postToChat("highestBlockY")
```

清单 5-4：查找玩家当前位置最高方块 y 坐标的代码

这个程序获取玩家的当前位置，获取玩家位置最高方块的 y 坐标，然后将此值发布到 Minecraft 聊天中。

通过将此程序与大于或等于比较器结合，你可以检查玩家是否在地面上方。现在就来做吧。

复制清单 5-4 中的程序，并将其另存为 aboveGround.py。修改程序，检查玩家的 y 坐标是否大于 highestBlockY 变量。然后，添加代码以“玩家在地面上方：True/False”的格式将结果发布到聊天中。

**提示** 请记住，你可以将比较结果存储在变量中。例如，如果我想检查 y 是否大于或等于 10，并将答案存储在名为 highEnough 的变量中，我会使用以下语句：highEnough = y >= 10。

做出这些更改后运行程序。程序 False 结果的输出如图 5-4 所示。





![](img/2b5b059d88b6dd261650731fcdce517a_113_0.png)

图 5-4：我现在在一个洞穴里，所以 Python 说我很正确，我不在地面上。

## 任务 #21：我靠近家了吗？

当你在 Minecraft 世界中四处游荡时，可能会迷路并忘记家在哪里。你可能会游荡数小时，只为发现当初迷路时其实离家很近。

只需一行代码，你就可以检查自己距离游戏中任意坐标有多远。例如，你可以使用房子的坐标和当前位置来计算距离。通过添加比较器，你还可以检查自己是否在离房子一定数量的方块范围内。我们将说，如果你只离 40 个方块远，就算“靠近家”。

让我们编写一个 Python 程序来为你检查这一点！此任务的代码应检查你距离房子有多远，如清单 5-5 所示。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import math

homeX = 10
homeZ = 10
pos = mc.player.getTilePos()
x = pos.x
z = pos.z

distance = math.sqrt((homeX - x) ** 2 + (homeZ - z) ** 2)
mc.postToChat(distance)
```

清单 5-5：输出到你房子距离的代码

此代码假设你的房子位于 x = 10 和 z = 10 坐标处，这些坐标由 homeX 和 homeZ 变量设置。在这种情况下，我们不需要知道 y 坐标。我使用 getTilePos() 函数来获取玩家的位置并设置 x 和 z 值。

要计算 distance 变量，我们使用一个称为勾股定理的公式。它计算直角三角形一条边的长度，你可以在 Minecraft 中使用它来计算两点之间的距离。你可能在数学课上见过这个公式写作 a² + b² = c²，其中 a 和 b 是直角三角形的两条直角边，c 是三角形的斜边，如图 5-5 所示。在 ➊ 处，我们正在求解 c，它由变量 distance 表示。

将清单 5-5 保存为 booleans 文件夹中的 farFromHome.py。

要完成程序，请使用小于或等于比较器来检查 distance 变量的值是否小于或等于 40，并以“你的房子附近：True/False”的格式将结果发布到聊天中 ➋。使用连接将字符串与比较结果合并。更新 postToChat() ➌ 函数的内容以输出该字符串。

测试程序。当你在房子 40 个方块范围内时，你应该收到 True 消息；当你不在 40 个方块范围内时，你应该看到 False 消息。图 5-6 显示了程序的运行情况。

![](img/2b5b059d88b6dd261650731fcdce517a_114_0.png)

图 5-5：直角三角形

![](img/2b5b059d88b6dd261650731fcdce517a_114_1.png)

图 5-6：我肯定在房子 40 个方块范围内。事实上，那里就是前门！

## 逻辑运算符

在程序中，组合两个或多个比较器通常是必要的。你可能想确定两个条件是否都为真：例如，你可能想要一辆既是红色又低于 10,000 美元的汽车。

要组合两个或多个比较器，你使用逻辑运算符。与比较器一样，你可以在任何使用布尔值的地方使用逻辑运算符。逻辑运算符也称为布尔运算符。你将学习三种逻辑运算符：and、or 和 not。

### AND

当你想检查两个比较是否都为真时，请使用 and 运算符。对于带有 and 运算符的表达式为真，两个比较都必须为真。如果任一比较为假，语句将返回假。

假设我想查明一个人是否超过 18 岁并且拥有一辆汽车。我可能会编写如下程序：

```
>>> age = 21
>>> ownsCar = True
>>> age > 18 and ownsCar == True
True
```

在这里，我们在 1 和 2 处使用 and 组合两个比较器。因为该人的年龄大于 18（age > 18 计算结果为 True）并且他们拥有一辆汽车（ownsCar == True），整个表达式 age > 18 and ownsCar == True 计算结果为 True。

如果其中一个比较为假，语句将计算结果为假。假设该人不拥有汽车但年龄超过 18 岁：

```
>>> age = 25
>>> ownsCar = False
>>> age > 18 and ownsCar == True
False
```

在这里，age > 18 计算结果为 True，ownsCar == True 计算结果为 False，使整个表达式为 False。

表 5-1 总结了使用 and 运算符时所有可能的布尔组合和结果。

表 5-1：and 运算符的 True 和 False 不同组合

| 比较 A | 比较 B | A 和 B |
|---|---|---|
| 真 | 真 | 真 |
| 真 | 假 | 假 |
| 假 | 真 | 假 |
| 假 | 假 | 假 |

## 任务 #22：我是否完全在水下？

在任务 #18（第 85 页）中，你检查了玩家是否在游泳。程序根据玩家当前位置的方块是否等于水返回 True 或 False。这告诉你玩家的腿是否在水下，但无论玩家的头是否在水下，结果都一样：你如何检查玩家的腿和头是否都在水下？

通过几个简单的更改来包含 and 运算符，swimming.py 程序可以检查玩家的腿和头是否在水下。打开 swimming.py 并将其另存为 underwater.py。

进行以下更改，以便程序检查玩家是否完全在水下：

- 1. 添加第二个变量，检查玩家 y 位置 + 1 处的方块类型。该变量存储玩家头部的方块类型。将此变量命名为 blockType2。
- 2. 检查 blockType 是否等于水，以及 blockType2 是否等于水。
- 3. 使用此消息将比较结果发布到聊天中："The player is underwater: True/False"。

> 要检查 blockType 和 blockType2 是否等于水，你可以使用 and 运算符。首先，你使用表达式 blockType == 9 检查 blockType 是否等于水。其次，你使用表达式 blockType2 == 9 检查 blockType2 是否等于水。要组合这两个条件，你在中间放置一个 and 运算符，如下所示：blockType == 9 and blockType2 == 9。

运行程序时，请确保在所有三种情况下测试它是否有效（当玩家在水面上方时，当只有玩家的腿在水中时，以及当玩家完全在水下时）。图 5-7 显示了程序工作的示例。

![](img/2b5b059d88b6dd261650731fcdce517a_116_0.png)

图 5-7：玩家在水下，沿着海床奔跑。

## 附加目标：我是在隧道里吗？

检查玩家是否在泥土隧道或圆石隧道中。为此，你需要检查玩家上方和下方的方块。

### OR

or 运算符的工作方式与 and 不同。当任一或两个比较都为真时，表达式将返回 True。只要有一个比较为真，表达式仍然为真。但如果两个比较都不为真，表达式将计算结果为 False。

假设我想领养一只黑色或橙色的猫。我可以使用以下代码获取用户输入，然后查看字符串的值是 "black" 还是 "orange"：

```
catColor = input("what color is the cat? ")
myCatNow = catColor == "black" or catColor == "orange"
print("Adopt this cat: " + str(myCatNow))
```

只要 catColor 是 "black" 或 "orange"，我就会领养它。但如果是其他颜色，比如 "gray"，myCatNow 将为 False，我就不会领养这只猫。

表 5-2 包含使用 or 运算符与布尔值的所有可能组合和结果。

表 5-2：or 运算符的 True 和 False 不同组合

| 比较 A | 比较 B | A 或 B |
|---|---|---|
| 真 | 真 | 真 |
| 真 | 假 | 真 |
| 假 | 真 | 真 |
| 假 | 假 | 假 |

## 任务 #23：我是在树里吗？

本章到目前为止你创建的程序会根据玩家是否站在或位于特定方块类型上显示 True 或 False。但是，如果你想检查玩家是否在树中，该怎么办？你会怎么做？因为树由木头和树叶组成，你必须检查玩家是否站在木头或树叶上。

让我们编写一个程序。再次打开 swimming.py 并将其另存为名为 inTree.py 的新程序。





修改程序，使其检查玩家下方一个方块的方块类型。你需要使用 or 运算符来检查玩家下方的方块是树叶（方块类型 18）还是木头（方块类型 11），然后将结果发布到聊天中。

请记住，你可以使用 y = y - 1 来检查玩家下方的方块。

**注意** 虽然树木和树叶都有不同的颜色，但所有树木共享相同的方块 ID，所有树叶也共享相同的方块 ID。（唯一的例外是金合欢和深色橡树的木头和树叶，它们属于不同的方块类型。目前，我们先忽略金合欢和深色橡树。）颜色是通过第二个值设置的，你将在后面的章节中学习。

运行程序时，你应该看到与图 5-8 相同的输出。

![](img/2b5b059d88b6dd261650731fcdce517a_118_0.png)

图 5-8：我在一棵树里。

### 非

not 运算符与 and 或 or 运算符有很大不同。它用于单个布尔值或比较，并简单地将其值更改为相反值。

换句话说，not 将 True 改为 False，将 False 改为 True：

```
>>> not True
False
>>> not False
True
```

当你开始将 not 与其他逻辑运算符结合使用时，not 运算符非常有用。让我们根据你是否不饿且困倦来分配 timeForBed 的值。

```
>>> hungry = False
>>> sleepy = True
>>> timeForBed = not hungry and sleepy
>>> print(timeForBed)
True
```

not 运算符仅作用于其前面的布尔值。在这里，它反转了 hungry 变量的值，而让 sleepy 变量保持不变。因为我们之前将 hungry 设置为 False，所以现在写 not hungry 会将值更改为 True。sleepy 的值为 True。两个值现在都为 True，因此 timeForBed 为 True。

## 任务 #24：这个方块不是西瓜吗？

你很饿，想知道家里是否有食物。你最喜欢的食物是西瓜，你总是把它存放在家里的同一个位置。但你不记得还剩下多少西瓜，需要决定回家路上是否要买食物。

幸运的是，你正在学习 Python！动动脑筋，你可以编写一个 Python 程序来检查家里是否有西瓜。

在这个任务中，你将创建一个程序，用于说明在返回我的世界房子之前是否需要寻找食物。该程序将检查特定坐标处是否有西瓜。你要检查的坐标由你决定——它们可以在你的房子里、在你的农场上，或者任何你可能决定存放西瓜的地方。在这些坐标处放置西瓜也由你决定。

复制清单 5-6 并将其保存为 notAMelon.py。

```
notAMelon.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 10
y = 11
z = 12
melon = 103
block = mc.getBlock(x, y, z)

noMelon = # Check the block is not a melon

mc.postToChat("You need to get some food: " + str(noMelon))
```

清单 5-6：检查特定位置是否有西瓜的代码开头

这段代码旨在检查特定位置的方块是否是西瓜方块。我包含了一个名为 melon 的变量，用于存储西瓜的方块 ID（103）1，并且我调用了 getBlock() 方法并将结果存储在名为 block 的变量中 2。要完成这个程序，你需要完成第 3 行，检查 melon 变量是否不等于 block 变量。结果应存储在 notMelon 变量中，以便在最后一行 4 输出到我的世界聊天中。你可以用两种方式编写检查 5，以查看 melon 和 block 变量是否不等：你可以使用不等于比较器或 not 逻辑运算符。虽然程序两种方式都能工作，但请尝试在此程序中使用 not 逻辑运算符。做出更改后运行程序。结果应该类似于图 5-9。

![](img/2b5b059d88b6dd261650731fcdce517a_120_0.png)

图 5-9：我的农场上有西瓜，所以我不需要找别的食物。

- **奖励目标：储备充足的食品储藏室**

更改程序检查的方块类型。你可以检查农场上是否在种玉米，或者是否有人偷了你的前门。

## 逻辑运算符顺序

你可以在单个语句中组合任意数量的逻辑运算符。例如，这里是一个使用 and、or 和 not 的相当花哨的组合：

```
>>> True and not False or False
True
```

这段代码的求值结果为 True。你感到惊讶吗？在这个示例中，语句中的 not False 部分首先被求值为 True。这相当于：

```
>>> True and True or False
True
```

然后求值 and，True and True 的结果为 True，这相当于：

```
>>> True or False
True
```

最后，求值 or，因此 True or False 变为 True。

当 Python 求值逻辑运算符时，它使用一定的顺序。如果顺序搞错，你可能会得到意想不到的结果！以下是 Python 依次求值的顺序：

- 1. not
- 2. and
- 3. or

在 IDLE 中练习使用逻辑运算符创建语句，看看你能否猜出每个语句的结果。

## 我的数字在两个其他数字之间吗？

通常，你会想要检查一个值是否小于一个值且大于另一个值。假设你想确保你拥有 10 到 20 只狼，因为你喜欢狼并且想要超过 10 只，但 20 只或更多可能会造成问题，因为你会没食物吃。你可以使用 and 运算符来测试这个条件：

```
wolves = input("Enter the number of wolves: ")
enoughWolves = wolves > 10 and wolves < 20
print("Enough wolves: " + str(enoughWolves))
```

但你也可以用另一种方式。不要使用 and 运算符，而是将变量写在两个比较的中间：

```
wolves = input("Enter the number of wolves: ")
enoughWolves = 10 < wolves < 20
print("Enough wolves: " + str(enoughWolves))
```

如果你运行其中任何一个程序并输入介于 10 和 20 之间但不等于任一端点的数字，那么 enoughWolves 将为 True。你可以使用大于或等于运算符 (>=) 和小于或等于运算符 (<=) 来做同样的事：

```
wolves = input('Enter the number of wolves: ')
enoughWolves = 10 < wolves < 20
print('Enough wolves: ' + str(enoughWolves))
```

在这种情况下，输入 10 或 20 也会使 enoughWolves 的值为 True。

## 任务 #25：我在房子里吗？

使用 Python 代码，你可以在走到地图上的某个区域时触发酷炫的动作。你可以让秘密门在玩家走到特定方块上时打开，或者在玩家走过陷阱时将他们困在盒子里。在这个任务中，我将向你展示如何检测某人是否在你的 Minecraft 房子里。

在任务 #8（第 55 页）中，你创建了一个程序，用于自动构建建筑物的墙壁、天花板和地板。你将该程序保存为 math 文件夹中的 building.py。打开这个程序。

阅读 building.py 程序中的代码，并记下 width、height 和 length 变量的值（默认值分别为 10、5 和 6）。另外，记下你当前站立的坐标。运行构建程序来建造一座房子。

现在你已经创建了一座建筑，我们可以编写一个类似于清单 5-7 的程序，用于检查玩家是否站在其内部。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

buildX =
buildY =
buildZ =

width = 10
height = 5
length = 6

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

inside = buildX < x < buildX + width and
```

清单 5-7：检查玩家是否在房子内部的程序开头

将清单 5-7 复制到新文件并将其保存为 insideHouse.py。你将完成该程序，以便它检查玩家是否在建筑物内部。要完成该程序，请执行以下操作：

- 1. 添加建筑物的坐标（这些是你运行 building.py 程序时站立的坐标）1
- 2. 如果 width、height 和 length 变量与你在 building.py 程序中使用的不同，请将其更正 2
- 3. 完成 inside 变量的比较，以便它检查玩家的坐标是否在建筑物内部。第一部分（检查 x 位置是否在房子内）已为你完成 3。你需要添加 y 和 z 位置的比较。表达式与我为 x 位置包含的表达式类似（buildX < x < buildX + width）。
- 4. 将 inside 变量的值发布到聊天中。
- 5. 做出更改后，保存并运行程序。你应该看到类似于图 5-10 的输出。

![](img/2b5b059d88b6dd261650731fcdce517a_123_0.png)

图 5-10：我在我的卧室里，这确实在我的房子内部。

## 你学到了什么

在本章中，你使用布尔值、比较器和逻辑运算符来回答程序中的问题。在第 6 章中，你将编写基于这些问题答案来做出决策的程序。你将检查条件是否为真，并告诉程序在条件为真时运行一些代码，或在条件为假时运行不同的代码。在第 7 章中，只要条件为真，你的程序就会一直运行一段代码，并在条件变为假时停止。这就是布尔值和比较器的真正威力。它们帮助你控制程序中运行哪些代码以及代码何时运行。





# 6 使用 IF 语句制作小游戏

![](img/2b5b059d88b6dd261650731fcdce517a_125_0.png)

在第 5 章，你学习了如何在 Python 中提问。你使用了比较运算符（如 ==、!=、>、< 等等）和逻辑运算符（and、or、not）来判断一个条件或一组条件的求值结果是 True 还是 False。在本章中，你将使用这些问题的答案——即你测试的条件的结果——来决定运行什么代码。

你每天都会根据条件做决定。是夜晚吗？如果是，你就穿上钻石盔甲，带上剑去对付怪物。如果不是，你可能会把所有装备留在秘密基地。你饿了吗？如果是，你就吃些面包或苹果。如果不是，你可能会去进行一场宏大的冒险来开胃。正如你在日常生活中做决定一样，你的程序也需要根据条件执行不同的任务。

我们将使用一些 Python 代码来帮助你的程序做决定。if 语句告诉你的程序是否运行某段特定代码。if 语句的意思是“如果此条件为真，则运行此代码”。例如，你可以检查玩家是否站在禁室中，如果是，就将地板变成岩浆。或者，你可以检查他们是否在某个位置放置了某个方块，如果是，就打开一扇隐藏的门。使用条件和 if 语句，你可以开始在《我的世界》中制作自己的小游戏了。

## 使用 IF 语句

能够控制程序的执行是一项非常强大的能力；事实上，这对编程至关重要！程序员有时将这个概念称为流程控制。添加这种控制最简单的方法是使用简单的 if 语句，它在条件为 True 时运行代码。

if 语句包含三个部分：
  - if 运算符
  - 要测试的条件
  - 条件为 True 时要运行的代码主体

让我们看看 if 语句的实际运作。以下代码只有在僵尸数量超过 20 个时才会打印“那是一大群僵尸。”否则，它不会做任何事。

```
zombies = int(input("Enter the number of zombies: "))
if zombies > 20:
    print("That's a lot of zombies.")
```

这里，zombies > 20 是我们要测试的条件，print("That's a lot of zombies.") 是 if 语句的主体；它是 zombies > 20 为 True 时运行的代码。if 行末尾的冒号 (:) 告诉 Python，下一行将开始 if 语句的主体。缩进告诉 Python 哪些代码行构成这个主体。缩进意味着文本行开头有额外的空格。在 Python 中，你使用四个空格来缩进行。如果我们想在 if 语句内添加更多要运行的代码行，就会在所有这些行前面加上相同数量的空格，就像缩进 print("That's a lot of zombies.") 一样。

尝试运行这段代码几次，测试每个条件，看看会发生什么。例如，尝试输入小于 20 的数字、数字 20 和大于 20 的数字。如果你输入 22，会发生以下情况：

```
Enter the number of zombies: 22
That's a lot of zombies.
```

好的，结果很合理。让我们再运行一次，看看当条件不满足时会发生什么。

```
Enter the number of zombies: 5
```

请注意，如果条件为假，则什么都不会发生。if 语句的主体将被完全忽略。if 语句只有在条件为真时才会执行其主体中的代码。if 语句结束后，程序将继续执行 if 语句之后的那一行。

让我们看另一个示例，以更好地理解其工作原理。以下代码使用 if 语句来检查密码是否正确：

```
password = "cats"
attempt = input("Please enter the password: ")
if attempt == password:
    print("Password is correct")
print("Program finished")
```

if 语句后面的表达式是条件：attempt == password。attempt == password: 之后的缩进行是 if 语句的主体：print("Password is correct")。

只有当 attempt 变量中存储的值与 password 变量中的值相同时，代码才会打印“密码正确”。如果它们不相同，则不会打印任何内容。无论 if 语句的主体是否运行，最后一行都会运行并打印“程序结束”。

现在让我们尝试一些更具爆炸性的东西。

## 任务 #26：炸出一个陨石坑

你已经学会了如何让玩家传送和高高跳跃。现在你将让玩家周围的方块消失。

当程序运行时，玩家上方、下方和周围的方块将变成空气。这种能力非常具有破坏性，所以使用时要小心。为了安全起见，程序会询问用户是否确定要销毁方块，并且只有在用户回答 yes 时才会执行。

清单 6-1 通过删除玩家上方、下方和周围的所有方块，在玩家周围制造一个陨石坑。然后它在聊天中发布 "Boom!"。将此程序保存为 crater.py，放在一个名为 ifStatements 的新文件夹中。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
answer = input("Create a crater? Y/N ")
# Add an if statement here
pos = mc.player.getPos()
mc.setBlocks(pos.x + 1, pos.y + 1, pos.z + 1, pos.x - 1, pos.y - 1, pos.z - 1, 0)
mc.postToChat("Boom!")
```

清单 6-1：无论用户输入什么，这段代码都会创建一个陨石坑。

answer 变量使用 input() 函数询问用户是否想要创建一个陨石坑。但是，目前代码无论用户输入什么——Y、N、其他内容或什么都不输入——都会创建一个陨石坑。

要完成这个程序，你需要添加一个 if 语句来检查用户是否对问题输入了 Y。你可以在 ➊ 处将该逻辑添加到游戏中。请记住，用户的响应存储在 answer 变量中，因此你的 if 语句应该检查 answer 变量。添加 if 语句后，程序只有在玩家输入 Y 时才应运行最后三行代码。为此，你必须将这些行缩进四个空格。

请记住，setBlocks() 函数的最后一个参数应该是你想要设置的方块类型。在这里，最后一个参数是 0，即空气的方块类型。换句话说，陨石坑是通过使用 setBlocks() 将方块设置为空气来创建的。通过让玩家周围的所有方块看起来都被销毁了，即对 pos.x、pos.y 和 pos.z 的值加 1 和减 1，代码在玩家位置周围放置了一个 3x3 立方体的空气方块。这就是陨石坑。

对程序进行修改后，保存并运行它。问题“Create a crater? Y/N”将出现在 Python shell 中。输入 Y 或 N。确保 Y 是大写字母，否则程序将无法正常工作。当用户输入 Y 时，将出现一个陨石坑，如图 6-1 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_128_0.png)

图 6-1：轰！我周围有一个陨石坑。

### 奖励目标：建造一座房子

你还可以让这个程序做什么？尝试修改程序，在玩家周围建造一座房子，而不是创建一个陨石坑。

## ELSE 语句

现在我们将学习一个更高级的语句，当 if 条件为 False 时，我们想要运行另一段代码。else 语句就是为此而设的。

else 语句与 if 语句一起使用。首先，你编写一个 if 语句，在条件为 True 时运行一些代码。在 if 之后，你编写一个 else 语句，在条件求值为 False 时运行其他代码。这就像在说：“如果条件为真，就做这个。否则，就做别的事情。”

以下程序如果房间里有超过 20 个僵尸，就会打印“啊啊！僵尸！”；否则，它会打印“你知道，你们这些僵尸也没那么坏。”。

```
zombies = int(input("Enter the number of zombies: "))
if zombies > 20:
    print("Ahhh! Zombies!")
else:
    print("You know, you zombies aren't so bad.")
```

与 if 语句一样，else 语句使用冒号和缩进来指示哪些代码属于 else 语句的主体。但是，else 语句不能单独使用；必须在它之前有一个 if。else 语句没有自己的条件；else 语句的主体只有在 if 语句的条件（本例中为 zombies > 20）不为 True 时才会运行。

回到之前的密码示例，我们可以添加一个 else 语句，在密码不正确时打印一条消息，如下所示：

```
password = "cats"
attempt = input("Please enter the password: ")
if attempt == password:
    print("Password is correct.")
else:
    print("Password is incorrect.")
```

当 attempt 的值与 password 的值匹配时，条件将为 True。程序将运行打印“密码正确。”的代码。当 attempt 与 password 不匹配时，条件将为 False。程序将运行打印“密码不正确。”的代码。

如果在没有 if 语句的情况下使用 else 语句会怎样？例如，如果程序只有以下两行：

```
else:
    print("Nothing happened.")
```

Python 将无法理解发生了什么，你会得到一个错误。





## MISSION #27: 防止方块被破坏，抑或不然

在 Mission #17（第 82 页）中，你编写了一个程序，通过使用 mc.setting("world_immutable", True) 将世界设为不可变，从而阻止玩家破坏方块。该程序帮助你保护珍贵的创作免受意外或破坏者的侵害。但尽管它很有用，该程序并不够灵活。关闭它需要另一个程序，这相当不方便！

使用 if 语句、else 语句和控制台输入，你可以编写一个程序来开启和关闭不可变性。你的程序会询问你是否希望方块不可变，然后根据你的回答将 immutable 设置为 True 或 False。

打开 IDLE 并创建一个新文件。将文件保存为 immutableChoice.py，位于 ifStatements 文件夹中。按照以下说明完成程序：

- 1. 程序需要询问用户是否希望将方块设为不可变：

```
"Do you want blocks to be immutable? Y/N"
```

将此字符串作为参数添加到 input() 中，并将输入存储在名为 answer 的变量中。

- 2. 程序检查 answer 变量中存储的值是否为 "Y"。如果是，则运行以下代码：

```
mc.setting("world_immutable", True)
mc.postToChat("World is immutable")
```

将此代码复制到 if 语句中，以便仅当 answer 变量的值等于 "Y" 时才运行。不要忘记缩进！

- 3. 如果 answer 变量的值不是 "Y"，程序将运行以下代码：

```
mc.setting("world_immutable", False)
mc.postToChat("World is mutable")
```

将此代码复制到缩进的 else 语句中。

保存并运行程序。当它询问你是否希望将方块设为不可变时，输入 Y 或 N 并按 ENTER。测试程序。当你选择将方块设为不可变时，它们不应该被破坏；否则，它们应该是可破坏的。

图 6-2 显示了 shell 中的输出消息和问题。如果你输入 "N"，结果将与输入无意义的输入（如 "banana"）相同。你认为这是为什么？

![](img/2b5b059d88b6dd261650731fcdce517a_131_0.png)

图 6-2：我可以选择将世界设为不可变，现在我无法破坏任何方块。

### BONUS OBJECTIVE: 更好的界面

我们可以通过使用布尔运算符来接受 "Yes" 和 "No" 的变体（例如小写 "yes"、大写 "YES" 和单字符响应 "y"），使这个程序更加用户友好。试试看！

## ELIF 语句

使用 if 语句和 else 语句，你的程序能够在条件为 True 时运行一些代码，在条件为 False 时运行不同的代码。但如果你想要超过两个代码块运行，该怎么办？

为此，你可以使用 else-if 语句，即 Python 中的 elif。首先编写一个 if 语句，然后编写一个 elif 语句，最后编写一个 else 语句。当你一起使用这些语句时，你的意思是：“如果一个条件为 True，运行此代码。否则，如果第二个不同的条件为 True，运行一些其他代码。最后，如果这两个条件都不为 True，运行一些其他代码。”

让我们来看看。假设你在冰淇淋店决定买什么口味。你可能会说：“如果还有巧克力冰淇淋，我就买那个。如果没有巧克力，但有草莓，我就买草莓。如果既没有巧克力也没有草莓，我就买香草。”

在程序中，这个决策过程如下所示：

```python
hasChocolate = False
hasStrawberry = True

if hasChocolate:
    print("Hooray! I'm getting chocolate.")
elif hasStrawberry:
    print("I'm getting the second best flavor, strawberry.")
else:
    print("Vanilla is OK too, I guess.")
```

前两行只是为场景设定基调：我们假设今天冰淇淋店没有巧克力了，但有草莓。因此我们将 hasChocolate 设置为 False，将 hasStrawberry 设置为 True。

接下来是决策过程的逻辑：if 语句在 hasChocolate 为 True 时打印 "Hooray! I'm getting chocolate."。但在这个例子中，它是 False，所以这条消息不会被打印。相反，程序继续执行 elif 语句并测试 hasStrawberry 是否为 True。因为它是 True，所以 elif 语句体中的代码运行并打印 "I'm getting the second best flavor, strawberry."。

如你所见，这个 elif 语句有自己的条件和体。elif 语句仅在 if 语句的条件为 False 且 elif 语句的条件为 True 时才执行。

最后，elif 语句后面的 else 语句在 if 语句的条件为 False 且 elif 语句的条件也为 False 时执行。在这个例子中，如果 hasChocolate 和 hasStrawberry 都为 False，else 语句的代码将运行，打印 "Vanilla is OK too, I guess."。

作为另一个例子，让我们回到之前打印 "Aahhh! Zombies!" 的程序，当房间里有超过 20 只僵尸时。我们可以添加一个 elif 语句来在 if 语句的条件为 False 时测试另一个条件：

```
zombies = int(input("Enter the number of zombies: "))
if zombies > 20:
    print("Aahhh! Zombies!")
elif zombies == 0:
    print("No zombies here! Phew!")
else:
    print("You know, you zombies aren't so bad.")
```

我们添加一个 elif 语句来比较 zombies 和 0。如果 zombies == 0 为 True，elif 语句体中的代码将打印 "No zombies here! Phew!"。如果这个 elif 语句的条件为 False，代码将继续执行 else 语句并打印 "You know, you zombies aren't so bad."。

## MISSION #28: 赠送礼物

让我们创建一个程序，检查某个方块上是否放置了礼物，并根据礼物的不同向聊天输出不同的响应。

该程序将允许你放置两种不同的礼物之一。一种礼物是钻石方块，因为不是每个人都有那么多钻石方块，另一种是树苗。

清单 6-2 检查位置 10, 11, 12 处的方块是钻石方块、树苗还是没有礼物。但是，该程序尚未完成。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
x = 10
y = 11
z = 12
gift = mc.getBlock(x, y, z)
### if gift is a diamond block
if
### elif
### else if gift is a sapling
elif
else:
mc.postToChat("Bring a gift to " + str(x) + ", " + str(y) + ", " + str(z))
```

清单 6-2：检查你是否已送达礼物的代码开头

在 IDLE 中创建一个新文件，并将其保存为 gift.py，位于 ifStatements 文件夹中。将清单 6-2 复制到文件中。获取方块类型的代码已为你完成。方块类型存储在 gift 变量中。如果既没有放置钻石方块也没有放置树苗，else 语句将运行，并向聊天发布一条消息，指示玩家将礼物带到这些坐标。你可以将 x、y 和 z 变量中的坐标更改为任何你喜欢的位置。要完成程序，请按照以下步骤操作：

- 1. 完成 ➊ 处的 if 语句，以便它检查 gift 变量是否包含钻石方块的值（57）。如果是，使其向聊天发布这条消息：“Thanks for the diamond.”

- 2. 在第二个注释 ➋ 下方添加一个 elif 语句，以检查 gift 变量是否包含树苗的值（6）。如果是，使其向聊天发布这条消息：“I guess tree saplings are as good as diamonds…”

做出更改后，保存并运行程序。尝试在坐标处放置一个钻石方块，看看会发生什么。对树苗也做同样的操作，并且尝试在坐标处不放置任何东西。不要忘记，树苗需要种植在泥土或草方块上！在每种情况下你都能得到正确的响应吗？你需要每次重新运行程序来检查它是否有效。图 6-3 显示了我的工作程序。

![](img/2b5b059d88b6dd261650731fcdce517a_134_0.png)

图 6-3：我已将树苗作为礼物放置。

### BONUS OBJECTIVE: 赞美西瓜之神

在这个任务中，你可以使用许多不同的方块。尝试更改代码，以便它检查你是否放置了金块或西瓜作为礼物。尝试编写代码，在放置礼物方块后将其销毁。

## 链式 ELIF 语句

你可以在 if 语句中包含的 elif 语句数量没有限制。你可以有一个 elif 语句或 100 个 elif 语句。Python 只是一个接一个地对它们进行求值。

这里是一个使用“僵尸数量”程序的示例：

```
zombies = int(input("Enter the number of zombies: "))
if zombies > 20:
    print("Aaaahh! Zombies!")
elif zombies > 10:
    print("There's just half a Minecraft zombie apocalypse.")
elif zombies == 0:
    print("No zombies here! Phew!")
else:
    print("You know, you zombies aren't so bad.")
```

这里我们在 if 语句后立即添加了一个新的 elif 语句 ➊，以检查房间里是否有超过 10 只僵尸。如果有，它将打印 "There's just half a Minecraft zombie apocalypse."；否则，代码将继续执行下一个 elif。





if 和 elif 语句的顺序非常重要。如果顺序错了，有些代码可能永远不会被执行，你的程序也不会按预期运行。

例如，如果我们交换 if 语句的条件和第一个 elif 语句的条件，就会出现问题：

```python
zombies = int(input("Enter the number of zombies: "))
if zombies > 10:
    print("There's just half a Minecraft zombie apocalypse.")
elif zombies > 20:
    print("Ahhhh! Zombies!")
elif zombies == 0:
    print("No zombies here! Phew!")
else:
    print("Oh, you know, you zombies aren't so bad.")
```

这有什么问题？我们来看看当 zombies 为 22 时会发生什么。因为 22 大于 10，第一个 if 语句的条件 zombies > 10 为真，if 语句的代码会运行。一旦发生这种情况，其他 elif 和 else 语句都不会运行。程序永远不会到达 elif zombies > 20，因为它已经运行了 if 语句的代码块。这是一个 bug。

如果你从 if 语句中得到意外结果，请务必再次检查你的 if 和 elif 语句是否按正确顺序排列。

## MISSION #29: 传送到正确的位置

当 if 和 elif 语句顺序错误时，你期望运行的代码不会运行，而你不期望运行的代码会运行。这可能会在你的程序中引起奇怪的 bug。要修复程序，你需要将条件按正确顺序排列。让我们试一下。

清单 6-3 无法运行。它应该根据用户输入的点数将玩家传送到不同的位置。点数与正确位置匹配，但看起来条件顺序不正确。

玩家的点数越多，位置越好。这是代码。条件通过为每个位置传输使用 setPos() 来设置。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

points = int(input("Enter your points: "))
if points > 2:
    mc.player.setPos(112, 10, 112)
elif points < 2:
    mc.player.setPos(0, 12, 20)
elif points > 4:
    mc.player.setPos(60, 20, 32)
elif points > 6:
    mc.player.setPos(32, 18, -38)
else:
    mc.postToChat("I don't know what to do with that information.")
```

### 清单 6-3：根据你的点数，你将传送到不同的位置。

针对大于 6 点、大于 4 点、大于 2 点，以及 2 点或更少点，分别有单独的条件。

最后一行（在 else 语句内）只有在用户输入完全奇怪的内容（例如文本字符串而不是点数，或根本不输入任何内容）时才会运行。

在 IDLE 中创建一个新文件，并将其保存为 ifStatements 文件夹中的 teleportScore.py。修改程序，使条件按正确顺序排列，所有位置都能到达。使用不同的点数测试程序，以确保每个传送目的地的代码都能运行。图 6-4 显示程序无法运行。

![](img/2b5b059d88b6dd261650731fcdce517a_136_0.png)

### 图 6-4：我没想到会来到这里！

由于程序目前无法运行，当我输入 5 时，它将我传送到大于 2 点的位置，尽管我应该去大于 4 点的位置。

### 附加目标：斯科蒂，把我传上去

创建一个程序，允许你输入想要传送到的位置作为字符串，例如“castle”。使用 if 语句和 elif 语句来选择你想要传送到的位置。例如，“sea fattest”会将你传送到一个位置，而“tree house”会将你传送到另一个位置。

## 嵌套 IF 语句

假设你有一个 if 语句，如果其条件为 True，你想测试另一个条件（如果这个第二个条件为 True，则运行一些代码）。例如，如果你想让你的家基地入口更加隐秘，你可能会编写一些代码来检查你是否站在开关上。如果为真，另一行代码会检查你是否持有能打开门的秘密物品。你该怎么做？

你可以将一个 if 语句放在另一个 if 语句的代码块中。

这被称为嵌套 if 语句。

清单 6-4 是嵌套 if 语句的示例。一个简单的取款机检查你是否有足够的钱，如果有，则要求你确认取款。如果你确认，程序将执行取款。

```python
withdrawal = int(input("How much do you want to withdraw?"))
balance = 1000

if balance >= withdrawal:
    confirm = input("Are you sure? ")
    if confirm == "Yes":
        print("Here is your money.")
else:
    print("Sorry, you don't have enough money.")
```

### 清单 6-4：用 Python 编写的虚构取款机

请注意，第二个 if 语句缩进在第一个 if 语句内部。如果外部 if 语句的条件 1 为真，你的账户中有足够的钱，行 confirm = input("Are you sure? ") 将运行。然后，如果内部 if 语句的条件 2 为真，代码将打印 "Here is your money."。

## MISSION #30: 打开秘密通道

在这个任务中，你将在之前的示例基础上进行扩展。你将创建一座建筑，其中有一条秘密通道，只有在钻石方块放置在基座上时才会打开。当任何其他类型的方块放置在基座上时，地板会变成岩浆！

首先，建造一座建筑。为了快速完成，找到数学文件夹中的 building.py 程序（第 56 页）并运行它。不要给建筑添加门。在你想要编码建筑入口的外部，放置一个方块来代表基座。当你在基座上方放置一个钻石方块时，代码将在建筑侧面打开一个秘密入口。清单 6-5 提供了一些你可以用来入门的骨架代码。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 10
y = 11
z = 12

gift = mc.getBlock(x, y, z)
if gift == 0:
    # Add your code here
else:
    mc.postToChat("Place an offering on the pedestal.")
```

### 清单 6-5：在基座上放置礼物时打开秘密门的代码开头

在 IDLE 中创建一个新文件，并将其保存为 ifStatements 文件夹中的 secretDoor.py。修改此程序中的坐标，以匹配你在 Minecraft 世界中需要放置钻石方块钥匙的位置。复制清单 6-5 并为以下任务添加代码：

- 如果基座上有一个钻石方块（57），打开通往秘密房间的秘密通道。（提示：要在建筑中创建一个开口，尝试将方块设置为空气。）
- 当基座上有一个不是钻石的方块时，使玩家脚下的地板变成岩浆（10）。

你需要使用嵌套 if 语句来完成此程序。由于这是一个更复杂的程序，你应该分阶段构建和测试它。添加一个功能后，运行程序并确保该部分正常工作后再继续。调试小段代码比修复长段代码更容易。图 6-5 显示秘密通道打开。

![](img/2b5b059d88b6dd261650731fcdce517a_138_0.png)

### 图 6-5：通往神庙的秘密通道现在打开了。

### 附加目标：自动扶梯

通过修改 secretDoor.py 程序，你还能做什么？你能做一个自动门，检测玩家是否在旁边，或者做一个自动扶梯，当玩家站在楼梯底部时自动将玩家移上楼梯吗？

## 使用 IF 语句测试值的范围

如你在第 5 章中所学，你可以在 Python 中确定一个值是否在两个其他值之间。因为范围检查的结果为 True 或 False，你可以将范围检查用作 if 语句的条件，就像使用简单的小于/大于或等于/不等于比较一样。任何结果为 True 或 False 的表达式都可以是 if 语句的条件。

假设你花了一整天时间收集食材来烤一些美味的 Minecraft 蛋糕。你找到了足够烤 30 个蛋糕的食材，现在想卖掉蛋糕。买蛋糕的人必须买 1 个蛋糕但少于 30 个；否则，你不会卖蛋糕给那个人。他们不能独占所有蛋糕！

```python
cakes = int(input("Enter the number of cakes to buy: "))
if 0 < cakes < 30:
    print("Here are your " + str(cakes) + " cakes.")
elif cakes == 0:
    print("Don’t you want some delicious cake?")
else:
    print("That’s too many cakes! Don’t be selfish!")
```

如果 cakes 变量的值在 0 和 30 之间，例如 15，我们打印“Here are your 15 cakes.”否则，我们打印不同的消息。如果 cakes 的值为 0，我们打印“Don’t you want some delicious cake?”如果大于 30，我们打印“That’s too many cakes! Don’t be selfish!”

我们可以通过添加布尔运算符来测试更复杂的表达式。如果我真的很奇怪，不想让人们购买 20 到 30 之间数量的面包，我可以使用 not 运算符来实现：

```python
bread = int(input("Enter the amount of bread: "))
if not 20 <= bread <= 30:
    print("Here are your " + bread + " breads.")
else:
    print("I don’t sell that amount of bread for some reason.")
```

这里我使用 not 运算符和大于或等于比较来测试值的范围作为第一个条件。范围检查确定人们想要购买的面包数量是否在 20 到 30 之间。然后，not 将 True 翻转为 False，将 False 翻转为 True。所以如果 bread 在范围内，整个表达式的结果为 False，我们运行 else 语句中的代码。如果 bread 不在 20 到 30 的范围内——比如说是 40——整个表达式为 True，我们打印“Here are your 40 breads.”

如果有人试图购买 23 个面包，我不会让他们买。但 17 或 92 就没问题。





## 任务 #31：限制传送位置

还记得你在第 2 章中创建的传送程序吗？它叫做 teleport.py。在这个任务中，你将使用范围检查和 if 语句来限制玩家可以传送到的位置。如果你在树莓派上使用 Minecraft，游戏世界之外有一些不存在的地方，但你的程序仍然会让你传送到那里。如果你使用的是 Minecraft 桌面版，你的世界要大得多，因此你没有树莓派版游戏中相同的限制，但这个程序仍然很有用。例如，你可以在捉迷藏游戏中使用它来限制玩家可以藏匿的区域。

清单 6-6 应该从用户输入中获取 x、y 和 z 坐标，并将玩家传送到该位置。但程序不完整。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
valid = True

x = int(input("Enter x: "))
y = int(input("Enter y: "))
z = int(input("Enter z: "))

if not -127 < x < 127:
    valid = False

### check if y is not between -63 and 63
### check if z is not between -127 and 127

if valid:
    mc.player.setPos(x, y, z)
else:
    mc.postToChat("Please enter a valid location")
```

清单 6-6：限制玩家可传送位置的程序

为了限制玩家可以传送到的位置，我们创建一个名为 valid 的变量。这个变量将存储 True 或 False，以表示目的地的所有坐标是否有效。我们要求用户输入 x、y 和 z 的值。然后我们有一个 if 语句来检查 x 变量是否不在 -127 到 127 之间。如果不在，这个 x 坐标无效，valid 变量将被设置为 False。

当程序到达最后的 if 语句时，只有当 valid 为 True 时才会调用 setPos()。只有当所有三个条件都满足时，valid 才会为 True。否则，玩家无法传送，我们会发布一条聊天消息告诉用户输入一个有效的位置。

在 IDLE 中创建一个新文件，并将清单 6-6 复制到其中。将程序保存为 teleportLimit.py，放在 ifStatements 文件夹中。

完成程序，使其对 y 和 z 变量使用 if 语句和范围检查，并在值无效时将 valid 设置为 False。

当你认为程序已完成时，运行它。当你输入 x 和 z 变量在 -127 到 127 范围内，y 变量在 -63 到 63 范围内的值时，程序应该将你传送。当你输入不在这些范围内的值时，程序不应该传送你。图 6-6 显示了当用户输入无效数字时游戏的样子。

![](img/2b5b059d88b6dd261650731fcdce517a_141_0.png)

图 6-6：z 变量太大了，所以我没有传送。

## 奖励目标：保持在地面之上

传送程序的一个问题是它可能会把你传送到地下，把你困在那里。你可以对程序进行更改，防止玩家传送到地下。将用户输入的 y 坐标与 getHeight() 函数进行比较，以检查玩家是否会传送到地面之上，如果会传送到地下则阻止他们。

## 布尔运算符和 if 语句

在之前的任务中，你在 if 语句中使用了 not。你也可以使用 and 或 or。在这种情况下，if 语句的行为就像只有一个简单条件一样：如果整个表达式的求值结果为 true，语句的主体将运行。这是一个询问某人是否有蛋糕以及是否愿意给我们一些蛋糕的程序：

```python
hasCake = input("Do you have any cake? Y/N")
wouldShare = input("Would you give me some cake? Y/N")
if hasCake == "Y" and wouldShare == "Y":
    print("Yay!")
else:
    print("Boo!")
```

这段代码使用 and 运算符，因此只有当此人有蛋糕（hasCake == “Y”为 True）并且愿意分享它（wouldShare == “Y”为 True）时，Python 才会打印“Yay!”。如果其中任何一个比较结果不是 True，else 语句内的代码将打印“Boo!”。

你可以将 and 替换为 or 运算符，以便 Python 在此人要么有蛋糕，要么愿意分享蛋糕时打印“Yay!”：

```python
hasCake = input("Do you have any cake? Y/N")
wouldShare = input("Would you give me some cake? Y/N")
if hasCake == "Y" or wouldShare == "Y":
    print("Yay!")
else:
    print("Boo!")
```

如果 hasCake == "Y" 或 wouldShare == "Y" 为 True，整个表达式的求值结果为 True，我们打印“Yay!”。只有当两个条件都不是 True 时，我们才会打印“Boo!”：此人没有蛋糕，而且即使有也不愿意分享。

让我们尝试在 if 语句中使用 not 运算符：

```python
wearingShoes = input("Are you wearing shoes? Y/N")
if not wearingShoes == "Y":
    print("You're not wearing shoes.")
```

这个程序要求用户如果穿着鞋子则输入 Y，如果没有穿则输入 N。它将输入存储在 wearingShoes 中。接下来是 wearingShoes 与“Y”之间的比较，以查看它们是否相等。not 运算符会反转比较的结果——True 变为 False，False 变为 True——因此如果用户输入了 Y，比较一开始为 True，not 将其变为 False，使整个表达式为 False。我们不打印消息。如果用户没有输入 Y，比较结果为 False，not 将其变为 True。整个表达式的求值结果为 True，我们打印“You're not wearing shoes.”。

## 任务 #32：洗澡

最好的 Minecraft 房子非常注重细节。许多人在房子里加入木地板、壁炉和图片，使它们更像家。我们将更进一步，制作一个可用的淋浴间。

要让淋浴间工作，你需要使用范围检查和布尔运算符。你将创建一个淋浴区域，当玩家走进淋浴间时，水就会打开。换句话说，当玩家走到一组坐标范围内时，程序应该在他们上方创建水方块。

清单 6-7 提供了程序的基本结构，并包含一些代码行来帮助你入门。填写其余部分是你的工作。

```python
shower.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
shwX =
shwY =
shwZ =
width = 5
height = 5
length = 5
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
if shwX < x < shwX + width and
shwY < y < shwY + height, shwZ,
mc.setBlocks(shwX + width, shwY + height, shwZ + length, 8)
else:
mc.setBlocks(shwX, shwY + height, shwZ,
shwX + width, shwY + height, shwZ + length, 0)
```

清单 6-7：淋浴程序的开头

将清单 6-7 复制并将其保存为 shower.py，放在 ifStatements 文件夹中。

要完成程序，请在 shwX、shwY 和 shwZ 变量中添加淋浴间的坐标 1。接下来，在 width、height 和 length 变量中添加淋浴间的大小 2。我已包含默认值 5，但你应该更改它以使淋浴间具有你想要的大小。

完成 if 语句，以便它检查 y 和 z 变量是否在淋浴区域内 3。我已包含对 x 位置的检查来帮助你（shwX < x < shwX + width）。y 和 z 位置的表达式与此类似。提示：你将想要使用 and 将所有这些检查组合起来。

淋浴间通过 setBlocks() 函数打开和关闭 4。方块被设置为水（方块 ID 8）以打开淋浴间，以及空气（方块 ID 0）以关闭淋浴间。

最后 if/else 语句中的 setBlocks() 函数被分成两行，因为它们的参数非常长。Python 允许你这样做。它们可以写在一行上；我把它们写成两行只是为了让它们更易于阅读。

图 6-7 显示了我的淋浴间正在工作。

![](img/2b5b059d88b6dd261650731fcdce517a_144_0.png)

图 6-7：我正在洗澡。

当你运行程序时，如果你站在淋浴间里，它会在你上方创建水。水不会停止，直到你离开淋浴间并再次运行程序。玩得开心！

## 奖励目标：节约用水

添加一个时间限制，在设定的时间后关闭淋浴间。

## 你学到了什么

你的程序现在可以做出决定了。在本章中，你学习了如何在 if 语句、else 语句和 elif 语句中使用条件。在第 7 章中，你将学习 while 循环。与 if 语句一样，while 循环帮助你的程序决定做什么以及何时做。但与 if 和 else 语句不同——你使用它们在条件为真时运行一些代码，在条件不为真时运行不同的代码——while 循环在条件为真时运行代码，并不断重复运行，直到条件变为假。





# 7

# 带 WHILE 循环的舞会和花车游行

![](img/2b5b059d88b6dd261650731fcdce517a_145_0.png)

循环可以轻松地反复重复代码。与其复制粘贴相同的代码，不如使用循环来重复代码任意次。你将在本章中使用循环来让程序重复运行，而无需重新运行它们。我们将重点介绍一种名为 while 循环的 Python 循环。

## 简单的 WHILE 循环

你使用 while 循环来重复代码块。与 if 语句类似，只要条件为 True，while 循环就会执行其中的代码。也就是说，必须满足条件，语句体才会运行。while 循环与 if 语句的区别在于，if 语句中的代码最多只执行一次，而 while 循环中的代码可以重复多次。程序员称代码的重复为迭代。当循环重复时，我们说它在进行迭代。

例如，这段代码使用 while 循环打印 1 到 5 的数字：

```python
count = 1
while count <= 5:
    print(count)
    count += 1
print("Loop finished")
```

count 变量记录循环重复的次数。它的初始值为 1。while 循环中的条件检查 count 是否小于或等于 5。

注意 在第 3 章中，你学到 += 是一种简写运算符。你可以使用标准加法运算符 count = count + 1 来做同样的事情。

循环第一次运行时，count 的值为 1，小于 5。循环条件为 True，循环体开始运行。接下来，程序将 count 的值打印到 Python shell 中，然后给 count 加 1。while 循环重新开始，再次检查条件，逐步执行，直到 count 变量大于 5。循环外面还有一行最后的代码，用于打印“Loop finished”。保存此程序并运行它；你应该会看到以下输出：

```
1
2
3
4
5
Loop finished
```

尝试对代码做一些实验。修改条件，使其列出超过 5 个数字，或更改 count 变量增加的数量。以下是代码工作原理的回顾。while 语句遵循以下步骤：

- 1. 检查条件是否为 True。
- 2. 如果条件为 True：
  - a. 执行代码体。
  - b. 重复步骤 1。
- 3. 如果条件为 False：
  - a. 忽略代码体。
- 4. 继续执行 while 循环块之后的行。

让我们尝试在 Minecraft 中使用 while 循环传送到许多新地方！

## 任务 #33：随机传送之旅

在任务 #3（第 40 页）中，你将玩家传送到游戏中的不同位置。让我们使用 while 循环重写该程序，这样你就可以反复进行传送。

通过循环一些将玩家传送到随机位置的代码，你可以让程序更加强大 *并且* 更易于阅读。很酷，对吧？

以下代码将通过为变量 x、y 和 z 选择游戏世界中的随机值，将玩家传送到随机位置一次。然后它将使用这些变量设置玩家的位置。

```python
import random
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Add the count variable here
### Start the while loop here
x = random.randint(-127, 127) # Indent the code from this line
y = random.randint(0, 64)
z = random.randint(-127, 127)

mc.player.setTilePos(x, y, z)

### Add 1 to the value of the count variable here
```

不过，目前这段代码只会传送一次玩家。虽然这很酷，但你可以让它变得更棒。让我们编写一个循环，让代码重复五次，这样就能进行一场旋风之旅。

要修改代码以使用循环，请遵循以下四个步骤：

- 1. 创建一个 count 变量来控制循环 ①。
- 2. 添加一个基于 count 的条件的 while 循环 ②。
- 3. 缩进 while 语句的循环体 ③。
- 4. 每次循环时递增 count 的值 ④。

count 变量和 count 递增的目的是跟踪循环重复的次数。我将在下一节中详细介绍它们。目前，你只需要知道 count 让我们控制这段代码重复的次数。

清单 7-1 显示了添加了更改后的代码。

```python
import random
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

count = 0
while count < 5:
    x = random.randint(-127, 127)
    y = random.randint(0, 64)
    z = random.randint(-127, 127)
    mc.player.setTilePos(x, y, z)
    count += 1
```

### 清单 7-1：在游戏世界中随机传送玩家的代码

将清单 7-1 复制到新文件中，将其保存为名为 whileLoops 的新文件夹中的 randomTeleport.py，然后运行代码。你应该会看到玩家在 Minecraft 世界中飞速移动。但是代码运行得太快了！整个旅程在不到一秒钟内就结束了。让我们一起修复它。

你将使用 time 模块来减慢代码速度。请遵循以下步骤：

- 1. 在程序的第一行添加语句 import time。这将导入 Python 的 time 模块，该模块包含一组与计时等相关的实用函数。
- 2. 在 while 循环体的末尾添加行 time.sleep(10)，为程序添加 10 秒的延迟。确保缩进程序的这一新最后一行，使其位于 while 循环内！

保存程序并运行它。现在玩家应该每 10 秒传送到一个新的随机位置。图 7-1 显示了我的程序运行情况。

![](img/2b5b059d88b6dd261650731fcdce517a_148_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_148_1.png)

图 7-1：每 10 秒，程序将我传送到一个新位置。

### 附加目标：安睡

目前，程序会在每次循环结束时等待 10 秒。如果将 time.sleep(10) 语句移到循环开头，会发生什么？

## 使用计数变量控制循环

计数变量是存储程序重复次数的常见方法。你现在已经几次看到这些变量的实际应用了。让我们看看另一个示例：

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

while 循环的条件测试 count 变量的值是否小于 5。在循环体中，我更改了 count 变量的值以记录计数重复的次数。向计数变量添加值称为递增。

这段代码的最后一行将 count 变量的值增加 1。每次代码重复时，它都会检查 count 变量的新值，看它是否小于 5。当它等于或大于 5 时，循环将停止。

如果忘记递增 count 变量，你将得到一个无限循环，它会永远重复循环，如下面的示例所示：

```python
count = 0
while count < 5:
    print(count)
```

count 的值始终为 0，因为它从未被递增。因此，循环条件始终为 True，循环将永远重复。如果你不相信我，试着运行一下代码！

```
0
0
0
0
0
...
--snip--
```

要中断这个无限程序的执行，请按 CTRL-C。要修正代码，只需在循环体中添加一行 count += 1。现在你不会陷入无限循环了。呼！

计数不一定总是递增 1。在某些情况下，你可能希望以不同的值递增计数。在下面的示例中，计数每次递增 2；结果是代码打印 0 到 100 之间的所有偶数：

```python
count = 0
while count < 100:
    print(count)
    count += 2
```

你也可以使用负数来递减 count 变量的值，从而进行倒计时。以下代码从 100 倒计时到 1：

```python
count = 100
while count > 0:
    print(count)
    count -= 1
```

这个示例与之前的示例之间唯一的区别是条件。在这里，我使用了大于比较器（>）。只要 count 大于 0，循环就继续；当 count 达到 0 时，循环停止。

> 用于控制循环的变量不一定总是叫做 count。你可以称它为 repeats 或任何你想要的名称。如果你查看其他人的代码，你会看到各种各样的不同名称。

## 任务 #34：水之诅咒

让我们尝试一些有点恶劣的事情，为玩家编写一个只持续很短时间的诅咒。电子游戏中的诅咒可能会以某种方式削弱角色，例如减慢他们的速度或使他们变弱，通常只持续一小段时间。

我们将创建一个诅咒程序，每秒在玩家位置放置一个流动的水方块，持续 30 秒。这将使玩家难以移动而不被流动的水推来推去。

以下代码在玩家位置放置一个流动的水方块：

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
pos = mc.player.getPos()
mc.setBlock(pos.x, pos.y, pos.z, 8)
```





这段代码只会在玩家当前位置放置一个水方块。你的任务是让它重复执行。最终代码应重复30次，循环的每次迭代应持续1秒。

将此代码保存为 whileLoops 文件夹中的 waterCurse.py 并运行一次以确保其正常工作。在程序停止前，你应该看到玩家位置处出现一个水方块。

让我们讨论一下接下来要添加什么来让这个诅咒持续下去。使用你所学的 while 循环和计数变量知识来完成以下操作：

- 1. 向程序中添加一个计数变量。
- 2. 向程序中添加一个循环来重复最后两行代码。循环应重复30次。
- 3. 在循环结束时递增计数变量。
- 4. 导入 time 模块（在程序的第一行），然后在 while 循环的最后一行添加 1 秒的休眠。

保存程序并测试它。当你在游戏世界中走动时，程序应每秒创建一个水方块，持续30秒。如果卡住了，请返回任务 #33（第125页）的步骤寻求帮助。

图 7-2 展示了诅咒的实际效果。

![](img/2b5b059d88b6dd261650731fcdce517a_151_0.png)

图 7-2：哦不！我被一场小洪水跟踪了。

> **奖励目标：更快的洪水**
>
> 你如何让循环以两倍的速度重复（每半秒一次），同时仍然持续30秒？

## 无限 while 循环

在大多数情况下，while 循环中的布尔条件最终变为 False 非常重要；否则，循环将永远迭代，你的计算机可能会崩溃。

但有时你可能希望编程一个无限循环。例如，视频游戏通常使用无限循环来检查用户输入并管理玩家移动。当然，这些视频游戏包含一个退出按钮，以便你在需要休息时暂停或停止无限循环！

创建无限循环的一种简单方法是在定义 while 循环时使用 True 条件，如下所示：

```
while True:
    print("Hello")
```

这段代码将永远重复，一遍又一遍地打印字符串“Hello”。无论你是否有意创建无限循环，在 Python shell 中按 CTRL-C 都是停止它的常用方法。在 IDLE 中，你也可以选择 Shell ▶ 重启 Shell 来停止循环。

请注意，放置在无限 while 循环之后的任何代码都永远不会运行。在以下示例中，最后一行代码由于前面的无限 while 循环而无法到达：

```
while True:
    print("Hello")
print("This line is never reached")
```

虽然无限循环有时可能很棘手，但你也可以创建它们来做很多酷的事情。让我们来试试！

## 任务 #35：花朵踪迹

你在本任务中将编写的程序类似于任务 #34 中的程序，但你不是放置水方块，而是在玩家身后创建一条花朵踪迹。花朵比洪水好得多！

打开 whileLoops 文件夹中的文件 waterCave.py，然后将其另存为 flowerTrail.py。

为了在玩家在游戏中走动时出现一条无限的花朵踪迹，请对程序进行以下更改：

- 1. 将 while 循环的条件更改为 True。
- 2. 删除计数变量和递增语句。
- 3. 将 setBlock() 函数中的方块类型参数从 8 更改为 38。
- 4. 将 sleep() 函数中的参数值减小到 0.2，以便每秒出现五朵花。
- 5. 保存程序并运行它。图 7-3 显示了你应该看到的效果。

![](img/2b5b059d88b6dd261650731fcdce517a_153_0.png)

图 7-3：看看所有美丽的花朵！

### 奖励目标：破坏踪迹

flowerTrail.py 程序非常灵活。尝试更改程序放置的方块类型。一个有趣的尝试方块类型是爆炸性 TNT（setBlock(x, y, z, 46, 1)）。注意 46 后面的额外参数 1，这是 TNT 方块类型。1 设置 TNT 的状态，使其只需击中即可引爆，而不需要打火石和钢。只需在指向 TNT 时单击几次鼠标左键即可让它爆炸！

## 花哨的条件

因为 while 循环期望其条件为布尔值，所以你可以使用迄今学过的任何比较运算符和布尔运算符。例如，你已经看到大于和小于运算符的工作方式与早期章节中一样。

但你还可以用其他方式使用比较运算符和布尔运算符来控制 while 循环。让我们来看看！

我们将从编写一个更具交互性的条件开始。以下代码在循环开始前创建 continueAnswer 变量，并检查其值是否等于 "Y"。请注意，我们不能将 continue 用作变量名，因为它是 Python 中的保留字。

```python
continueAnswer = "Y"
coins = 0
while continueAnswer == "Y":
    coins = coins + 1
    continueAnswer = input("Continue? Y/N")
print("You have " + str(coins) + " coins")
```

在 while 循环的最后一行，程序会询问用户输入。如果用户按下除了“y”以外的任何键作为响应，循环将退出。用户可以反复按下 Y 和 y 和 Y，每次 coins 变量的值都会增加 1。

请注意，被检查的变量 continueAnswer 在循环开始前就已创建。如果不是这样，程序会显示错误。这就是为什么我们用来测试条件的变量必须在尝试使用之前存在，并且在程序第一次到达 while 循环时必须为 True；否则，条件不会满足，while 循环的主体语句将永远不会执行。

## 任务 #36：潜水比赛

让我们用 while 循环和等于（==）比较运算符来玩得开心一点。在这个任务中，你将创建一个小游戏，玩家在水下潜水尽可能长的时间。程序将记录他们在水下停留的秒数，并在程序结束时显示他们的得分。为了祝贺玩家，如果他们在水下停留超过6秒，程序会向他们洒花。

以下是一些入门代码：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

score = 0
pos = mc.player.getPos()
blockAbove = mc.getBlock(pos.x, pos.y + 2, pos.z)

### Add a while loop here
time.sleep(1)
pos = mc.player.getPos()
blockAbove = mc.getBlock(pos.x, pos.y + 2, pos.z)
score = score + 1
mc.postToChat("Current score: " + str(score))
mc.postToChat("Final score: " + str(score))

if score > 6:
    finalPos = mc.player.getPos()
    mc.setBlocks(finalPos.x - 5, 5, finalPos.y + 10, finalPos.z - 5,
                 finalPos.x + 5, finalPos.y + 10, finalPos.z + 5, 38)
```

将程序保存为 whileLoops 文件夹中的 divingContest.py。score 变量记录玩家在水下的秒数。

运行代码看看会发生什么。目前，程序不完整：它只检查一次玩家是否在水下，然后就结束了。

在修复此问题之前，让我们先看看代码的其余部分做什么。`blockAbove` 变量存储玩家头部位置的方块类型 ①。例如，如果玩家的头在水下，该变量将存储值 8（表示该方块是水）。在代码的后面，你将设置 `blockAbove` 以存储玩家头部上方方块的值 ②，这样当你创建 while 循环时，它会将 `blockAbove` 更新为玩家头部当前上方的方块。在 ③，程序每秒为玩家在水下的时间加 1 分，在 ④，它使用 `if` 语句在得分大于 6 时在玩家上方创建一阵花雨。

由你来向程序添加一个循环，在 ⑤ 处使用 `blockAbove` 变量作为条件。让 while 循环检查 `blockAbove` 是否等于水（方块类型 8）或等于流动的水（方块类型 9）。你可以在 while 循环中使用以下条件来检查这一点：`while blockAbove == 8 or blockAbove == 9`。这会检查玩家当前是否在水下，并且每次循环重复时都会继续检查玩家是否在水下。

要测试你的程序，请找到至少有三个方块深的水并潜入其中。只有当你已经在水下时，程序才会运行。当你运行程序时，它应该开始显示你在水下的秒数。过一段时间后，游向水面。程序应该显示你的得分，如果你在水下停留了6秒或更长时间，它会向你洒花。图 7-4 显示了玩家在水下以及显示的秒数。图 7-5 显示了你获胜时出现的花朵。

![](img/2b5b059d88b6dd261650731fcdce517a_155_0.png)

图 7-4：我正在水下屏住呼吸，显示了我在水下的秒数。





![](img/2b5b059d88b6dd261650731fcdce517a_156_0.png)

图 7-5：我赢得了属于我自己的花朵庆典！

## 附加目标：你是赢家

尝试在程序末尾的 `if` 语句中编写更多代码来添加额外奖励。如果玩家获得高分，你可以给他们一个金方块。尝试添加多个难度级别，为每个级别设置不同的奖励。

## 布尔运算符和 while 循环

当你希望循环使用多个条件时，可以将 `and`、`or` 和 `not` 等布尔运算符与 while 循环一起使用。例如，以下循环将在用户未输入正确密码且尝试次数不超过三次时继续迭代。

```
password = "cats"
passwordInput = input("Please enter the password: ")
attempts = 0

while password != passwordInput and attempts < 3:
    attempts += 1
    passwordInput = input("Incorrect. Please enter the password: ")

if password == passwordInput:
    print("Password accepted.")
```

while 循环条件 ① 执行两项任务：它检查密码是否与用户输入不同（`password != passwordInput`），并检查用户尝试输入密码的次数是否不超过三次（`attempts < 3`）。`and` 运算符允许 while 循环同时检查两个条件。如果条件为 False，循环会递增 attempts 变量并要求用户重新输入密码。如果用户输入正确密码，或 attempts 变量大于 3，循环将结束。循环结束后，程序仅在用户输入正确密码时才会输出 "Password accepted"。

## 在 while 循环中检查值范围

你也可以使用 while 循环检查某个范围内的值。例如，以下代码检查用户输入的值是否在 0 到 10 之间。如果不是，循环将退出。

```
position = 0
while 0 <= position < 10:
    position = int(input("Enter your position 0-10: "))
    print(position)
```

如果 position 变量大于 10，循环不会重复。如果值小于 0，情况也一样。在 Minecraft 中，当你检查玩家位置是否在游戏中的某个区域时，这很有用，如你在下一个任务中将看到。

## 任务 #37：制作舞池

是时候跳舞了！但在你展示一些炫酷舞步之前，你需要一个舞池。本任务中的程序将生成一个舞池，只要玩家站在舞池上，它就会每半秒闪烁不同的颜色。

以下是代码的开头部分。它在玩家当前位置创建一个舞池，并使用 if 语句更改颜色。但代码尚未完成。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

pos = mc.player.getTilePos()
floorX = pos.x - 2
floorY = pos.y - 1
floorZ = pos.z - 2
width = 5
length = 5
block = 41
mc.setBlocks(floorX, floorY, floorZ,
             floorX + width, floorY, floorZ + length, block)
while floorX < pos.x < floorX + width and # Check z is within the floor
    if block == 41:
        block = 57
    else:
        block = 41
```

```
mc.setBlocks(floorX, floorY, floorZ,
             floorX + width, floorY, floorZ + length, block)
pos = mc.player.getTilePos()
time.sleep(0.5)
```

打开 IDLE，创建一个新文件，并将程序保存为 *danceFloor.py*，保存在 *whileLoops* 文件夹中。该代码基于玩家当前位置 1 构建舞池，并将舞池的位置和大小存储在 *floorX*、*floorY*、*floorZ*、*width* 和 *length* 变量中。在 while 循环内，代码使用 if 语句交替舞池所用的方块 2，使舞池看起来像是在闪烁。

要使程序正常工作，你需要更改 while 循环的条件，以检查玩家的 z 坐标是否在舞池上 3。换句话说，检查 pos.z 是否大于或等于 floorZ 且小于或等于 floorZ 加上 length。为获得指导，请查看我如何使用 (floorX <= pos.x <= floorX + width) 检查 pos.x 是否在舞池上。图 7-6 展示了舞池的实际效果！

![](img/2b5b059d88b6dd261650731fcdce517a_158_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_158_1.png)

图 7-6：我在舞池上展示我的舞步。

完成程序后，保存并运行它。舞池应该出现在玩家下方，并每半秒变化一次。跳舞一会儿——玩得开心！完成后，离开舞池并确保它停止闪烁。除非你再次运行程序来创建新的舞池，否则它不会再次启动。

## 附加目标：派对结束

当玩家在舞池上跳完舞后，让舞池消失。为此，在循环结束时将舞池更改为空气。

## 嵌套 if 语句和 while 循环

你可以通过在 while 循环中使用 if 语句和嵌套 if 语句来编写更强大的程序。你可能已经注意到任务 #37（第 135 页）代码中有一个嵌套 if 语句。

在以下示例中，嵌套 if 语句检查最后打印的单词，并决定是否打印单词 "mine" 和 "craft"。循环重复 50 次。

```
word = "mine"
count = 0
while count < 50:
    print(word)
    if word == "mine":
        word = "craft"
    else:
        word = "mine"
```

word 变量存储将要打印的第一个单词。循环中的 if 语句检查当前单词是否为 "mine"，如果是，则将单词更改为 "craft"，并在循环的下一次迭代中打印它。如果单词不是 "mine"，则将其更改为 "mine"。这是一个无限循环，所以请务必使用 CTRL+C 退出！

你还可以将 elif 语句和其他 while 循环嵌套在 while 循环中。

以下程序询问用户是否要打印 1 到 100 万之间的所有数字：

```
userAnswer = input("Print the numbers between 1 and 1000000? (yes/no): ")
① if userAnswer == "yes":
    count = 1
②     while count < 1000000:
        print(count)
        count += 1
```

if 语句检查用户的输入是否为 yes ①。如果是，程序将运行 if 语句中嵌套的循环 ②。如果输入是其他任何内容，程序将不会运行循环并会结束。

## 任务 #38：迈达斯之触

迈达斯是传说中的国王。他触碰的一切都变成了金子。你的任务是编写一个程序，将玩家下方的每个方块都变成金子——当然，空气和水除外，否则你就会惹上大麻烦了！回想一下，金方块的值为 41，静水是 9，空气是 0。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

air = 0
water = 9

### Add an infinite while loop here
pos = mc.player.getTilePos()
blockBelow = mc.getBlock(pos.x, pos.y - 1, pos.z)

### Add if statement here
mc.setBlock(pos.x, pos.y - 1, pos.z, 41)
```

打开 IDLE 并创建一个新文件。将文件保存为 `midas.py`，保存在 `whileLoops` 文件夹中。你需要为程序添加一些内容，使其能够完成所需功能。首先，你将添加一个无限 **while** 循环 ➊。请记住，无限 **while** 循环的条件始终为 True。你还需要添加一个 **if** 语句，检查玩家下方的方块是否不等于空气且不等于静水 ➋。玩家下方方块的值存储在 `blockBelow` 变量中，空气和水的值存储在 `air` 和 `water` 变量中。

完成程序后，保存并运行它。玩家身后应该留下一条金子轨迹。当你跳入水中或在空中飞行时，你下方的方块不应发生变化。图 7-7 展示了程序的实际效果。

![](img/2b5b059d88b6dd261650731fcdce517a_160_0.png)

图 7-7：我走过的每个方块都变成了金子。

要退出无限循环，请在 IDE shell 中转到 Shell > 重启 Shell，或点击 shell 并按 CTRL-C。

## 附加目标：我是个犁地人

你可以修改 midas.py 以服务于各种目的。你会如何修改它，使其自动将泥土方块变成锄过的农田？那将泥土方块变成草方块呢？

## 使用 break 结束 while 循环

使用 while 循环时，你可以完全控制循环如何以及何时结束。到目前为止，你只使用条件来结束循环，但也可以使用 break 语句。break 语句允许你的代码立即退出 while 循环。让我们来看看这个概念！

使用 break 语句的一种方法是将它们放在循环中嵌套的 if 语句中。这样，当 if 语句的条件为 True 时，循环会立即停止。以下代码会不断询问用户输入，直到他们输入 "exit"。

```
while True:
    userInput = input("Enter a command: ")
    if userInput == "exit":
        break
    print(userInput)
print("loop exited")
```

这是一个无限循环，因为它使用了 while True。每次循环重复时，它都会要求用户输入命令 2。程序使用 if 语句检查输入是否为 "exit" 3。如果输入满足条件，break 语句将停止循环重复 4，程序将继续执行循环体后面的那一行，在 Python shell 中打印 "loop exited" 5。

## 任务 #39：使用循环创建持久聊天

在任务 #13（第 72 页）中，你创建了一个程序，使用字符串、input 和 output 将用户的消息发布到聊天中。虽然这个程序很有用，但相当有限，因为每次想要发布新消息时都必须重新运行程序。

在这个任务中，你将使用 while 循环改进聊天程序，以便用户可以在不重新启动程序的情况下发布任意多条消息。





打开 strings 文件夹中的 userChat.py 文件，然后将其另存为 whileLoops 文件夹中的 chatLoop.py。

如果你想在不重新运行程序的情况下随时发布新消息，请将以下内容添加到你的代码中：

- 向程序中添加一个无限 while 循环。
- 向循环中添加一个 if 语句，以检查用户的输入是否为 "exit"。如果输入为 "exit"，则循环应中断。
- 确保在循环开始之前定义 userName 变量。

添加更改后，保存程序并运行它。Python shell 中的提示将要求你输入用户名。执行此操作并按 ENTER。然后程序将要求你输入一条消息。输入一条消息，然后按 ENTER。程序将不断要求你输入消息，直到你输入 exit。图 7-8 显示了我的聊天程序正在运行。

![](img/2b5b059d88b6dd261650731fcdce517a_162_0.png)

图 7-8：我正在和自己聊天。

### 奖励目标：区块聊天

扩展聊天功能，以便用户可以创建方块。例如，如果用户输入 "wool"，程序会创建一个羊毛方块。你可以通过向 if 语句添加 elif 语句来检查用户输入，从而实现此功能。

## WHILE-ELSE 语句

与 if 语句类似，while 循环可以有由 else 语句触发的次要条件。

当 while 语句的条件为 False 时，else 语句将执行。与 while 语句的主体不同，else 语句只执行一次，如下所示：

```python
message = input("Please enter a message.")

while message != "exit":
    print(message)
    message = input("Please enter a message.")
else:
    print("User has left the chat.")
```

只要输入的消息不等于 "exit"，此循环就会重复。如果消息为 "exit"，循环将停止重复，并且 else 语句的主体将打印 "User has left the chat."。

如果在 while 语句中使用 break 语句，则不会执行 else。以下代码与前面的示例类似，但包含一个嵌套 if 语句和一个 break 语句。当用户输入 abort 而不是 exit 时，聊天循环将退出，而不会将 "User has left the chat." 消息打印到聊天中。

```python
message = input("Please enter a message.")

while message != "exit":
    print(message)
    message = input("Please enter a message.")
    if message == "abort":
        break
else:
    print("User has left the chat.")
```

if 语句检查输入的消息是否为 "abort"。如果为 True，break 语句将运行并且循环将退出。因为使用了 break 语句，else 语句的主体将不会运行，并且不会打印 "User has left the chat."。

## 任务 #40：冷热游戏

在此任务中，我们将在 Minecraft 中创建一个冷热游戏。如果你从未玩过，其想法是你的朋友隐藏一个物体，而你必须找到它。你的朋友会根据你离物体有多远来给你提示。如果你靠近，你的朋友会说 "Hot"，如果你很远，他们会说 "Cold"。当你就在物体旁边时，他们会说 "You're on fire!"，如果你非常远，他们会说 "Freezing!"。

游戏的目标是找到并站在随机放置在游戏世界中的钻石方块上。在此版本的游戏中，你将独自游玩，Python 程序会告诉你离隐藏方块有多远。当你站在钻石方块上时，游戏结束。

清单 7-2 在随机位置放置一个方块。

```python
from mcpi.minecraft import Minecraft
import math
import time
import random
mc = Minecraft.create()

destX = random.randint(-127, 127)
destY = random.randint(-127, 127)
destZ = mc.getHeight(destX, destZ)
block = 57
mc.setBlock(destX, destY, destZ, block)
mc.postToChat("Block set")

while True:
    pos = mc.player.getPos()
    distance = math.sqrt((pos.x - destX) ** 2 + (pos.z - destZ) ** 2)
    if distance > 100:
        mc.postToChat("Freezing")
    elif distance > 50:
        mc.postToChat("Cold")
    elif distance > 25:
        mc.postToChat("Warm")
    elif distance > 12:
        mc.postToChat("Boiling")
    elif distance > 6:
        mc.postToChat("On fire!")
    else:
        mc.postToChat("Found it")
```

清单 7-2：冷热程序的开头

在随机放置方块之前，程序会确保方块不会被放置在地下。为此，它使用 getHeight() 函数，该函数查找游戏中任何位置的最高 y 坐标（即地表）的方块。然后它在随机位置放置一个钻石方块。此处的代码计算到钻石方块的距离。它使用 sqrt() 函数，该函数位于 math 模块中——这就是为什么程序开头需要 import math 的原因。sqrt() 函数计算一个数的平方根。

清单 7-2 使用一种称为勾股定理的公式。该公式使用三角形的两条边来计算第三条边的长度。在此示例中，我使用玩家到隐藏方块在 x 轴和 z 轴上的距离来计算到隐藏方块的直线距离。

程序显示的消息取决于你离方块有多远，你可以使用 if 语句和 distance 变量来找出这一点。如果你非常远，程序会显示 "Freezing"；如果你非常近，程序会显示 "On fire!"。

将清单 7-2 复制到 IDLE 中的一个新文件，并将程序另存为 whileLoops 文件夹中的 blockHunter.py。

目前程序可以运行，但找到方块时不会结束。要完成代码，你需要在玩家与方块的距离为 0 时添加一个 break 语句。

完成程序后，保存并运行它。将生成一个随机方块，你需要找到它。当你找到方块并站在上面时，程序应该停止。图 7-9 显示我刚刚找到了方块。

![](img/2b5b059d88b6dd261650731fcdce517a_165_0.png)

图 7-9：我已经找到了方块，现在只需要站在上面。

### 奖励目标：计时挑战

blockHunter.py 程序给你足够的时间来找到方块。你能想出一种方法来显示玩家找到方块所需的时间，甚至限制他们玩游戏的时间吗？

## 你学到了什么

做得好！你已经了解了很多关于 while 循环的知识。你可以创建 while 循环和无限 while 循环，并可以使用带有条件和布尔运算符的循环。使用循环，你现在可以编写重复代码的程序，这将为你节省大量时间，以便你专注于掌握 Minecraft。在第 8 章中，你将学习使用函数创建可重用代码的另一种方法。

# 函数赋予你超能力

![](img/2b5b059d88b6dd261650731fcdce517a_167_0.png)

函数是执行特定任务的可重用代码块。假设你想编写在 Minecraft 中建造树木的代码。你可以在每次需要在程序中使用它时重写建树代码（或复制粘贴）；但是，这效率低下，尤其是当你想要更改它时。

与其复制粘贴，不如将建树代码编写为一个函数。回想一下，我们在前面的章节中使用过一些函数：str()、input() 和 int()。它们都是 Python 内置的函数。你甚至已经在使用 Minecraft 函数，例如 getblocks() 和 setPos() 函数，它们随 Minecraft Python API 一起提供。在本章中，你将创建自己的函数。

你创建和使用函数的原因如下：

- **可重用性** 函数节省时间。因为你不必一遍又一遍地重写相同的代码，所以编写程序更快、更容易。
- **调试** 通过将任务包含在代码组中，更容易识别问题的来源并进行更改以修复问题。
- **模块化** 你可以独立地开发不同的函数，在同一程序中相互独立地使用。这使得与其他人共享代码并在其他程序中重用函数变得更加容易。
- **可扩展性** 使用函数使增加程序的大小及其处理的数据量变得更加容易。

## 定义你自己的函数

让我们看看如何在代码中使用函数。在以下示例中，我创建了一个名为 greeting() 的函数，它只是打印两行：

```python
def greeting():
    print("Hello")
    print("Nice to meet you")
```

def 关键字是 define 的缩写，它告诉 Python 你正在编写一个函数。每当你想要编写函数时，必须先写 def，后跟函数名。在此示例中，greeting 是函数名。不要忘记在第一行末尾添加括号和冒号。冒号后面的行是函数的主体，即调用函数时将运行的代码。

**注意** 保持代码中的缩进一致。始终使用四个空格缩进函数的主体。

函数可以包含你想要的任意数量的语句。它还可以包含 if 语句、循环、变量、条件、数学运算符等等。当你到达函数末尾时，停止缩进行，以便 Python 知道哪些语句属于函数，哪些语句属于代码的其他部分。

你可以在程序中创建任意数量的函数，只要它们的名称不同即可。

## 调用函数

要使用或调用函数，你需要写出函数名，并在括号中包含它可能需要的任何参数。如果你的函数不接受任何参数，只需写出函数名和一组空括号即可。

要调用前面定义的 greeting() 函数，你将使用以下代码：

```python
greeting()
```



你可以随意调用函数多次。让我们调用 greeting() 函数三次：

```
greeting()
greeting()
greeting()
```

当你运行程序时，它应该输出函数三次的结果，如下所示：

```
Hello
Nice to meet you
Hello
Nice to meet you
Hello
Nice to meet you
```

你必须在代码中调用函数，否则函数不会执行任何操作。这是一个常见错误。如果你运行一个定义了一些函数的程序，但你的代码没有任何操作，那可能是因为你忘记调用你创建的函数。

你也可以在自己创建的另一个函数内部调用函数。这些包括 Python 内置函数以及你自己创建的函数。你很快就会看到这一点。

## 函数接受参数

函数括号中包含其参数，即函数使用的值。函数运行时，这些值会用于函数内部的特定变量。并非每个函数都需要参数。例如，greeting() 函数不接受参数。

但假设我想使用某人的姓名显示问候语。我会将其编写为函数，以便重用代码来问候不同的人：

```
def fancyGreeting(personName):
    print("Hello, " + personName)

fancyGreeting("Mario")
fancyGreeting("Steve")
```

在这个示例中，函数使用不同的参数 "Mario" 和 "Steve" 被调用了两次。当你运行程序时，输出如下所示：

```
Hello, Mario
Hello, Steve
```

如果你在调用需要参数的函数时忘记包含参数，你会得到一个错误。同样，如果函数需要多个参数而你忘记包含其中任何一个，你也会得到一个错误。例如，让我们尝试不带任何参数调用 fancyGreeting() 函数，如下所示：

```
fancyGreeting()
```

将显示以下错误消息：

```
Traceback (most recent call last):
  File "<pyshell#2>", line 1, in <module>
    fancyGreeting()
TypeError: fancyGreeting() takes exactly 1 argument (0 given)
```

这是一条有用的错误消息，因为最后一行解释了代码的问题所在。fancyGreeting() 函数需要一个参数，但由于没有给出参数，因此导致了错误。

你可以创建一个接受多个参数的函数。例如，以下程序包含一个函数，它向某人问好，等待若干秒，然后道别。该函数使用该人的姓名和程序将等待的秒数作为参数：

```
import time

def helloAndGoodbye(personName, secsToWait):
    print("Hello, " + personName)
    time.sleep(secsToWait)
    print("Goodbye, " + personName)

helloAndGoodbye("Mario", 40)
helloAndGoodbye("Steve", 23)
```

定义函数时，每个参数之间用逗号分隔 1。然后，调用函数时，参数会按照定义时的相同顺序传递 2。

**注意** 你可能会遇到 argument 和 parameter 这两个术语几乎混用的情况。函数的形参定义了它接受或要求的实参类型，而实参是你调用函数时传递给函数的值。为了简单起见，本书将统一使用 argument 这个术语。

## 任务 #41：建造森林

你的任务是在 Minecraft 中创建一片树林。因为森林只是一堆树木，我们将通过创建一个构建单棵树的函数，然后多次调用该函数来创建森林。

Listing 8-1 是你将要使用的基本代码。

```
forest.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

1 def growTree(x, y, z):
    # Creates a tree at the coordinates given
    # write your code to make a tree here

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

2 growTree(x + 1, y, z)
```

Listing 8-1：使用函数创建树林的程序结构

此代码中创建的 growTree() 函数 (1) 接受树将被构建的坐标作为参数。你的任务是在函数体中编写代码，在给定坐标处创建一棵树。你将使用 setBlock() 和 setBlocks() 函数来完成此操作。

将 Listing 8-1 复制到 IDLE 中的新文件，并将其保存为名为 functions 的新文件夹中的 forest.py。

当你创建出类似树的东西并且它出现在屏幕上时，尝试使用不同的参数编写更多函数调用，以便树木出现在不同的位置。第一个已经为你完成 (2)。每次运行程序时，尝试在玩家面前创建至少九棵树。图 8-1 显示了我的程序创建的树木。

![](img/2b5b059d88b6dd261650731fcdce517a_171_0.png)

图 8-1：我刚刚种出一排美丽的树木。

## 附加目标：随机森林

使用 random 模块中的 randint() 函数来随机化森林中树木之间的距离。

## 重构程序

你经常会编写使用同一段代码多次的程序。当你想在不同位置更改相同代码时，对程序进行修改会变得非常乏味。你可能在过去编写的程序中这样做过，但有一种更好的方法。

你可以重构程序以使用函数。具体做法是，将重复多次的代码移动到一个单独的函数中，然后在代码的其余部分随意多次使用该函数。因为你只需在一个地方而不是多个地方进行更改，所以你将节省空间，并且程序更易于维护。以这种方式重构代码的过程称为 _重构_。

例如，以下代码询问三个人的姓名，然后分别向他们打印问候语：

```
name1 = input("Hello, what is your name?")
print("Pleased to meet you, " + name1)
name2 = input("Hello, what is your name?")
print("Pleased to meet you, " + name2)
name3 = input("Hello, what is your name?")
print("Pleased to meet you, " + name3)
```

这里的代码重复了相同的两条语句三次。如果你想更改问题或问候语该怎么办？为 3 个人更改代码不是什么大问题，但如果你要为 100 个人编写代码呢？

另一种方法是将代码编写为函数并调用三次。以下是重构后的代码：

```
def helloFriend():
    name = input("Hello, what is your name?")
    print("Pleased to meet you, " + name)

helloFriend()
helloFriend()
helloFriend()
```

现在，当程序运行时，它会请求输入然后输出一个字符串，并且这两项任务都会执行三次。以下是输入和输出：

```
Hello, what is your name? Craig
Pleased to meet you, Craig
Hello, what is your name? Still Craig
Pleased to meet you, Still Craig
Hello, what is your name? Craig again
Pleased to meet you, Craig again
```

代码的第二个版本与第一个版本具有相同的结果，但如你所见，它更易于阅读，也更易于更改。

## 任务 #42：进行重构

有时你会编写一个程序，事后才意识到应该使用函数（我经常这样做）。将函数包含在内来重构代码是一项非常重要的技能。

在这个任务中，你将练习重构程序，使用函数而不是多次重复相同的语句。

Listing 8-2 每 10 秒在玩家下方放置一个西瓜方块。我们将重写代码以使用函数。目前，该程序通过三次使用相同的代码行来放置三个方块。图 8-2 显示了程序的结果。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z
mc.setBlock(x, y - 1, z, 103)
time.sleep(10)

pos = mc.player.getPos()
x = pos.x
y = pos.y - 1
z = pos.z
mc.setBlock(x, y, z, 103)
time.sleep(10)

pos = mc.player.getPos()
x = pos.x
y = pos.y - 1
z = pos.z
mc.setBlock(x, y, z, 103)
time.sleep(10)
```

Listing 8-2：需要重构的一些代码

这段代码不太漂亮，对吧？有几行被重复了，这总是表明代码需要借助函数定义进行重构。

> 确定代码中哪些部分重复，以了解你的函数应该做什么。





![](img/2b5b059d88b6dd261650731fcdce517a_174_0.png)

图 8-2: 地下的三个美味西瓜

修改代码，通过六次调用你的函数来总共放置六个方块。创建一个新文件并将其保存为 functions 文件夹中的 melon_function.py。将清单 8-2 复制到你的文件中，并重构代码以使用函数。调用新函数 makeMelon()。

### 奖励目标：脚下的方块

向你的 makeMelon() 函数添加参数，以控制方块类型、休眠时间或玩家下方的距离。

## 使用文档字符串进行注释

在 Python 代码中使用注释是解释代码功能的一种方法。当 Python 运行程序时，它会忽略注释中的所有内容，因此注释不会影响代码的运行方式。注释的主要目的是向可能查看或使用你的代码的其他人解释你的代码应该做什么。注释对你未来的自己也是有用的提醒。

因为函数应该是可重用的，所以解释其用途是有意义的。为了为我们的函数编写说明，我们将使用称为文档字符串（docstring）的长说明。文档字符串是放置在函数开头的多行注释，用于解释其用途。

以下示例中的 duplicateString() 函数带有一个解释其任务的文档字符串：

```
def duplicateString(stringToDbl):
    """ Prints a string twice on the same line.
    stringToDbl argument should be a string """
    print(stringToDbl * 2)
```

文档字符串应位于函数的第一行。文档字符串以一组三个引号（“””）开始和结束，可以根据需要跨多行编写。

## 参数中的换行

为了使长参数列表对程序员来说更易读，Python 允许你将参数分布在多行上。例如，此程序中的函数调用将其参数分成多行以提高可读性：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getPos()
width = 10
height = 12
length = 13
block = 103
mc.setBlocks(pos.x, pos.y, pos.z,
             pos.x + width, pos.y + height, pos.z + length, block)
```

参数中的换行在以下情况特别有用：当你想对参数使用数学运算符时，当你使用长变量名作为参数时，或者当你需要向函数提供多个参数时。

## 函数返回值

函数有两种类型：返回值的函数和不返回值的函数。到目前为止，你创建的函数都不返回值。让我们来看看那些会返回值的函数。

从函数返回值非常有用，因为它允许函数处理数据，然后将值返回到程序的主体中。例如，假设你卖饼干。为了计算每块饼干的售价以获得足够利润，你会在制作饼干所付的金额上加上两枚金币，然后将总和乘以 10。通过使用返回值的函数，你可以编写此计算并在 Python 中重复使用它。

创建自己的函数时，可以使用 return 关键字从函数返回值。例如，以下是计算饼干售价的代码：

```
def calculateCookiePrice(cost):
    price = cost + 2
    price = price * 10
    return price
```

要返回值，只需编写 return 后跟你想要的值，在此例中即 price。要使用返回值的函数，请在期望值的位置调用它。例如，要设置 priceOfCookie 变量，请调用 calculateCookiePrice() 函数并输入成本，例如 6：

```
priceOfCookie = calculateCookiePrice(6) # Value will be 80
```

你可以使用返回值的函数来设置变量的值，并且可以在任何期望放置值的地方使用它们，甚至可以作为另一个函数的参数。

不返回值的函数不能用于设置变量的值。让我们快速看看区别。

因为以下函数返回值，所以它可以在任何可以使用值的地方使用，例如设置变量，甚至作为另一个函数调用中的参数：

```
def numberOfChickens():
    return 5

coop = numberOfChickens()
print(numberOfChickens())
```

运行此代码以查看其输出。你可以将函数的结果视为值，甚至可以对其进行数学运算。这里我将 4 加到返回值上，并将其存储在名为 extraChickens 的变量中：

```
extraChickens = 4 + numberOfChickens() # Value of 9
```

但是，以下函数没有 return 语句，这意味着你不能将其用作值的替代。你所能做的就是调用函数：

```
def chickenNoise():
    print("Cluck")

chickenNoise()
```

在文本编辑器中编写此代码并运行它会打印“Cluck”，尽管它不能用于其他语句，因为它不向程序返回值。例如，我可以尝试将函数与字符串连接，如下所示：

```
multipleNoises = chickenNoise() + ", Bork"
```

如果我运行此程序，我会得到以下错误消息：

```
Traceback (most recent call last):
  File "pyshell#39", line 1, in <module>
    multipleNoises = chickenNoise() + ", Bork"
TypeError: unsupported operand type(s) for +: 'function' and 'str'
```

此错误意味着你无法将此函数与字符串组合，因为该函数不返回值。但是，如果我将代码更改为返回值而不是仅打印它：

```
def chickenNoise():
    return "Cluck"

multipleNoises = chickenNoise() + ", Bork"
print(multipleNoises)
```

该文件将运行并显示以下输出：

```
Cluck, Bork
```

请记住此区别。在需要时记得包含 return 语句，在函数不需要返回值时则排除它。你对函数越熟练，就越容易决定是否希望函数返回值。

## 任务 #43：方块 ID 提醒

因为 Minecraft 有太多方块，很难记住所有方块 ID。我总是记得西瓜（103）和空气（0）的值，但会忘记其他值，所以我喜欢用西瓜建造房子！

为了让记忆更容易，我希望你为我创建一个返回不同方块值的程序。你的程序应该有许多帮助我记住方块 ID 的函数。每个函数的名称应与它返回值的方块名称相同。例如，清单 8-3 有一个名为 melon() 的函数，用于返回西瓜方块的值（103）。

```
def melon():
    """ Returns the value of the melon block """
    return 103
```

清单 8-3：帮助我记住方块 ID 的程序的开头

在 IDLE 中创建一个新文件并将其保存为 functions 文件夹中的 blockids.py。将清单 8-3 复制到文件中，并添加返回以下方块值的函数（参见第 285 页的“方块 ID 速查表”）：

- 水
- 羊毛
- 岩浆
- TNT
- 花
- 钻石方块

添加函数后，通过调用函数来创建方块以测试它们。因为你的新函数返回方块的值，所以你可以使用它们来设置变量的值，然后传递给 setBlock() 函数。以下代码可帮助你入门：

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Functions go here

block = melon()
pos = mc.player.getTilePos()
mc.setBlock(pos.x, pos.y, pos.z, block)
```

图 8-3 显示了带有 melon() 函数测试的完成程序的结果。请注意，任何方块的放置都已硬编码到此程序中；它将始终在你当前位置放置一个方块。

![](img/2b5b059d88b6dd261650731fcdce517a_178_0.png)

图 8-3：现在我不必再记住方块类型了，全都要归功于这个方便的函数。

要放置钻石方块、TNT 或任何其他类型的方块，你首先需要定义返回所需方块值的函数。然后，你需要在代码中调用该函数，就像我在本示例中调用 melon() 函数一样。

### 奖励目标：更多方块

为你想要的任何其他方块类型添加额外函数。





## 在函数中使用 IF 语句和 WHILE 循环

在第 6 章和第 7 章中，你学习了如何将 IF 语句嵌套在其他 IF 语句中，将 WHILE 循环嵌套在其他 WHILE 循环中。你还学到，甚至可以在 WHILE 循环中放置语句，反之亦然。在本节中，你将学习如何将 IF 语句和循环放入函数中。这使你的函数非常灵活，因为你可以使用它们来做出决策和重复代码。

### IF 语句

在函数中编写 IF 语句时，语法与普通 IF 语句相同。你只需要记住，在每一行开头为 IF 语句额外缩进四个空格，这样 Python 才知道它是函数的一部分。

以下代码将以字符串形式编写的数字转换为整数。例如，参数“four”将返回值 4：

```python
def wordToNumber(numToConvert):
    """ Converts a number written as a word to an integer """
    if numToConvert == "one":
        numAsInt = 1
    elif numToConvert == "two":
        numAsInt = 2
    elif numToConvert == "three":
        numAsInt = 3
    elif numToConvert == "four":
        numAsInt = 4
    elif numToConvert == "five":
        numAsInt = 5
    return numAsInt
```

让我们看另一个示例。以下函数检查你是否以前见过某人，并根据结果使用合适的问候语：

```python
def chooseGreeting(metBefore):
    """ Chooses a greeting depending on whether you’ve met someone before.
    metBefore argument should be a Boolean value """
    if metBefore:
        print("Nice to see you again")
    else:
        print("Nice to meet you")

chooseGreeting(True)
chooseGreeting(False)
```

chooseGreeting() 函数接受一个名为 metBefore ¹ 的布尔参数。函数内部的 IF 语句随后根据参数的值打印输出。如果值为 True，输出将是“Nice to see you again”²，如果为 False ³，输出将是“Nice to meet you”。

## 任务 #44：羊毛颜色助手

你已经使用带有参数的 setBlock() 和 setBlocks() 方法来设置块坐标和块类型，但这些方法还有一个可选的额外参数，用于设置块状态。

Minecraft 中的每个块都有 16 个状态，从 0 到 15。例如，羊毛的每个状态都有不同的颜色。TNT（块 ID 46）在默认状态（状态 0）下被砸碎时不会爆炸，但在块状态 1 下被砸碎时会爆炸。虽然每个块都有 16 个状态，但并非所有状态都有不同的行为。

要设置块的状态，你需要向 setBlock() 或 setBlocks() 函数提供一个额外参数。以下代码创建一个粉色羊毛块：

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

block = 35
state = 6
### Creates a single block of pink wool
mc.setBlock(10, 3, -4, block, state)

### Creates a cuboid of pink wool
mc.setBlocks(11, 3, -4, 20, 6, -8, block, state)
```

羊毛（块 ID 35）由于其不同的颜色在 Minecraft 中有许多用途，但很难记住不同的块状态。幸运的是，当你可以使用程序来提醒你时，就不需要记住不同的块状态了。

让我们创建一个包含羊毛块状态的程序。该程序将包含一个带有参数的函数，该参数接受以字符串形式编写的所需颜色。该函数将以整数形式返回羊毛颜色的块状态。该函数将包含程序的大部分代码。但是，你将添加几行代码来获取用户输入并在游戏中放置块，并使用你漂亮的新函数来设置颜色。

首先，你需要找出不同羊毛颜色的块状态。你可以在第 285 页的“块 ID 速查表”中找到它们。以下是一些入门代码（粉色是块状态 6）：

```python
woolColors.py
def getWoolState(color):
    """ Takes a color as a string and returns the wool block state for
    that color """
    if color == "pink":
        blockState = 6
elif # Add elif statements for the other colors
### Return the blockState here
```

```python
colorString = input("Enter a block color: ")
state = getWoolState(colorString)

pos = mc.player.getTilePos()
mc.setBlock(pos.x, pos.y, pos.z, 35, state)
```

目前，该程序只有 getWoolState() 函数的开头部分。它只有一个针对粉色的 IF 语句 ¹。程序末尾还包含用于获取块颜色用户输入的代码 ² 和用于在玩家位置放置羊毛块的代码 ³。

使用 elif 语句为其他羊毛颜色及其对应的块状态添加到 getWoolState() 函数中。程序应接受块颜色的参数并返回块状态的整数值。例如，提供参数“pink”将返回值 6。你还需要向程序添加一个 return 语句。使用注释来指导你。

将文件保存为 functions 文件夹中的 woolColors.py。

如果你想让程序更加用户友好，可以在参数不是有效颜色时在聊天中发布一条消息。图 8-4 显示了 Python shell 中的输入以及在游戏中放置羊毛块的情况。

![](img/2b5b059d88b6dd261650731fcdce517a_181_0.png)

图 8-4：现在我可以通过输入想要的颜色名称来创建任何颜色的羊毛块。

### WHILE 循环

就像 IF 语句一样，循环可以写在函数内部。函数内循环的语法与普通循环相同。你只需要记住，循环的每一行都应额外缩进四个空格，以表明它属于该函数。

在以下示例中，函数内的 WHILE 循环将打印 toPrint 参数。循环重复的次数由 repeats 参数决定。

```python
def printMultiple(toPrint, repeats):
    """ Prints a string a number of times determined by the repeats variable """
    count = 0
    while count < repeats:
        print(toPrint)
        count += 1
```

你还可以在同一个函数中使用 return 语句和 WHILE 循环。在大多数情况下，你希望 return 语句位于循环之外。（如果在循环内使用 return 语句，它将中断循环并结束函数。）让我们看一个示例：

```python
def doubleUntilHundred(numberToDbl):
    """ Doubles a number until it is greater than 100. Returns the number of times the number was doubled """
    count = 0
    while numberToDbl < 100:
        numberToDbl = numberToDbl * 2
        count += 1
    return count

print(doubleUntilHundred(2))
```

该程序将一个数字翻倍，直到它大于 100。然后它返回循环重复的次数。你还可以像在前几章中所做的那样，在循环中放置函数调用。

## 任务 #45：到处都是方块

通过在函数内使用循环，你可以使用参数来确定循环重复的次数。通过使用 setBlock() 函数，你还可以确定循环中要放置的块类型。

> 警告 本任务中的程序可能具有破坏性，因此你可能希望在新世界中尝试它，以保护你宝贵的创作。

在这个任务中，你将创建一个在地图周围随机放置方块的函数。它放置的方块数量和方块类型由函数参数决定。清单 8-4 在地图上的随机位置生成一个西瓜。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import random

def randomBlocklocations(blockType, repeats):
    count = 0
    # Add the loop here
    x = random.randint(-127, 127)
    z = random.randint(-127, 127)
    y = mc.getHeight(x, z)
    mc.setBlock(x, y, z, blockType)
    count += 1
```

清单 8-4：调用时，此函数将在游戏中随机放置一个方块。

将清单 8-4 复制到 IDLE 中的新文件，并将其保存为 functions 文件夹中的 blocksEverywhere.py。在 ¹ 处，在函数内添加一个 WHILE 循环，以便代码重复。count 变量 ² 使你更容易知道循环重复了多少次。将 repeats 参数与循环条件中的 count 变量进行比较，以设置循环应重复的次数。将 ² 之后函数内的所有行缩进，以便它们也位于循环内。getHeight() 函数确保方块放置在地面上方 ³。

最后，添加三个函数调用来创建方块。第一个函数应创建 10 个方块，第二个应创建 37 个方块，第三个应创建 102 个方块。选择你想要的任何方块类型。保存程序并运行它。程序应该在地图周围随机创建方块。图 8-5 显示了一个示例。

![](img/2b5b059d88b6dd261650731fcdce517a_183_0.png)

图 8-5：你可以看到程序随机放置的一些方块。我创建了一个新世界来演示这个程序，因此它没有损坏我的任何建筑。





## 全局变量和局部变量

When you're defining functions, you have a new challenge to deal with, namely the scope of a variable. The scope of a variable describes how your program can access its data. The best way to learn about scope is to see it in action, so let's look at some code. Let's say you're using the following code, which increases the number of eggs you have for a party:

```
eggs = 12

def increaseEggs():
    eggs += 1
    print(eggs)

increaseEggs()
```

Two variables are named eggs, one outside the function ① and another inside the function ②. Nothing looks terribly wrong, but Python will throw an error. Here's part of the error message:

```
UnboundLocalError: local variable 'eggs' referenced before assignment
```

The problem is that the eggs variable is defined outside the function, but when you try to add to it inside the function, Python can't see the variable. To Python, the variable inside the function is totally different from the one outside the function, even though they have the same name. Python does this on purpose to stop variables inside different functions from accidentally sharing the same names and causing unexpected bugs.

In Python code, you have two ways to approach the variables in a file: you can either make a variable global, which means it affects an entire program or file, or make a variable local, which means it can be seen only by the code in a particular function or loop. In other words, you can use the same variable inside and outside a function, or you can make two different variables that affect different parts of the code.

A global variable will be treated as the same variable inside and outside the function. Any changes to the variable inside the function will affect the variable that was defined outside the function and vice versa. To make a global variable, use the global keyword ③:

```
eggs = 12

def increaseEggs():
    global eggs
    eggs += 1
    print(eggs)

increaseEggs()
```

In this example, the value of eggs will be 13 when it is printed.

You can treat the variable as a local variable instead to produce a different effect. In this case, the variables inside and outside the function will be treated as different variables. Changes to the variable inside the function will not affect the variable outside the function and vice versa. So you could change the code to make the variable a local variable ①, like this:

```
eggs = 12

def increaseEggs():
    ① eggs = 0
    ② eggs += 1
    ③ print(eggs)

increaseEggs()
④ print(eggs)
```

When the value of eggs in the function is printed ②, it will be 1 because the value of the eggs variable outside the function does not affect the local variable inside the function. The value of eggs inside the increaseEggs() function is 1, and the global eggs variable still has the value of 12 ④.

## MISSION #46: A MOVING BLOCK

A while ago, I thought it would be cool to make a block move around the Minecraft world by itself. Every second it would move forward. If it hit a wall, a tree, or something tall, it would turn and make its way in a different direction. If it fell in a hole, however, it would get stuck and wouldn't be able to escape.

Listing 8-5 is the start of a program to make a magical block that moves on its own.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

def calculateMove():
    """ Changes the x and z variables for a block. If the block
    in front of the block is less than 2 blocks higher, it will move
    forward, otherwise it will try to move left, then backward,
    then finally right. """
    # Create global variables here

    currentHeight = mc.getHeight(x, z) - 1
    forwardHeight = mc.getHeight(x + 1, z)
    rightHeight = mc.getHeight(x, z + 1)
    backwardHeight = mc.getHeight(x, z - 1)
    leftHeight = mc.getHeight(x, z - 1)

    if forwardHeight - currentHeight < 3:
        x += 1
    elif rightHeight - currentHeight < 3:
        z += 1
    elif leftHeight - currentHeight < 3:
        z -= 1
    elif backwardHeight - currentHeight < 3:
        x -= 1
    y = mc.getHeight(x, z)
```

```
pos = mc.player.getTilePos()
x = pos.x
z = pos.z
y = mc.getHeight(x, z)
```

```
while True:
    # Calculate block movement
    calculateMove()
    # Place block
    mc.setBlock(x, y, z, 103)
    # Wait
    time.sleep(1)
    # Remove the block
    mc.setBlock(x, y, z, 0)
```

Listing 8-5. Unfortunately, this code won't work until global variables are added.

But this code won't run yet because the variables in the calculateMove() function aren't global.

Your mission is to finish the code in Listing 8-5. Copy it into IDLE and save it as movingBlock.py in the functions folder. Add code to the start of the function to make the x, y, and z variables global. The global definitions should be placed at 1.

After you've declared some global variables, run the program. Your block should move around. Figure 8-6 shows the block move up to a wall and then start to move around it.

## BONUS OBJECTIVE: A MORE INTELLIGENT MELON BLOCK

When you run the movingBlock.py program, you might notice that the block moves forward along the x axis the most, sometimes causing it to get stuck in a loop between two blocks. The reason is that the code doesn't take into account the directions that the block has already moved in and will always try to move along the x axis first. Can you work out how to store the last direction that the block moved in and change the if statement to move in that direction first?

![](img/2b5b059d88b6dd261650731fcdce517a_187_0.png)

*Figure 8-6: It was fun watching the melon move forward and then try to move around the wall.*

## WHAT YOU LEARNED

Hooray! In this chapter, you learned how to create and call functions. With return statements you can make functions return values, and you can write loops and if statements inside functions. In Chapter 9, you'll learn about lists, which allow you to store several pieces of data in a single variable.

# HITTING THINGS WITH LISTS AND DICTIONARIES

![](img/2b5b059d88b6dd261650731fcdce517a_189_0.png)

We use lists, such as shopping lists or lists of instructions, to remember a group of items or to work through steps in a certain order. Lists in Python are very similar: they're used to store a collection of data within a sequence.

A list can store several types of data, including strings, numbers, Booleans, and even other lists.

Normally, variables can hold only one value. Lists are useful because they allow you to store several values in a single variable, such as the numbers from 1 to 100 or your friends' first names. In other programming languages, lists are sometimes called arrays.

You can use lists of block IDs, coordinates, or a variety of other things to gain lots of power over your Minecraft world. Because lists can store several kinds of values in a single variable, they give you flexibility that a regular variable can't offer.

In this chapter, you'll learn how to use lists with the Minecraft Python API to create a mini-game for recording height, make a progress bar, and write a program that randomly slides the player around the game.

## USING LISTS

Making a list with Python is straightforward. To define a list, use square brackets around any number of values—or no values at all, which is called an *empty* list. Each item in a list needs to be separated by a comma.

For example, a list of ingredients for noodle soup might look like this:

```
>>> noodleSoup = ["water", "soy sauce", "spring onions", "noodles", "beef"]
```

The `noodleSoup` list contains several items and all of them are strings. You can create an empty list like this:

```
>>> emptyList = []
```

Use an empty list when you want to add values later in your program. You can store any data type in your list and even mix different data types. For example, you could have a list that contains integers and strings:

```
>>> wackyList = ["cardigan", 33, "goofballs"]
```

Sometimes your lists will be very long, making them difficult for humans to read. But you can format long lists across several lines in Python so programmers can read them easily. Using several lines for items has no effect on how the Python code runs. For example, the following format for soup ingredients works the same as the earlier `noodleSoup` list:

```
>>> noodleSoup = ["water",
"soy sauce",
"spring onions",
"noodles",
"beef"]
```

Next, we'll look at how you can access and change items in a list.

## ACCESSING A LIST ITEM

To access a value in a list, reference the item's position in the list, which is known as its *index*. Using the noodle soup example, you can access the first item in the list like this:

```
>>> print(noodleSoup[0])
```

water



需要注意的是，列表中的第一个索引是 0。第二个项目是索引 1，第三个是索引 2，依此类推。之所以这样，是因为计算机在使用列表时是从零开始计数的。

从零开始计数可能看起来很傻，但这有充分的理由。早期的计算机非常慢，内存也非常小。从零开始计数索引更快、更高效。尽管如今的计算机快得多，但它们仍然从零开始计数。

同样需要注意的是，如果你尝试访问大于列表中项目数量的列表索引，你会收到一条错误消息。以下代码行尝试打印索引位置 5 中的项目：

```
>>> print(noodleSoup[5])
```

以下是错误消息的一部分：

> IndexError: list index out of range

IndexError 告诉我，我想要访问的索引中没有数据。列表中的索引位置 5 没有数据，因为它超出了列表的长度。Python 无法返回一个不存在的值！

## 更改列表项

就像你可以更改变量的值一样，你也可以更改列表中的单个项目。这是因为列表是 *可变*，这意味着它们可以被更改。要更改列表中的某个项目，你使用该项目的索引位置，并像设置变量的值一样设置其值（使用等号）。

让我们将面条汤中的牛肉改为鸡肉。牛肉是列表中的第五个项目，因此它的索引是 4（记住，列表是从零开始计数的）。我们可以轻松地将项目 4 改为鸡肉，如下所示：

```
>>> noodleSoup[4] = "chicken"
```

现在让我们在 Minecraft 中用列表做点酷的事情。

## 任务 #47：高与低

当我在 Minecraft 世界中探索时，回顾我的旅程很有趣。从最高的山峰到最低的洞穴，探索是我最喜欢的游戏活动之一。有时当我和朋友一起玩时，我们会比赛看谁能最快到达游戏中的最高点或最低点。为了防止作弊，我编写了一个程序，用于存储玩家在 60 秒内达到的最低和最高 y 坐标。

当我运行程序时，它会告诉我在一分钟内我到达过的游戏中最高和最低的地方。清单 9-1 包含我为你开始编写的代码。将其复制到一个新文件中，并保存为 *highAndLow.py*，放在一个名为 *lists* 的新文件夹中。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

heights = [100, 0]
count = 0

while count < 60:
    pos = mc.player.getTilePos()

    if pos.y < heights[0]:
        # Set the lowest height to the y variable
    elif pos.y > heights[1]:
        # Set the highest height to the y variable

    count += 1
    time.sleep(1)

mc.postToChat("Lowest: ") # Output lowest height
mc.postToChat("Highest: ") # Output highest height
```

### 清单 9-1：获取玩家访问过的最低和最高位置的代码开头

该程序将你到达过的最低和最高 y 坐标存储在一个名为 heights 的列表中。列表中的第一个项目（索引位置 0）存储最低坐标，第二个项目（索引位置 1）存储最高坐标。我们需要以一个较高的“最低”值和一个较低的“最高”值开始，这样第一次运行程序时，玩家的位置就会成为新的最低值或最高值，并在聊天中显示。这里我使用了默认最低值 100 和默认最高值 0。

while 循环每秒运行一次，持续 60 秒，以不断更新 heights 中的值。if 语句检查玩家当前的高度是否低于列表中存储的最低值。然后 elif 语句检查当前高度是否大于列表中存储的最高位置。

要完成代码，你需要将最低高度 heights[0] 的值设置为 pos.y 的值。请记住，设置列表中的值就像设置变量一样，所以代码行应该是这样的：heights[0] = pos.y。你还需要将最高高度 heights[1] 设置为 pos.y 的值。

最后，你需要在程序的最后两行中输出最低和最高高度的值。为此，你需要从 heights 列表中访问最低和最高高度的索引位置（同样，索引 0 是最低高度，索引 1 是最高高度）。

运行程序并在游戏中四处跑动。看看你能跑多高、多低。60 秒后，循环将停止，程序将显示你的最高和最低高度。运行程序多次，看看能否打破你的记录！

图 9-1 展示了我的一次尝试！

![](img/2b5b059d88b6dd261650731fcdce517a_193_0.png)

图 9-1：我访问过的最低 y 坐标是 15，最高是 102。

> **奖励目标：一个意外的 Bug**
> 
> 在 `highAndLow.py` 中，最低和最高位置的默认值分别设置为 100 和 0。只要你低于 100 且高于 0，这就不是问题。但是，如果你没有低于 100 且高于 0，值就不会改变，这可能会导致程序不准确。你能想出如何修复这个问题吗？

## 操作列表

列表具有一组内置函数，可让你操作它们。这些函数包括常见操作，例如向列表添加项目、插入项目或删除项目。

### 添加项目

你可以使用 append() 函数将项目添加到列表末尾：只需将要追加的项目的值作为参数包含在内。

如果我们加入一些蔬菜，面条汤会更好。为此，请使用 append() 函数：

```
>>> noodleSoup.append("vegetables")
```

现在 noodleSoup 列表包含一个 "vegetables" 字符串作为列表中的最后一个项目。

当你从空列表开始时，追加项目非常有用。通过使用 append() 函数，你可以将第一个项目添加到空列表中：

```
>>> food = []
>>> food.append('cake')
```

### 插入项目

也可以将项目插入到列表中间。insert() 函数将一个项目放在两个现有项目之间，并更改新插入项目之后所有项目的索引位置。

此函数接受两个参数：要插入项目的索引位置和要插入的值。

例如，这是我们当前的 noodleSoup 列表：

```
>>> noodleSoup = ["water", "soy sauce", "spring onions", "noodles", "beef", "vegetables"]
```

让我们将 "pepper" 添加到列表的第三个索引位置：

```
>>> noodleSoup.insert(3, "pepper")
```

插入后，更新后的列表包含以下值：

```
["water", "soy sauce", "spring onions", "pepper", "noodles", "beef", "vegetables"]
```

如果你尝试在大于列表长度的索引位置插入项目，该项目将添加到最后一个项目之后。例如，如果你的列表有七个项目，但你尝试在项目位置 10 插入，该项目将只是添加到列表末尾。

```
>>> noodleSoup.insert(10, "salt")
```

运行此代码后，列表中的最后一个项目将是 "salt"：

```
["water", "soy sauce", "spring onions", "pepper", "noodles", "beef", "vegetables", "salt"]
```

请注意，salt 不在索引位置 10，而是在索引位置 7。

### 删除项目

有时你会想要删除列表中的某个项目。你使用 del 关键字来完成此操作。关键字位于列表名称之前，要删除的项目的索引位置位于方括号中。

例如，要删除 noodleSoup 列表中当前位于索引位置 5 的 "beef" 项目，请执行以下操作：

```
>>> del noodleSoup[5]
```

你也可以将 del 关键字与 index() 函数结合使用，如果你想查找某个值的索引位置然后将其删除：

```
>>> beefPosition = noodleSoup.index("beef")
>>> del noodleSoup[beefPosition]
```

删除项目后，列表中的索引位置会发生变化。删除索引位置 5 的 "beef" 后，列表将如下所示：

```
["water", "soy sauce", "spring onions", "pepper", "noodles", "vegetables", "salt"]
```

"vegetables" 的索引位置从 6 变为 5，"salt" 的索引位置从 7 变为 6。请注意，只有被删除项目之后的索引会受到影响；被删除项目之前的任何索引都保持不变。在从列表中删除项目时，请牢记这一点。

## 任务 #48：进度条

让我们使用一些列表函数在 Minecraft 中创建一个进度条。它看起来就像你从互联网下载文件时或在角色扮演游戏中跟踪下一个等级时在屏幕上看到的进度条。

该程序将使用进度条倒计时 10 秒。当程序启动时，进度条将由玻璃方块组成。每过一秒，进度条就会用青金石方块替换一个玻璃方块。图 9-2 显示了进度条的前五个步骤。

![](img/2b5b059d88b6dd261650731fcdce517a_195_0.png)

图 9-2：进度条显示 50% 的进度（10 个方块中有 5 个是青金石方块）。

打开 IDLE 并创建一个新文件。将其保存为 progressBar.py，放在 lists 文件夹中。清单 9-2 中有一个不完整的程序版本。将其复制到你的文本编辑器中。





from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

pos = mc.player.getTilePos()
x = pos.x + 1
y = pos.y
z = pos.z

### Add 10 glass blocks (ID 20) to this empty list
blocks = [ ]
barBlock = 22 # Lapis lazuli

count = 0
while count < len(blocks):
    mc.setBlock(x, y, z, blocks[0])
    mc.setBlock(x, y + 1, z, blocks[1])
    mc.setBlock(x, y + 2, z, blocks[2])
    # Add setblock() for the remaining blocks in the list

    count += 1

### Delete the last block in the list

### Insert a lapis lazuli block at the first position in the list

time.sleep(2)

清单 9-2：用于制作进度条的不完整代码

要完成清单 9-2 中的程序，你需要执行以下操作：

- 1. 在空的 blocks 列表（位置 1）中添加 10 个玻璃方块（ID 20）。
- 2. 使用 setBlock() 函数将列表中的全部 10 个方块（位置 2）设置到游戏世界中。前三个方块已为你设置好。
- 3. 编写一条语句，删除列表中的最后一个方块（索引位置 9）（位置 3）。请记住，你使用 del 关键字从列表中删除一个项目。
- 4. 在列表开头插入一个新的青金石方块（位置 4）。使用带 barBlock 变量的 insert() 函数在索引位置 0 插入一个新的青金石方块。

代码中包含注释，以帮助你找到需要执行这些任务的位置。

## 附加目标：再次上下移动

目前，progressBar.py 中的进度条只能向上计数，并在满时停止。你能想出如何让进度条向相反方向倒计数吗？

## 将字符串视为列表

字符串可以像列表一样处理，因为字符串也是一种数据序列。你可以使用索引访问字符串中的单个字符；但是，你不能使用 append 或 insert 函数更改每个索引位置的字符，因为字符串是不可变的。这意味着它们无法被更改。

以下代码将打印字符串 "Grape" 中的第二个字母：

```
>>> flavor = "Grape"
>>> print(flavor[1])
r
```

这表明你可以像访问列表中的项目一样访问字符串的部分。例如，你可以访问某人名和姓的首字母来打印他们的首字母缩写：

```
>>> firstName = "lyra"
>>> lastName = "jones"
>>> initials = firstName[0] + " " + lastName[0]
>>> print(initials)
l j
```

通过使用索引位置访问字符串部分而获得的新字符串 "l j" 称为子字符串。请注意，字符串的索引也从零开始计数！

## 元组

元组是一种不可变的列表类型。但与其他列表一样，它们是任何变量类型的项目序列。元组使用圆括号而不是方括号，并使用逗号分隔项目。

例如，假设一个国家唯一的奥运选手，来自一个资金不足的训练项目，记录了他们跳远的若干距离（以米为单位）：

```
>>> distance = (5.17, 5.20, 4.56, 53.64, 9.58, 6.41, 2.20)
```

如果运动员只跳了一次，你也可以创建一个只有一个值的元组。要编写只有一个值的元组，你仍然必须包含一个逗号：

```
>>> distance = (5.17,)
```

在定义元组时，圆括号是可选的，因此你可以通过在值之间放置逗号来定义元组，如下所示：

```
>>> distance = 5.17, 5.20, 4.56, 53.64, 9.58, 6.41, 2.20
```

要访问元组的值，请使用与常规列表相同的方括号表示法。让我们将 distance 元组中索引 1 的值赋给变量 jump：

```
>>> jump = distance[1]
>>> print(jump)
5.20
```

列表和元组的主要区别在于元组是不可变的：你无法更改其内容。你不能在元组末尾追加项目、插入项目、删除项目或更新任何值。当你的程序不需要更改元组中项目的值时，你会使用元组而不是列表。

## 使用元组设置变量

元组的一个有用特性是，你可以使用它们同时设置多个变量。这可以节省空间，并使相关变量聚集在一起。

通常，你会像引用列表一样引用元组，即使用单个变量名：

```
measurements = 6, 30
```

然而，假设我们想将值存储在两个变量中而不是一个。这样做的语法并不复杂。你用逗号分隔变量名，然后使用等号，然后在等号的另一侧写出元组。每个元组值将分配给相应位置的变量。让我们来看一下。

在此示例中，两个变量 width 和 height 分别被设置为值 6 和 30：

```
width, height = 6, 30
```

现在我们有两个变量。一个名为 width，值为 6，另一个名为 height，值为 30。而且我们只用一行代码就完成了！

## 任务 #49：滑行

使用元组设置变量是节省程序空间的快速简便方法。它还可用于在程序的一个位置一起设置相关变量。例如，在整本书中，你使用过类似这样的代码来设置 x、y 和 z 变量的值：

```
x = 10
y = 11
z = 12
```

相反，你可以使用元组在一行中设置所有这些值：

```
x, y, z = 10, 11, 12
```

接下来，你将运用你新学到的编码能力！你的任务是创建一个程序，让玩家在游戏世界中以小步随机移动，看起来像是在冰上滑行。我为你在清单 9-3 中启动了程序；有些部分缺失，你需要完成它们。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import random
import time

1 # Get the player's position
2 # Set the x, y, and z variables on the same line using a tuple

while True:
    3 x += random.uniform(-0.2, 0.2)
    # Change the z variable by a random float
    4 z +=
    5 y = mc.getHeight(x, z)

    mc.player.setPos(x, y, z)
    time.sleep(0.1)
```

清单 9-3：让玩家在地图上滑行的代码开头

将清单 9-3 复制到一个新文件，并将其保存为起始文件夹中的 sliding.py。要完成程序，你需要获取玩家的起始位置 1 并设置 x、y 和 z 变量的值 2。使用元组来设置这些变量。该程序还使用 uniform() 函数（位置 3），它类似于 randint() 函数（参见第 62 页“Playing with Random Numbers”），但返回随机浮点数而不是整数值。在循环中使用 uniform() 函数更改 z 变量的值（位置 4）。这已经为 x 变量完成（位置 5）。

图 9-3 显示我的玩家在我的游戏中缓慢滑行。

![](img/2b5b059d88b6dd261650731fcdce517a_200_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_200_1.png)

图 9-3：在我的花园里缓慢向后滑行

## 附加目标：滑动方块

sliding.py 程序让玩家在游戏中随机滑行。你能想出如何修改程序，使方块滑动吗？

## 返回元组

Python 的一些内置函数返回元组。当你定义自己的函数时，它们也可以将结果作为元组返回。要做到这一点，你在 return 关键字后面放置一个元组。例如，让我们创建一个将日期转换为元组的函数。我们将日期作为字符串参数传递，函数将在元组中返回年、月、日。以下是代码：

```
def getDateTuple(dateString):
    year = int(dateString[0:4])
    month = int(dateString[5:7])
    day = int(dateString[8:10])
    return year, month, day
```

当我们调用函数并将其作为字符串传递日期时，它将按该顺序返回一个包含年、月、日的元组：

```
>>> getDateTuple("1997-09-27")
(1997, 9, 27)
```

当我们调用函数时，我们可以随意存储返回的元组。此代码将每个值存储在单独的变量中：

```
year, month, day = getDateTuple("1997-09-27")
```

现在我们可以快速将日期字符串转换为单独的变量。在我作为软件开发人员的工作中，我经常使用非常类似的代码。

## 列表的其他有用特性

你可以用列表完成许多其他任务。本节解释了如何查找列表长度、如何从列表中随机选择一个项目，以及如何使用 if 语句检查某个值是否在列表中。

### 列表长度

len() 函数是查找 Python 中任何列表长度的快速方法。当列表用作参数时，该函数返回列表中的项目数。让我们看看它的实际效果：

```
>>> noodleSoup = ["water", "soy sauce", "spring onions", "noodles", "beef", "vegetables"]
>>> print(len(noodleSoup))
6
```

虽然 Python 从零开始计算索引，但它使用常规计数数字来计算列表中有多少个项目。此列表中的最高索引是 5，但 Python 知道总共有 6 个项目！





## MISSION #50: 方块击打

The Minecraft Python API has a handy function that returns a list of locations you’ve hit with your sword. You can use the items in the list to get the coordinates of blocks you’ve hit. You’ll see how useful this is in programs later in this chapter and later in the book.

Minecraft Python API 有一个实用函数，可返回你用剑击打过的位置列表。你可以使用列表中的项目来获取已击打方块的坐标。你将在本章后面和本书后面看到这有多有用。

You can also make a short and fun game that counts the number of blocks you can hit in a minute. In this mission, you’ll do just that. It’s quite a fun game: play against a friend and try to beat each other’s scores! You can also expand it, for example, by keeping a high score.

你还可以制作一个简短有趣的游戏，统计一分钟内你能击打多少个方块。在这个任务中，你将做 exactly 这件事。这是一个相当有趣的游戏：和朋友对战，试着比比谁的分数高！你还可以扩展它，例如，保存最高分。

Figure 9-4 shows the program in action.

图 9-4 展示了程序的运行效果。

![](img/2b5b059d88b6dd261650731fcdce517a_202_0.png)

### Figure 9-4: In 60 seconds I hit 197 blocks.

### 图 9-4：60 秒内我击打了 197 个方块。

Not much code is required to make this game. Here’s a summary of the code structure:

制作这个游戏不需要太多代码。以下是代码结构摘要：

- 1. Connect to the Minecraft game.
- 2. Wait 60 seconds.
- 3. Get the list of block hits.
- 4. Display the length of the block hits list to chat.

- 1. 连接到 Minecraft 游戏。
- 2. 等待 60 秒。
- 3. 获取方块点击列表。
- 4. 在聊天中显示方块点击列表的长度。

The following code shows the only part you haven’t seen so far, which is code that gets the list of block hits from the game:

以下代码展示了你迄今未见过的唯一部分，即从游戏中获取方块点击列表的代码：

```
blockHits = mc.events.pollBlockHits()
```

This code uses the pollBlockHits() function to return a list of block hits and stores that list in a variable named blockHits. The blockHits variable will act like any other kind of list, so you can access data from index positions and get the length of the list.

这段代码使用 pollBlockHits() 函数返回一个方块点击列表，并将该列表存储在名为 blockHits 的变量中。blockHits 变量将像其他任何列表一样工作，因此你可以从索引位置访问数据并获取列表长度。

When you play this game, you’ll have to right-click blocks to keep count of them. The reason is that the pollBlockHits() function records all the blocks you right-click with a sword. On the PC version of Minecraft, right-clicking with your sword looks more like you’re defending yourself than hitting something, but it still records which blocks you’ve clicked. Figure 9-5 shows what this looks like. Make sure you only right-click with your sword: left clicks with your sword won’t be recorded, and neither will right-clicking with something else in your hand! But you can use any type of sword, including iron, gold, and diamond.

玩这个游戏时，你需要右键点击方块来计数。原因是 pollBlockHits() 函数会记录你用剑右键点击的所有方块。在 Minecraft PC 版中，用剑右键点击看起来更像是在防御而不是击打某物，但它仍然会记录你点击了哪些方块。图 9-5 展示了这种情况。确保只用剑右键点击：用剑左键点击不会被记录，手里拿着其他东西右键点击也不会被记录！但你可以使用任何类型的剑，包括铁剑、金剑和钻石剑。

![](img/2b5b059d88b6dd261650731fcdce517a_203_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_203_1.png)

### Figure 9-5: When I right-click, the player holds the sword like this.

### 图 9-5：当我右键点击时，玩家手持剑的样子如下。

When you print the output of the list, it should look similar to this, although the values will change each time depending on where you hit:

当你打印列表输出时，它应该看起来类似这样，尽管每次的值会根据你击打的位置而变化：

```
[BlockEvent(BlockEvent.HIT, 76, -2, 144, 1, 452),
BlockEvent(BlockEvent.HIT, 79, -2, 145, 1, 452),
BlockEvent(BlockEvent.HIT, 80, -3, 147, 1, 452),
BlockEvent(BlockEvent.HIT, 76, -3, 149, 1, 452)]
```

This list output stores the details of four block hits. Each item contains the hit’s coordinates. You’ll learn how to access these coordinates in Mission #55 (page 196).

这个列表输出存储了四次方块点击的详细信息。每个项目包含点击的坐标。你将在任务 #55（第 196 页）中学习如何访问这些坐标。

To help you get started with the program, I've written the basic structure in Listing 9-4.

为了帮助你开始编写程序，我在清单 9-4 中编写了基本结构。

```
### Connect to the Minecraft game
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

### Wait 60 seconds
time.sleep(60)

### Get the list of block hits
blockHits =

### Display the length of the block hits list to chat
blockHitsLength =
mc.postToChat("Your score is " + str(blockHitsLength))
```

### Listing 9-4: Beginnings of the sword hits game

### 清单 9-4：剑击游戏的开头

To complete this program, open IDLE, create a new file, and copy Listing 9-4 into it. Save this file as swordHits.py in the lists folder. Set the blockHits variable using the pollBlockHits() function 1 and set the blockHitsLength variable by getting the length of the blockHits variable 2.

要完成这个程序，打开 IDLE，创建一个新文件，并将清单 9-4 复制到其中。将此文件保存为 lists 文件夹中的 swordHits.py。使用 pollBlockHits() 函数设置 blockHits 变量 1，并通过获取 blockHits 变量的长度来设置 blockHitsLength 变量 2。

## RANDOMLY CHOOSING AN ITEM

## 从列表中随机选择一个项目

By now you might have realized that I really like using randomly generated things in my programs. Randomness makes a program behave somewhat unpredictably every time you run it.

到现在你可能已经意识到，我非常喜欢在程序中使用随机生成的东西。随机性使得程序每次运行时的行为都有些不可预测。

When you're using lists, you'll want to access random items from the list from time to time. For example, you might want to choose a block at random from a list of blocks.

使用列表时，你有时会想要从列表中访问随机项目。例如，你可能想要从方块列表中随机选择一个方块。

The choice() function in the random module is the go-to function for choosing a list item at random. The function takes one argument, the list that you want to use, and returns a random item from within the list.

random 模块中的 choice() 函数是随机选择列表项目的首选函数。该函数接受一个参数，即你想要使用的列表，并从列表中返回一个随机项目。

In Listing 9-5, the colors list contains the names of several colors. It chooses one at random using the choice() function and then prints it:

在清单 9-5 中，colors 列表包含几种颜色的名称。它使用 choice() 函数随机选择一种颜色，然后将其打印：

```
import random
colors = ["red", "green", "blue", "yellow", "orange", "purple"]
print(random.choice(colors))
```

### Listing 9-5: Printing a random color from a list of colors

### 清单 9-5：从颜色列表中打印随机颜色

When you run the code, the program will output an item from the list at random.

运行代码时，程序将随机输出列表中的一个项目。

## MISSION #51: RANDOM BLOCK

## MISSION #51：随机方块

In Minecraft, selecting a random block ID from a range of numbers can cause problems in the program because some block IDs don't have corresponding blocks. One solution is to use a list of valid blocks to select from at random. Lists allow you to create a limited number of items and then select one at random using the choice() function.

在 Minecraft 中，从一组数字中随机选择方块 ID 可能会导致程序出现问题，因为某些方块 ID 没有对应的方块。一个解决方案是使用有效方块列表进行随机选择。列表允许你创建有限数量的项目，然后使用 choice() 函数随机选择一个。

Your mission is to create a list of block IDs, select a random block from that list, and then set the block to the player's position. You can use Listing 9-5 as a starting point.

你的任务是创建一个方块 ID 列表，从该列表中随机选择一个方块，然后将方块设置到玩家位置。你可以使用清单 9-5 作为起点。

First, create a list of block IDs. Second, use the random.choice() function to select a block from the list. Third, use the setBlock() function to place the random block in the Minecraft game.

首先，创建一个方块 ID 列表。其次，使用 random.choice() 函数从列表中选择一个方块。第三，使用 setBlock() 函数将随机方块放置到 Minecraft 游戏中。

Save the program as randomBlock.py in the lists folder.

将程序保存为 lists 文件夹中的 randomBlock.py。

Include as many blocks as you want in your list. For my list I chose five blocks, including melon, diamond, and gold. You can see the result of running the program in Figure 9-6.

在你的列表中包含任意数量的方块。我的列表中选择了五个方块，包括西瓜、钻石和金块。你可以在图 9-6 中看到运行程序的结果。

![](img/2b5b059d88b6dd261650731fcdce517a_205_0.png)

### Figure 9-6: The program randomly selected a gold block.

### 图 9-6：程序随机选择了一个金块。

## COPYING A LIST

## 复制列表

Copying lists is quite tricky in most programming languages. List variables do not actually contain values; instead, they contain a reference to an address in your computer's memory that has further references to the values contained in the list. Although your computer takes care of this capability behind the scenes, it's worthwhile to understand how it works because it will make you a smarter programmer! You can view the memory address of a list using the id() function:

在大多数编程语言中，复制列表都相当棘手。列表变量实际上并不包含值；相反，它们包含对计算机内存中地址的引用，该地址进一步引用列表中包含的值。虽然你的计算机在幕后处理了这个功能，但了解它的工作原理是值得的，因为这会让你成为一个更聪明的程序员！你可以使用 id() 函数查看列表的内存地址：

```
>>> cake = ["Eggs",
"Butter",
"Sugar",
"Milk",
"Flour"]
>>> print(id(cake))
```

For example, the output of this code on my computer was 3067456428. The value 3067456428 is the memory location where cake is stored. When you run this code on your computer, you’ll probably get a different number because it’s stored in a different place in your computer’s memory.

例如，这段代码在我的计算机上的输出是 3067456428。值 3067456428 是 cake 存储的内存位置。当你在自己的计算机上运行这段代码时，你可能会得到一个不同的数字，因为它存储在计算机内存的不同位置。

You don’t need to understand this behavior fully, but you do need to know that it has consequences when you want to copy a list into another variable. Instead of the values in the list being copied as you would expect, the memory location of the list is copied into the new variable. This means that when you change the value in either list, it will affect the other.

你不需要完全理解这种行为，但你需要知道，当你想要将列表复制到另一个变量时，这会带来后果。列表中的值不会像你预期的那样被复制，而是列表的内存位置被复制到新变量中。这意味着当你更改任一列表中的值时，会影响另一个列表。

For example, the following program creates a list called cake and then sets the value of chocolateCake to be the same as cake. An item, “chocolate”, is then added to the chocolateCake list:

例如，以下程序创建一个名为 cake 的列表，然后将 chocolateCake 的值设置为与 cake 相同。然后，一个项目“chocolate”被添加到 chocolateCake 列表中：

```
>>> cake = ["Eggs",
...         "Butter",
...         "Sugar",
...         "Milk",
...         "Flour"]
>>> # Store the list in a second variable
>>> chocolateCake = cake
>>> chocolateCake.append("Chocolate")
```

Unfortunately, “chocolate” is also added to the cake list, even though you didn’t want it to be. You can see this mistake when the lists are printed:

不幸的是，“chocolate”也被添加到了 cake 列表中，尽管你不希望这样。当列表被打印时，你可以看到这个错误：

```
>>> print(cake)
['Eggs', 'Butter', 'Sugar', 'Milk', 'Flour', 'Chocolate']
>>> print(chocolateCake)
['Eggs', 'Butter', 'Sugar', 'Milk', 'Flour', 'Chocolate']
```

This problem happens because the variables store the memory location of the list, not the items in the list.

这个问题发生是因为变量存储的是列表的内存位置，而不是列表中的项目。

A simple way to overcome this problem is to use a list slice. When you slice food with a knife, you are cutting it into different pieces. A list slice in Python is similar. When you slice a list, you take a piece of the list. You can use a list slice to take only certain items in a list, but in this case, you’ll be using a list slice to copy every item in a list. To copy the cake list into the chocolateCake variable, use this code:

解决这个问题的一个简单方法是使用列表切片。当你用刀切食物时，你正在将其切成不同的部分。Python 中的列表切片类似。当你切片列表时，你取列表的一部分。你可以使用列表切片只取列表中的某些项目，但在这种情况下，你将使用列表切片来复制列表中的每个项目。要将 cake 列表复制到 chocolateCake 变量中，请使用此代码：

```
>>> chocolateCake = cake[:]
```

The chocolateCake variable will now contain the values of the cake list but with a different memory address.

chocolateCake 变量现在将包含 cake 列表的值，但具有不同的内存地址。





蛋糕原料的代码可以使用列表切片来修正：

```
>>> cake = ["Eggs",
"Butter",
"Sugar",
"Milk",
"Flour"]
```

```
>>> # Store the list in a second variable
>>> chocolateCake = cake[:]
>>> chocolateCake.append("Chocolate")
```

你可以看到，cake 中的项目已使用 [:] 在 1 处复制到 chocolateCake 中。

Here is the output:

```
>>> print(cake)
['Eggs', 'Butter', 'Sugar', 'Milk', 'Flour']
>>> print(chocolateCake)
['Eggs', 'Butter', 'Sugar', 'Milk', 'Flour', 'Chocolate']
```

请注意，现在两个列表中的值都不同了——只有 chocolateCake 包含“Chocolate”值。

## 项目和 IF 语句

要查找某个值是否在列表中，可以使用 in 运算符。in 运算符位于要检查的值和列表之间。如果该值在列表中，表达式的求值结果为 True；如果该值不在列表中，表达式的求值结果为 False。

以下示例检查值“Eggs”是否在 cake 列表中：

```
>>> cake = ["Eggs", "Butter", "Sugar", "Milk", "Flour"]
>>> print("Eggs" in cake)
```

将打印值 True，因为“Eggs”在列表中。

你当然可以将 in 运算符用作 if 语句条件的一部分。以下代码扩展并调整了此示例，以使用 if 语句而不是打印布尔值。它检查“ham”是否在 cake 列表中，并根据是否在列表中打印不同的消息：

```
>>> cake = ["Eggs", "Butter", "Sugar", "Milk", "Flour"]
>>> if "ham" in cake:
...     print("That cake sounds disgusting.")
... else:
...     print("Good. Ham in a cake is a terrible mistake.")
```

你可以将 not 运算符与 in 运算符结合使用，以产生相反的效果。代码不会在项目在列表中时返回 True，而是会返回 False，反之亦然。具体如下（请注意，if 和 else 语句的主体也已互换）：

```
>>> cake = ["Eggs", "Butter", "Sugar", "Milk", "Flour"]
>>> if "Ham" not in cake:
...     print("Good. Ham in a cake is a terrible mistake.")
... else:
...     print("That cake sounds disgusting")
```

你可以在程序中使用任一种技术。只需选择你认为最合理的一种即可！

## 任务 #52：夜视之剑

在 Minecraft 中探索洞穴时，你是否忘记带足够的火把？我总是这样。有时我连火把都忘带，而且已经深入洞穴无法返回。于是我在黑暗中摸索，不确定是否找到了任何有用的东西。但是，利用你的 Python 知识，你可以编写一个程序，帮助你用剑找到钻石。

让我们编写一个基本程序，使用 pollBlockHits() 函数检查你击中的方块是否有任何钻石矿石。这对于在没有光线的情况下探索洞穴或在黑暗中玩“找钻石矿石”游戏很有用。代码在清单 9-6 中。将其复制到新文件，并保存为 lists 文件夹中的 nightVisionSword.py。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

blocks = []

while True:
    hits = mc.events.pollBlockHits()
    if len(hits) > 0:
        hit = hits[0]
        x, y, z = hit.pos.x, hit.pos.y, hit.pos.z
        block = mc.getBlock(hit.x, hit.y, hit.z)
        blocks.append(block)

    # Add the if statement here

    time.sleep(0.2)
```

清单 9-6：此程序将帮助你在黑暗中找到钻石矿石。

请注意 hit.pos.x、hit.pos.y 和 hit.pos.z 的使用方式 ①。每次击中都使用元组存储被点击方块的坐标。你可以使用点号访问这些坐标。在此示例中，变量名 hit 用于命名包含每个被击中方块的列表，因此我使用 hit.pos.x、hit.pos.y 和 hit.pos.z 访问坐标。

代码几乎完成。唯一剩下的任务是检查是否找到了钻石。添加一个 if 语句 ②，以检查钻石矿石（方块 ID 56）是否在 blocks 列表中，如果是，则在聊天中发布消息“你找到了一些钻石矿石！”。在 if 语句内部添加一个 break 语句，以便在找到矿石时循环停止重复。

图 9-7 显示了程序的运行情况。

![](img/2b5b059d88b6dd261650731fcdce517a_209_0.png)

图 9-7：天黑了，但我找到了一些钻石矿石。耶！

如果你不像我那么健忘，记得带火把进入洞穴，你仍然可以将此代码用作游戏。在地下做一个没有光线的房间，并在墙上的某个地方放置一个钻石矿石。运行程序，看看在黑暗中找到钻石矿石需要多长时间。记住要用剑右键点击！这是 pollBlockHits() 函数记录你击中哪些方块的唯一方式。

> **奖励目标：钻石挑战**
>
> 将 nightVisionSword.py 程序改成一个完整的小游戏会很酷。你能自动生成一个房间，在其中随机放置一个钻石方块，把玩家放入该房间，然后计时他们在黑暗中找到方块需要多长时间吗？

## 字典

字典是一种采用不同方法的列表。字典不使用索引来标识项目，而是使用程序员定义的一组键来标识项目。

例如，这个 raceTimes 字典存储了参加比赛的人的姓名及其比赛成绩：

```
raceTimes = { 'Katy': 26,
 'Alex': 30,
 'Richard': 19 }
```

键唯一标识字典中的每个值。在此示例中，键是人的姓名。'Katy' 键关联的值为 26。

与列表一样，字典是可变的；其内容可以更改。

### 定义字典

要定义字典，请使用一对花括号括起一组键值对。例如，你可以使用字典来描述一个人。你可以使用 'name' 和 'favoriteAnimal' 等键来存储关于此人的信息，如下所示：

```
person = { 'name': 'David',
 'age': 42,
 'favoriteAnimal': 'Snake',
 'favoritePlace': 'Inside a cardboard box' }
```

在此示例中，每个键都是字符串。每个键使用冒号与一个值配对。例如，'age' 是一个键，42 是其对应的值。字典中的项目随后用逗号分隔。

你可能已经注意到，使用字典使程序员更容易理解列表中每个项目代表的内容；例如，很容易理解 'name' 键存储的是姓名，而不是数字或其他随机信息。

你也可以使用整数和浮点数作为字典键。当你想要与值匹配的键不遵循严格序列时，在字典中使用浮点数或整数非常有用。

以下示例创建一个火车时刻字典。火车时间（浮点数）存储为键，火车目的地存储为值：

```
trainTimes = { 1.00: 'Castle Town',
 2.30: 'Sheep Farm',
 3.15: 'Lake City',
 3.45: 'Castle Town',
 3.55: 'Storage Land'
}
```

因为字典可以存储成对的两个相关数据，所以它们非常适合这种情况。如果我使用火车目的地列表而不是字典，我将无法将时间与目的地匹配。我只能使用列表的索引位置，即 0、1、2、3、4 等等，而不是时间。

### 访问字典中的项目

要访问字典中项目的值，请使用方括号和键，而不是索引。键通常是字符串或整数。在创建使用字符串作为键的字典时，请确保将它们放在引号中。

例如，要访问先前创建的 person 字典中 'name' 键的值，你将使用此语法：

```
person = {'name': 'David',
          'age': 42,
          'favoriteAnimal': 'Snake',
          'favoritePlace': 'Inside a cardboard box'}
```

```
agentName = person['name']
```

agentName 变量将包含值 'David'，因为它访问了 'name' 键的值。同样，如果你想访问代理人的年龄，将使用 'age' 键：

```
agentAge = person['age']
```

这将把值 42 存储在 agentAge 变量中。

在 trainTimes 示例中，你可以使用键值（火车时间，即浮点数）来访问字典中的值（目的地）：

```
trainTimes = {1.00: 'Castle Town',
              2.30: 'Sheep Farm',
              3.15: 'Lake City',
              3.45: 'Castle Town',
              3.55: 'Storage Land'
            }
```

```
myTrain = trainTimes[3.15]
```

访问 trainTimes 字典中的 3.15 键会将 myTrain 变量设置为 'Lake City'。





## 任务 #53：观光指南

使用字典时，可以将任何数据类型作为值存储，甚至包括列表和元组。例如，你可以存储一个包含 x、y 和 z 值的元组。下面是实现此功能的代码示例：

```
places = {'living room': (76, 1, -61), 'Bedroom': (61, 9, -61)}
```

places 字典存储了两个条目。字典的键是我 Minecraft 游戏中某个位置的名称（例如我的客厅或卧室），值是一个坐标元组。如果我想访问我客厅的坐标，我会使用以下代码：

```
location = places['living room']
x, y, z = location[0], location[1], location[2]
```

你的任务是创建一个程序，使用字典存储 Minecraft 游戏中不同地点的位置，以便你可以通过名称传送到它们。在字典中包含你想要的任意数量的地点。要传送到这些位置，你需要访问字典中存储的坐标元组，然后将 x、y 和 z 设置为元组中存储的值。代码中的注释显示了在哪里执行此操作。

将清单 9-7 复制到 IDLE 文本编辑器中，并将其保存在 lists 文件夹中，文件名为 sightseeingGuide.py。

sightseeingGuide.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Add locations to the dictionary
places = {}

choice = ""
while choice != "exit":
    choice = input("Enter a location ('exit' to close: ")
    if choice in places:
        # Store the dictionary item's value using its key (choice)
        location =
        # Store the values stored in the tuple in the x, y, and z variables
        x, y, z =
        mc.player.setTilePos(x, y, z)
```

清单 9-7：用于传送到不同位置的一些实用代码

我包含了一条语句，要求你输入想要前往的位置名称。此输入存储在 choice 变量中。然后程序使用 if 语句检查 choice 的值是否在字典中。最后一行使用 x、y 和 z 变量将玩家传送到字典中存储的位置。

运行程序时，输入你想要前往的位置名称。图 9-8 显示了我的程序版本将我传送到游戏中不同地方的情景。

![](img/2b5b059d88b6dd261650731fcdce517a_213_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_213_1.png)

图 9-8：我传送到了我的客厅（顶部）和卧室（底部）。

## 更改或添加字典中的条目

更改字典中条目的值不需要太多工作。你使用带有键的方括号来访问该条目，并像设置普通变量一样（使用等号）对其赋值。你也可以使用这种方法添加新条目。

让我们将 person 字典中 age 条目的值从 42 更改为 43：

```
person["age"] = 43
```

我们还添加一个名为 location、值为 'USS Discovery' 的新条目：

```
person["location"] = 'USS Discovery'
```

运行此代码后，字典将有一个名为 location 的新键，其值为 'USS Discovery'。

## 删除字典中的条目

有时你会想要删除字典中的一个条目。与列表一样，你使用 del 关键字来执行此操作。例如，要删除 person 字典中的 favoriteAnimal 条目，你可以这样做：

```
del person["favoriteAnimal"]
```

如你所见，它的工作方式就像从列表中删除条目一样。

## 任务 #54：方块击中得分

在任务 #50（第 180 页）中，你编写了一个程序，用于统计玩家在 60 秒内用剑击中方块的次数。虽然这个程序很有趣，但如果你能记录所有参与者的得分，那就更酷了。

要给游戏添加记分板，你将使用一个字典。该字典将存储玩家的姓名和得分，然后可以与其他所有人的得分一起显示。

要开始，打开 swordHits.py 并将其保存为 lists 文件夹中的 swordHitsScore.py。将代码更新为与清单 9-8 匹配，我在其中对程序做了一些更改，使其重复运行、询问玩家姓名，然后打印所有得分。（我还包含了 swordHits.py 中缺失代码的解决方案。）较旧的部分已变灰。（记住要缩进循环内的所有内容。）

```
### Connect to the Minecraft game
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time
name = ""
scoreboard = {}
while True:
    # Get the player's name
    name = input("What is your name? ")
    # Break loop if name is exit
    if name == "exit":
        break

    mc.postToChat("Go!")

    # Wait 60 seconds
    time.sleep(60)

    # Get the list of block hits
    blockHits = mc.events.pollBlockHits()

    # Display the length of the block hits list to chat
    blockHitsLength = len(blockHits)
    mc.postToChat("Your score is " + str(blockHitsLength))

    # Add the player to the scoreboard

    # Display the scoreboard
    print(scoreboard)
```

清单 9-8：代码完成后，它将向方块击中游戏添加记分板。

要完成程序，你需要存储每个玩游戏的玩家的姓名和得分。通过在代码 1 处的数据片段添加一个新字典条目来实现这一点。该字典称为 scoreboard，玩家的姓名存储在 name 变量中。图 9-9 显示了我的记分板输出。

![](img/2b5b059d88b6dd261650731fcdce517a_215_0.png)

图 9-9：我的朋友和我玩了一场游戏，Jim 以 274 次方块击中获胜。

注意 你可能已经注意到，当打印 scoreboard 字典时，它不易阅读。你将在任务 #59（第 205 页）中学习如何修复此问题。

## 附加目标：最佳得分

目前，如果有人玩两次或更多次 swordfightScore.py 游戏（并输入相同的用户名），程序只会记录他们最近的得分。你能想出如何使用 if 语句来检查玩家是否已经输入过得分，并且仅在新得分大于之前得分时才存储新得分吗？以下是帮助你的代码开头。它检查某人的姓名是否已经在 scoreboard 字典中：

```
if name in scoreboard:
```

## 你学到了什么

出色的工作！在本章中，你学习了列表、元组和字典。你了解到它们可以在单个变量中存储多个数据值。它们是构建和存储程序中数据的非常有用的方式。

在任务中，你创建了几个使用列表、字典和元组的有趣程序。使用列表，你使用青金石和玻璃创建了一个进度条。使用元组，你学习了一种更快速的方法来设置 x、y 和 z 变量。而字典允许你存储你建造的东西的坐标，然后通过输入它们的名称传送到那里。

在第 10 章中，你将通过学习 for 循环来进一步深化对列表的了解。你将创建一些非常酷的程序，包括一个可以用来复制你建造的物品的程序。

# 使用 for 循环的 Minecraft 魔法

![](img/2b5b059d88b6dd261650731fcdce517a_217_0.png)

现在是时候学习 for 循环了。for 循环非常有用，因为它们遍历项目列表，就像你在第 9 章中看到的列表一样。这意味着当你想要在程序中将循环与列表一起使用时，它们非常完美。

在跟随本章中的任务时，你将使用 for 循环来生成楼梯、柱子、金字塔和风化墙壁。使用嵌套 for 循环和列表，你将能够创建像素艺术并在几秒钟内生成新结构。for 循环是在 Minecraft 中构建的非常强大的工具！

## 简单的 for 循环

for 循环会对列表中的每个项目重复执行一段代码，直到列表结束，而不是像 while 循环或 if 语句那样使用条件。

你在 for 语句中使用的列表可以包含任意数量的任何数据类型的项目。for 循环将按顺序（即按索引）遍历每个项目。例如，要打印面条汤列表中的每个项目，我们将使用以下代码：

```
noodleSoup = ["water", "soy sauce", "spring onions", "pepper", "noodles",
"beef", "vegetables"]

for ingredient in noodleSoup:
    print(ingredient)
```

我们使用 for 运算符告诉 Python 我们正在使用循环。for 运算符后面是一个变量 ingredient，它表示循环当前正在使用的项目。每次循环迭代时，该值都会更改，直到它遍历了列表中的每个项目。循环第一次执行时，值将是索引位置 0 中的项目（在此示例中为 "water"），第二次值将是索引 1 中的项目（"soy sauce"），第三次值将是索引 2 中的项目（"spring onions"），依此类推。

语句末尾的 in 运算符和列表名称告诉 Python 你正在使用哪个列表。此示例中的列表名为 noodleSoup。循环对列表中的每个项目执行一次，然后在到达列表末尾时结束。以下是该程序的输出：

```
water
soy sauce
spring onions
pepper
noodles
beef
vegetables
```

列表中的每个项目都被打印出来了！现在让我们在 Minecraft 中用 for 循环玩得开心一点。

## 任务 #55：魔法棒

Minecraft 中的每个工具都有其自身的用途。铲子挖掘泥土，镐子破坏石块，斧头砍伐木材，剑攻击坏蛋。通常，你无法改变工具的行为；你只能接受剑只能攻击敌人。但是使用 Python，你可以改变工具的工作方式。在这个程序中，我们将把剑变成一根魔法棒。

在第 9 章中，我们学习了 pollBlockHits() 函数。该函数返回剑击中的方块坐标列表。使用 for 循环，你可以访问此列表中的每组坐标。我们将把过去 60 秒内击中的所有方块变成西瓜。你可以在图 10-1 中看到它的工作原理。





![](img/2b5b059d88b6dd261650731fcdce517a_219_0.png)

### 图 10-1：阿拉卡达布拉！我击中的所有方块现在都变成了西瓜。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

time.sleep(60)

hits = mc.events.pollBlockHits()
block = 103
```

### 清单 10-1：魔法棒程序的开头

要获取方块击中列表，我们调用 `pollBlockHits()` 函数并将结果存储在 `hits` 变量中。①

包含一行代码，用于获取你击中的任何方块的位置，并将其坐标存储在 `x`、`y` 和 `z` 变量中。② 它使用元组（在第 175 页“元组”中介绍）在一行中为三个变量赋值。

目前，这行代码无法工作，因为 `hit` 变量不存在。在 ③ 处创建一个 `for` 循环，并将 `for` 循环的变量命名为 `hit`。`for` 循环应遍历 `hits` 列表。`for` 循环第一部分的代码应该如下所示：

```
for hit in hits:
```

确保将获取 x、y 和 z 值的代码行缩进到 ① 处的 for 循环内。在 for 循环的最后一行，添加 setBlock() 函数，在 x、y 和 z 坐标处设置一个西瓜方块 ②。

当用户运行完成的程序时，他们将有 60 秒时间四处奔跑，并用剑尽可能多地右键点击方块。60 秒后，所有被剑击中的方块都将变成西瓜。

## 附加目标：你是个巫师

修改 magicWand.py 程序，使其传送玩家：第一次击中设置位置，第二次击中将玩家传送到该位置。

## range() 函数

range() 函数创建一个整数列表。它是为 for 循环快速创建数字列表的好方法。让我们来看看，并向 range() 函数传递两个参数，0 和 5：

```
aRange = range(0, 5)
```

这是一种比逐个写出列表中每个项目更快的创建列表的方式，如下所示：

```
aRange = [0, 1, 2, 3, 4]
```

请注意，range() 函数的第二个参数是 5，但列表中的最后一个项目是 4。这是因为该函数只创建小于但不等于第二个参数的值。

要创建一个使用 range() 函数打印 1 到 15 数字的循环，你将使用以下代码：

```
for item in range(1, 16):
    print(item)
```

你可以像这样打印列表中每个项目的两倍值：

```
for item in range(1, 16):
    print(item * 2)
```

你也可以使用 while 循环做同样的事情，你在第 7 章中学习过。以下代码使用 while 循环而不是 for 循环来打印 1 到 15 的数字：

```
count = 1
while count < 16:
    print(count)
    count += 1
```

请注意，for 循环更简单、更易读。在大型复杂程序中，for 循环通常比带有 count 变量的 while 循环是更好的选择。

## 任务 #56：魔法楼梯

使用 Minecraft 与 Python 的最佳功能之一是，你可以只需几行代码快速构建东西。你不需要花大量时间建墙，只需运行一些代码即可完成。你还可以根据需要多次重用代码，节省时间和精力。

建造楼梯是一项通常需要花费很长时间的任务。幸运的是，只需几行 Python 代码，你就可以在 Minecraft 中快速创建楼梯。在这个任务中，你将使用 for 循环在游戏世界中生成一个楼梯。

清单 10-2 使用 while 循环在 Minecraft 中创建一个楼梯。将其另存为 forLoops 文件夹中的 stairs.py。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x, y, z = pos.x, pos.y, pos.z

stairBlock = 53

step = 0
while step < 10:
    mc.setBlock(x + step, y + step, z, stairBlock)
    step += 1
```

### 清单 10-2：使用 while 循环创建楼梯的程序

虽然你可以像这里所示使用 while 循环来编写这个程序，但 for 循环实际上更合适。与 while 循环不同，for 循环不需要计数或 step 变量。相反，你可以使用 range() 函数来确定循环重复的次数。

要完成程序，请修改代码，使其使用 for 循环而不是 while 循环。

你可以在图 10-2 中看到程序的结果。

> **附加目标：往下走？**
>
> 目前，stairs.py 程序只向一个方向建造楼梯。试着想出如何向其他方向建造楼梯。提示：你将在 setBlock() 函数中使用可选的方块状态参数，并对 x 或 z 变量进行加减操作。

![](img/2b5b059d88b6dd261650731fcdce517a_222_0.png)

### 图 10-2：你的魔法楼梯将通向何处？

## 玩转 range()

你已经了解了一些关于 range() 函数的知识，以及向函数传递两个参数时会发生什么。如果只传递一个参数呢？在 IDLE shell 中输入这段代码来看看会发生什么：

```
>>> aRange = range(5)
>>> list(aRange)
[0, 1, 2, 3, 4]
```

当你只给 range() 函数一个参数时，它将从 0 开始，并存储每个值，直到比你作为参数传入的值小一。换句话说，就好像你为第一个参数传入了 0，为第二个参数传入了 5。在这个示例中，list() 函数显示 range() 函数创建的列表值（否则，你将看不到它们）。如你所见，list(aRange) 的值是一个从 0 开始的五个数字的列表：[0, 1, 2, 3, 4]。如果你想以 0 作为第一个值，这是一种快速创建范围的方法。

如你所见，当你向 range() 传递两个参数时，列表从提供的第一个参数开始，并在第二个参数之前结束：

```
>>> aRange = range(2, 5)
>>> list(aRange)
[2, 3, 4]
```

这个示例创建一个等效于列表 [2, 3, 4] 的范围。当你向 range() 传递三个参数时，第三个参数定义项目之间的步长。通常，range() 函数创建的列表中的每个值都比前一个值大 1。通过更改步长，你更改值之间的差异。例如，步长为 2 会使列表中的下一个值比前一个项目多 2。步长为 3 会使它比前一个项目多 3，以此类推。

例如，这个列表将前一个值加 2 来得到下一个值：

```
>>> aRange = range(3, 10, 2)
>>> list(aRange)
[3, 5, 7, 9]
```

请注意，每个项目都比前一个项目多 2（5 是 3 + 2，7 是 5 + 2，9 是 7 + 2）。

你甚至可以给 range() 一个负步长值，如下所示：

```
>>> newRange = range(100, 0, -2)
>>> list(newRange)
[100, 98, 96, 94, 92, 90, 88, 86, 84, 82, 80, 78, 76, 74, 72, 70, 68, 66, 64,
62, 60, 58, 56, 54, 52, 50, 48, 46, 44, 42, 40, 38, 36, 34, 32, 30, 28, 26,
24, 22, 20, 18, 16, 14, 12, 10, 8, 6, 4, 2]
```

请注意，列表中的值因负步长值而每次减少 2。

## 其他列表函数

因为我们正在处理列表，让我们探索一些专为与列表交互而设计的其他函数。

reversed() 函数接受一个参数，即你要使用的列表，并返回反转后的列表。最后一个项目将是第一个项目，倒数第二个项目将是第二个项目，以此类推。让我们反转一个早先的列表：

```
>>> backwardsList = reversed(aRange)
>>> list(backwardsList)
[9, 7, 5, 3]
```

列表中的项目已按我们想要的方式反转。这种列表操作在编写 for 循环时非常有用。

以下示例使用 range() 函数生成 1 到 100 的数字列表。然后它反转列表，并使用 for 循环打印它，有效地创建从 100 到 1 的倒计时：

```
countDown = range(1, 101)
countDown = reversed(countDown)
for item in countDown:
    print(item)
```

运行它以查看输出！

```
100
99
98
97
96
--snip--
3
2
1
```

你还可以在声明 for 循环时反转列表，而不需要一个变量来存储列表：

```
for item in reversed(range(0, 101)):
    print(item)
```

这个程序所需的代码行数更少，但效果相同。使用这个技巧来节省时间，以便你可以专注于构建！

## 任务 #57：柱子

在 Minecraft 中建造一座宫殿会很酷吗？因为宫殿应该宏伟，我们的宫殿应该有排高大、气势磅礴的柱子。显然，我们不想亲手建造它们，所以使用循环来建造它们是最佳解决方案。

我们将创建一个建造柱子的函数，然后在想要建造柱子时调用该函数。清单 10-3 包含建造柱子的函数。将其复制到一个名为 pillars.py 的新文件中，并将其保存在 forLoops 文件夹中。

![](img/2b5b059d88b6dd261650731fcdce517a_224_0.png)

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

def Pillar(x, y, z, height):
    """Creates a pillar. Args set position and height of pillar"""
    stairBlock = 156
    block = 155

    # Pillar top
    mc.setBlocks(x - 1, y + height, z - 1, x + 1, y + height, z + 1, block, 1)
    mc.setBlock(x - 1, y + height - 1, z, stairBlock, 12)
    mc.setBlock(x + 1, y + height - 1, z, stairBlock, 13)
    mc.setBlock(x, y + height - 1, z + 1, stairBlock, 15)
    mc.setBlock(x, y + height - 1, z - 1, stairBlock, 14)

    # Pillar base
    mc.setBlocks(x - 1, y, z - 1, x + 1, y, z + 1, block, 1)
    mc.setBlock(x - 1, y, z - 1, stairBlock, 0)
    mc.setBlock(x + 1, y, z - 1, stairBlock, 1)
    mc.setBlock(x, y + 1, z + 1, stairBlock, 3)
    mc.setBlock(x, y + 1, z - 1, stairBlock, 2)

    # Pillar column
    mc.setBlocks(x, y, z, x, y + height, z, block, 2)

pos = mc.player.getTilePos()
x, y, z = pos.x + 2, pos.y, pos.z
```





```
### Add the for loop here
### Call the function here
```

### 清单 10-3：创建支柱的函数

setPillar() 函数用于创建支柱。它接受四个参数：x、y 和 z 坐标以及支柱高度。要完成程序，请添加一个调用 setPillar() 函数的 for 循环。我们希望创建一排 20 个支柱，每个支柱相隔 5 个方块。为此，请使用带有三个参数的 range() 函数来确定将创建多少个支柱以及它们之间的间距。通过将 for 循环变量中存储的值添加到 setPillar() 函数调用中的 x 或 z 变量，可以使每个支柱保持相等的距离。图 10-3 显示了一些支柱。

![](img/2b5b059d88b6dd261650731fcdce517a_225_0.png)

图 10-3：一排璀璨的支柱

## 任务 #58：金字塔

延续使用 for 循环构建酷炫事物的主题，让我们来建造一个金字塔。金字塔由许多层组成。底层最宽，顶层——即尖顶——最窄。每一层都是一个方块正方形。我们将制作一个每层都窄两个方块的金字塔。例如，如果底层宽七个方块，下一层就宽五个方块，然后是三个方块，最后顶层宽一个方块。

清单 10-4 创建一个金字塔。将其复制到名为 pyramid.py 的新文件中，并保存在 forLoops 文件夹里。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
block = 24 # sandstone
① height = 10
② levels = range(height)
pos = mc.player.getTilePos()
③ x, y, z = pos.x + height, pos.y, pos.z
④ for level in levels:
⑤     mc.setBlocks(x - level, y, z - level, x + level, y, z + level, block)
y += 1
```

### 清单 10-4：一个倒置的金字塔程序

虽然清单 10-4 创建了一个金字塔，但它包含一个你需要修复的小错误！我们将金字塔的高度存储在 height 变量 ① 中。你可以将 height 变量的值更改为任何你想要的值。levels 变量使用 range() 函数创建一个列表，该列表包含金字塔每一层的一个项目 ②。当我们设置 x、y 和 z 变量时，height 变量会被添加到玩家的 x 坐标 ③。如果不这样做，当金字塔建成时，玩家将被困在金字塔中心。

for 循环遍历 levels 列表中的每一层 ④。创建金字塔每一层的代码行使用 level 变量来计算它创建的每个方块正方形的宽度 ⑤。每个金字塔层的宽度和长度始终是 level 变量大小的两倍。

还记得我之前提到的那个错误吗？运行程序看看问题出在哪里。金字塔是倒置的！

要修复这个问题并让金字塔正立起来，你需要对 levels 变量使用 reversed() 函数来创建一个随时间变小的列表。或者你可以耍点小聪明，使用负值调用 range() 函数。

图 10-4 显示了完成的金字塔。

![](img/2b5b059d88b6dd261650731fcdce517a_226_0.png)

图 10-4：一座宏伟的金字塔

## 遍历字典

你也可以使用 for 循环来遍历字典。当使用 for 循环处理字典时，语法与处理列表的 for 循环相同；但是，循环只会遍历字典的键。

例如，以下代码在每次循环迭代时打印循环变量。在这种情况下，它打印字典中每个项目的键：

```
inventory = {'gems': 5, 'potions': 2, 'boxes': 1}

for key in inventory:
    print(key)
```

此代码打印以下内容：

```
gems
potions
boxes
```

要打印字典中每个项目关联的值，你需要使用 dictionary[key] 语法。以下是修改代码以同时打印每个项目的值和键的方法：

```
inventory = {'gems': 5, 'potions': 2, 'boxes': 1}

for key in inventory:
    print(key + ' + ' + str(inventory[key]))
```

此示例现在打印以下内容：

```
gems 5
potions 2
boxes 1
```

请注意，此输出比字典本身更易读。通过使用循环输出字典的值，你可以更好地控制信息的显示方式。

## 任务 #59：记分板

回顾任务 #54（第 192 页）中的 swordHitsScore.py 游戏。该游戏记录了玩家在一分钟内击中的方块数量。分数连同玩家姓名一起存储在字典中。虽然程序运行良好，但程序末尾的记分板并未以非常易读的格式输出分数和姓名。它只是打印了一个没有任何格式的字典。

为了改进程序，在此任务中，你将修改 swordHitsScore.py，使其以易读的格式输出记分板字典。为此，你将使用一个 for 循环。

打开你的 swordHitsScore.py 程序（它应该在 lists 文件夹中），并将其另存为 forLoops 文件夹中的 scoreboard.py。在程序中，找到并删除这一行：

```
print(scoreboard)
```

用一个 for 循环替换这一行，该循环打印每个玩家的姓名和分数。这些值存储在 scoreboard 字典中：每个玩家的姓名是字典中的键，他们的分数是键的值。

图 10-5 显示了更新后的输出。

![](img/2b5b059d88b6dd261650731fcdce517a_228_0.png)

图 10-5：程序的输出现在更易读。

## FOR-ELSE 循环

你也可以将 else 语句与 for 循环一起使用。当将 else 与 for 循环一起使用时，它会在 for 循环到达列表末尾后执行。如果 for 循环没有到达列表末尾，else 语句将不会执行。

例如，以下是一段打印三明治配料然后使用 else 语句的代码：

```
sandwich = ["Bread", "Butter", "Tuna", "Lettuce", "Mayonnaise", "Bread"]
for ingredient in sandwich:
    print(ingredient)
else:
    print("This is the end of the sandwich.")
```

运行此代码时，它打印以下内容：

- 面包
- 黄油
- 金枪鱼
- 生菜
- 蛋黄酱
- 面包
这是三明治的结尾。

你可能认为这段代码与编写以下内容完全相同：

```
for ingredient in sandwich:
    print(ingredient)
print("This is the end of the sandwich.")
```

没错，确实如此。这两段代码做的事情是一样的。那么，将 else 与 for 循环一起使用有什么意义呢？嗯，当与 break 语句一起使用时，else 语句的行为会有所不同。我们接下来看看。

## 中断 FOR-ELSE 循环

使用 break 语句退出 for 循环是防止 else 语句执行的一种方法。

以下示例在 if 语句中包含一个 break 语句。如果当前项目是 "Mayonnaise"，循环将中断：

```
sandwich = ["Bread", "Butter", "Tuna", "Lettuce", "Mayonnaise", "Bread"]

for ingredient in sandwich:
    if ingredient == "Mayonnaise":
        print("I don't like mayonnaise on my sandwich.")
        break
    else:
        print(ingredient)

else:
    print("This is the end of the sandwich.")
```

你能预测输出结果吗？在运行此代码之前先思考一下，然后运行代码看看会发生什么。

## 任务 #60：钻石勘探者

有时当我和朋友一起玩 Minecraft 时，他们不让我使用 Python 程序来生成钻石方块。但我仍然需要钻石来制作盔甲、工具和建造钻石城堡。直挖下去寻找钻石虽然容易，但并不总能找到。

为了节省时间，我编写了一个程序来检查我正下方是否有钻石矿石。该程序获取我当前的位置，然后使用 for 循环逐个检查我下方的方块，看它们是否是钻石矿石。如果找到钻石矿石，程序会告知矿石的深度；如果未找到钻石矿石，程序会在聊天中发布一条消息，说明我下方没有钻石矿石。

创建一个新程序，并将其保存为 forLoops 文件夹中的 diamondSurvey.py。

使用 for 循环，每次迭代时将 y 变量的值更改为 -1。总共，循环应重复 50 次以检查 50 个方块的深度。每次迭代时，使用 if 语句检查该位置的方块是否是钻石矿石（方块 ID 56）。如果是钻石矿石方块，则在聊天中发布消息说明该方块在玩家下方多远，并中断循环。如果未找到钻石矿石方块，请在 for 循环中使用 else 语句发布一条消息，说明玩家正下方没有钻石矿石方块。

图 10-6 显示了正常工作的程序。

![](img/2b5b059d88b6dd261650731fcdce517a_230_0.png)

图 10-6：看起来我下方四个方块处有一个钻石矿石方块。是时候开始挖掘了！

**奖励目标：那些山里有金子**

修改 diamondSurvey.py 程序，使其也查找其他矿石方块，例如铁矿石或金矿石。

## 嵌套 FOR 循环和多维列表

在你的程序中，出于各种原因，你可以一起使用多个列表。可以在列表中包含列表，这称为多维列表。在本节中，我们将使用二维（2D）和三维（3D）列表在 Minecraft 中构建结构。





## 以二维思考

你已经学习了如何编写列表，特别是*一维*列表。之所以称其为一维列表，是因为列表中每个位置只包含一个项目。

例如，请看下面的列表，名为`oneDimensionalRainbowList`。这个列表的格式略有不同，只是为了强调每个位置只包含一个项目；除此之外，它与你之前使用过的其他列表相同：

```
oneDimensionalRainbowList = [0,
 1,
 2,
 3,
 4,
 5]
```

这个列表中有六个项目：数字 0 到 5。列表中的每个项目只有一个值，因此这是一个一维列表。

清单 10-5 在 Minecraft 中将此列表显示为羊毛方块。程序文件`rainbowStack1.py`可在本书的资源中找到。从`https://www.nostarch.com/pythonwithminecraft/`下载代码文件，或自己输入并尝试！

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

oneDimensionalRainbowList = [0, 1, 2, 3, 4, 5]

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

for color in oneDimensionalRainbowList:
    mc.setBlock(x, y, z, 35, color)
    y += 1
```

清单 10-5：构建彩虹方块堆叠

该程序创建一个方块颜色列表 1，然后使用 for 循环根据列表中的颜色 2 创建一堆羊毛方块。

运行程序后，你会得到一堆羊毛方块，如图 10-7 所示。请注意，该堆叠高六个方块，宽一个方块。在本书中，你一直在使用 x、y 和 z 变量。这些变量中的每一个也可以称为一个*维度*。该程序在 y 维度上创建一个六个方块高的堆叠。通过更改代码最后一行中的 x 变量而不是 y 变量，你可以在 x 维度上构建一堆方块，如图 10-8 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_232_0.png)

图 10-7：rainbowStack1.py 创建的彩虹方块堆叠

![](img/2b5b059d88b6dd261650731fcdce517a_232_1.png)

图 10-8：将程序最后一行中的 y 变量替换为 x 变量，会将方块构建成一行水平排列。

由于列表是一维的，你一次只能更改单个维度上一个变量的值。换句话说，你可以更改 y 变量、x 变量或 z 变量的值，但不能一次更改所有变量。

那么，是时候开始以二维思考了！一维列表允许你有一个列表，每个位置只有一个值，但二维列表允许你在列表的每个位置拥有多个值。你可以通过在原始列表的每个位置放置一个列表来实现这一点，如下所示。

```
twoDimensionalRainbowList = [[0, 0, 0],
 [1, 1, 1],
 [2, 2, 2],
 [3, 3, 3],
 [4, 4, 4],
 [5, 5, 5]]
```

仔细看，你会发现第一行有一个左方括号，后面跟着一个完整的零列表，然后是一个逗号 1。这是一个列表中的列表！我们可以将主列表称为外部列表，并说它包含嵌套列表。

索引位置 1 是一个包含三个 2 的列表。2 索引位置 2 是另一个列表，这个列表包含三个 3。每一行都重复此模式。最后一行是一个包含三个 5 的列表，后面跟着一个右方括号，用于关闭外部列表 3。这段代码显示了一个包含六个项目的列表，每个项目本身也是一个列表。这是一个二维列表！

当你在 Minecraft 中使用二维列表时，你会更好地理解它们。让我们看一个示例。通过修改 rainbowStack1.py，我们可以使其适用于二维列表。这个新程序名为 rainbowRows.py：

rainbowRows.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

twoDimensionalRainbowList = [[0, 0, 0],
 [1, 1, 1],
 [2, 2, 2],
 [3, 3, 3],
 [4, 4, 4],
 [5, 5, 5]]

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

startingX = x

for row in twoDimensionalRainbowList:
    for color in row:
        mc.setBlock(x, y, z, 35, color)
        x += 1
    y += 1
    x = startingX
```

在我解释代码之前，请看图 10-9，了解 rainbowRows.py 的输出，它是一组在 y 维度上高六个方块、在 x 维度上宽三个方块的方块。

![](img/2b5b059d88b6dd261650731fcdce517a_234_0.png)

图 10-9：使用二维列表制作彩虹墙

由于我们使用的是二维，因此需要两个 for 循环来输出 twoDimensionalRainbowList 列表中的值。第一个循环遍历外部列表中的每个项目 1。第二个循环 2（称为嵌套循环，因为它位于另一个循环内部）然后遍历每个嵌套列表中的每个项目。

例如，外部循环第一次运行时，它会获取 twoDimensionalRainbowList 列表中索引位置 0 处存储的项目，并将其存储在名为 row 的变量中 3。row 的值为 [0, 0, 0]，因为它是列表中的第一个项目。

然后，第二个循环遍历 row 列表中的每个项目，并将其存储在 color 变量中 4。在这种情况下，每个项目都将是 0。然后程序使用 color 变量来确定每个羊毛方块的颜色 5。嵌套循环在为该行放置完所有三个方块后结束，然后外部循环再次运行。接下来，外部循环移动到索引位置 1，并将值存储在 row 变量中，此时其值为 [1, 1, 1]。然后它再次运行嵌套循环来设置方块，并继续迭代，直到到达 twoDimensionalRainbowList 列表的末尾。

使用二维时，你可以同时更改两个坐标变量。在此示例中，我们在外部 for 循环的倒数第二行上递增 y 变量 6，以便每一行方块都放置在前一行之上。我们还在嵌套循环 for 循环内部递增 x 变量 7，以确保方块成行放置。然后，每次外部循环 for 循环运行时 9，我们都需要将 x 变量重置为其原始值（存储在 startingX 变量中 8）。重置 x 变量会导致每一行的第一个方块直接放置在前一行第一个方块的上方，以此类推，因此各行能够正确对齐。

## 访问二维列表中的值

在获取或设置一维列表中的值时，你使用方括号和索引位置。例如，这段代码创建一个名为 scores 的列表来记录玩家的得分，然后将索引位置 2 中的项目从 6 更改为 7：

```
scores = [1, 5, 6, 1]
scores[2] = 7
```

在二维列表中使用或更改值并没有太大区别。你仍然使用方括号和索引位置，但因为你同时访问两个列表，所以使用两组索引和方括号。让我们来看看！

这是你之前看到的列表：

```
twoDimensionalRainbowList = [[0, 0, 0],
 [1, 1, 1],
 [2, 2, 2],
 [3, 3, 3],
 [4, 4, 4],
 [5, 5, 5]]
```

如果我们想将第一个列表（索引位置 0）中的第二个项目（索引位置 1）更改为值 7，我们将使用以下代码：

```
twoDimensionalRainbowList[0][1] = 7
```

因为我们使用了两个列表，并且一个列表嵌套在另一个列表中，所以需要使用两组方括号。第一个方括号选择 twoDimensionalRainbowList 列表的索引位置 0，即其第一个嵌套列表。在第二个方括号中，我们放置要在嵌套列表中访问的索引位置，即 1。然后我们使用等号将该位置的值设置为 7。我将此代码添加到 rainbowRows.py 程序中（第 211 页）并重新运行了它。图 10-10 显示了结果。请注意，第一行的第二个方块已更改，因为我们将嵌套列表中的值更改为了 7。

如果你想获取二维列表中某个项目的值，也会使用两组方括号。例如，如果你想打印最后一行（索引 5）中第一个位置（索引位置 0）的值，你将使用以下代码：

```
print(twoDimensionalRainbowList[5][0])
```

这段代码输出值 5。





![](img/2b5b059d88b6dd261650731fcdce517a_236_0.png)

### 图 10-10：更改嵌套列表中的一个值以获得不同的结果

## 任务 #61：像素艺术

像素是构成计算机图像的单色方块。通过在网格中组合大量像素，您的计算机可以显示文本、图像、视频以及显示器上显示的其他所有内容。计算机上的所有照片和绘图都是使用像素显示的。

像素艺术在 Minecraft 中非常流行。使用 Minecraft 中不同颜色的方块，玩家在 Minecraft 中构建图片。2D 视频游戏中的角色图片是最受欢迎的一些。您可以手动创建像素艺术，或者当然，可以使用 Python 程序生成像素艺术。

在本程序中，您将使用二维列表和嵌套循环在 Minecraft 中创建像素艺术。清单 10-6 包含程序的开头部分。将其复制到名为 pixelArt.py 的新文件中，并保存在 forLoops 文件夹中。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x, y, z = pos.x, pos.y, pos.z

blocks = [[35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35]]
for row in reversed(blocks):
    for block in row:
        mc.setBlock(x, y, z, block)
        x += 1
    y += 1
    x = pos.x
```

### 清单 10-6：绘制笑脸的二维列表

该程序创建一个名为 blocks 的二维列表，其中包含方块 ID ①，然后使用两个循环在 Minecraft 世界中设置方块 ②。为了确保列表的第一行在放置到 Minecraft 中时位于顶部，而列表的最后一行位于底部，reversed() 函数与第一个 for 循环一起包含在内 ③。如果没有它，图像将与 blocks 列表的顺序相比颠倒。目前，方块全是白色羊毛方块，不显示图片。要完成程序，您需要重写二维 blocks 列表，使其绘制一个笑脸，如图 10-11 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_237_0.png)

### 图 10-11：用方块绘制的笑脸

更改列表中的值，使输出与图 10-11 匹配。您需要将列表中的一些值从羊毛方块（方块 ID 35）更改为青金石方块（方块 ID 22）。例如，将第一行更改为此：

```
blocks = [[35, 35, 22, 22, 22, 35],
```

您还需要向 blocks 列表添加更多行，以便图像的高度与图片中的一致。

### 附加目标：亲手绘制

尝试更改 `pixelArt.py` 中二维列表的值以显示不同的图片。您也可以更改列表的长度。首先在方格纸上草拟您的设计。然后将它们转换为二维列表，以便您可以在 Minecraft 中创建它们！

## 使用循环生成二维列表

使用随机数的程序很有趣，因为每次运行时它们的表现都不同。在过去，我创建了许多在二维列表中使用随机数来创建图片的程序。每个随机数可能显示一种颜色，或者在 Minecraft 的情况下，显示一个不同的方块。

以下是一个生成随机数并将其存储在二维列表集合中的程序的开头：

```python
import random
randomNumbers = []
for outer in range(10):
    randomNumbers.append([])
    for inner in range(10):
        number = random.randint(1, 4)
        randomNumbers[outer].append(number)
print(randomNumbers)
```

该程序以一个名为 `randomNumbers` 的空列表开始 1。每次外层循环重复时，它都会将一个新的空列表添加到 `randomNumbers` 列表中 2。在内层循环中，程序随后生成 1 到 5 之间的随机数并将其存储在内层列表中 3。内层循环重复 10 次，以在每个内层列表中生成 10 个项目。

在添加换行以提高可读性后，程序的输出如下（请注意 10 个内层列表中的 10 个项目）：

```
[[3, 1, 4, 1, 4, 1, 2, 3, 2, 2],
 [1, 3, 4, 2, 4, 3, 4, 1, 3, 2],
 [4, 2, 4, 1, 4, 3, 2, 3, 4, 4],
 [1, 4, 3, 4, 3, 4, 3, 3, 4, 4],
 [3, 1, 4, 2, 3, 3, 3, 1, 4, 2],
 [4, 1, 4, 2, 3, 2, 4, 3, 3, 1],
 [2, 4, 2, 1, 2, 4, 4, 2, 4, 3],
 [3, 1, 3, 4, 1, 4, 2, 2, 4, 2],
 [4, 3, 1, 2, 4, 2, 2, 3, 4, 1],
 [3, 1, 3, 3, 2, 3, 1, 4, 1, 2]]
```

通过将随机数融入您的 2D Minecraft 创作中，您可以创建一些非常酷的效果，这些效果手工制作会很困难！

## 任务 #62：风化墙

当我在 Minecraft 中建造墙壁时，我不会使用单一类型的方块。通过用苔石方块替换一些圆石方块，我可以将一面普通的墙变成一面看起来受损、风化、有机且酷炫的墙。虽然手工建造墙壁很有趣，但我永远无法让我随机添加的方块看起来足够随机。您可能已经猜到，让破损的墙壁看起来更随机的解决方案是使用 Python 程序。

要使用 Python 生成风化墙，您需要将程序分解为两个主要步骤：

- 1. 创建一个二维列表并在列表中存储方块值。
- 2. 将二维列表输出到 Minecraft 世界中。

为了帮助您入门，清单 10-7 包含复制随机方块值、设置列表和获取玩家位置的代码。将清单复制到名为 `brokenWall.py` 的新文件中，并保存在 `forLoops` 文件夹中。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import random

def brokenBlock():
    brokenBlocks = [48, 67, 4, 4, 4, 4]
    block = random.choice(brokenBlocks)
    return block

pos = mc.player.getTilePos()
x, y, z = pos.x, pos.y, pos.z

brokenWall = []
height, width = 5, 10

### Create the list of broken blocks

### Set the blocks
```

### 清单 10-7：创建破损墙的程序开头

`brokenBlock()` 函数返回一个用于构建墙壁的随机方块值。width 和 height 变量设置墙壁的宽度和高度。

要完成程序，您需要生成一个方块值的二维列表，然后使用这些值在 Minecraft 中构建设计。

从空列表 `brokenWall` 开始。使用嵌套在另一个 `for` 循环内的 `for` 循环，使用 `brokenBlock()` 函数生成随机方块值。将方块值存储在列表中，并将这些列表存储在 `brokenWall` 列表中。然后使用另一组嵌套循环在 Minecraft 中放置方块。

当您的程序完成后，移动到您想在 Minecraft 世界中建造风化墙的位置并运行代码。您可以使用该程序装饰城堡或在森林中创建看起来诡异的废墟。尝试不同的位置，看看您最喜欢哪个！图 10-12 显示了运行程序时墙壁的样子。

![](img/2b5b059d88b6dd261650731fcdce517a_240_0.png)

### 图 10-12：带有随机生成破损方块的墙壁。它看起来可能闹鬼！

### 附加目标：创建多彩墙壁

在 brokenWall.py 程序中，更改 brokenBlock() 函数的 brokenBlocks 列表中的方块值，以创建各种墙壁。尝试将方块值更改为不同颜色的羊毛，看看会发生什么！

## 三维思维

当然，Minecraft 是一款使用三维的游戏。在本书中，您一直在使用三维。您在大多数程序中使用的 x、y 和 z 变量中的每一个都代表一个维度。

您已经看到如何将一组列表放入另一组列表中以获得二维列表并创建酷炫的像素艺术和风化墙壁。将第三组列表放入二维列表中会创建一个三维列表，这让您的构建技能提升到一个全新的维度！

三维列表在 Minecraft 中非常有用，因为您可以使用它们来复制 3D 结构，例如建筑物、雕塑和许多其他东西。

清单 10-8 中的三维列表内部嵌套了四个列表。关键是，在这些嵌套列表的每个索引内部是另一个列表！基本上，此列表中的每个项目都是一个 2D 列表。我添加了空注释以使列表更易于阅读。





cube = [[[57, 57, 57, 57],
         [57, 0, 0, 57],
         [57, 0, 0, 57],
         [57, 57, 57, 57]],
        ,
        [[57, 0, 0, 57],
         [0, 0, 0, 0],
         [0, 0, 0, 0],
         [57, 0, 0, 57]],
        ,
        [[57, 0, 0, 57],
         [0, 0, 0, 0],
         [0, 0, 0, 0],
         [57, 0, 0, 57]],
        ,
        [[57, 57, 57, 57],
         [57, 0, 0, 57],
         [57, 0, 0, 57],
         [57, 57, 57, 57]]]

清单 10-8：带有嵌套列表的三维列表

像这样的代码可以用来创建一个酷炫的立方体结构！接下来我们将深入研究一个正好能做到这一点的程序。

## 输出三维列表

三维列表非常适合存储三维对象（例如你的精彩 Minecraft 建筑）的数据。存储三维对象很重要，将它们正确地输出到 Minecraft 中同样重要。由于三维列表是一个列表中的列表中的列表，你可以在另一个 for 循环内部使用 for 循环，而该 for 循环又位于另一个 for 循环内部，以访问所有数据。换句话说，你可以使用三个嵌套的 for 循环。

在清单 10-9 中，我复制了清单 10-8 中的三维列表，并创建了一个名为 cube.py 的程序。该程序使用三个嵌套的 for 循环，一次输出三维列表的所有值，以便在 Minecraft 世界中构建一个立方体结构。

```
cube.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
cube = [[[57, 57, 57, 57], [57, 0, 0, 57], [57, 0, 0, 57], [57, 57, 57, 57]],
         [[57, 0, 0, 57], [0, 0, 0, 0], [0, 0, 0, 0], [57, 0, 0, 57]],
         [[57, 0, 0, 57], [0, 0, 0, 0], [0, 0, 0, 0], [57, 0, 0, 57]],
         [[57, 57, 57, 57], [57, 0, 0, 57], [57, 0, 0, 57], [57, 57, 57, 57]]]

startingx = x
startingy = y

for depth in cube:
    for height in reversed(depth):
        for block in height:
            mc.setBlock(x, y, z, block)
        y += 1
    x += 1
z += 1
y = startingy
```

清单 10-9. 创建由钻石制成的三维立方体的代码

图 10-13 显示了该程序的结果。

![](img/2b5b059d88b6dd261650731fcdce517a_242_0.png)

图 10-13: cube.py 程序创建的立方体

cube.py 中的代码与构建彩虹墙的二维 rainbowRows.py 程序（第 211 页）非常相似。主要区别在于 cube.py 使用三个循环而不是两个，因为它处理的是三维列表。额外的循环为结构增加了一个额外的维度：深度。新结构具有宽度、高度和深度。

每次外层循环 for depth in cube 运行时，它都会使用两个嵌套循环 for height in reversed(depth) 和 for block in height 创建一个二维列表。两个嵌套循环中的代码与 rainbowRows.py 程序中的代码相似，这意味着这些循环在 Minecraft 中构建一堵墙。

让我们来看看外层循环每次重复时的结果，以便我们可以看到它是如何一步步构建立方体的。外层循环第一次运行时，它会输出 cube 列表中索引位置 0 的方块。该列表如下所示：

```
[[57, 57, 57, 57],
[57, 0, 0, 57],
[57, 0, 0, 57],
[57, 57, 57, 57]]
```

图 10-14 显示了输出结果：我们的第一堵方块墙。

![](img/2b5b059d88b6dd261650731fcdce517a_243_0.png)

图 10-14: 第一个二维循环的结果，cube 索引 0

在游戏中构建每个二维列表后，cube.py 中 z 变量的值会增加，以便沿 z 轴移动一个方块。这为立方体增加了深度，因此我们不仅仅是在建造一堵墙。我们还需要将 y 变量的值重置回其原始值，以便每次外层循环重复时，立方体底部的方块都能对齐。如果不重置 y 变量，每组方块的 y 坐标会越来越高，从而创造出一些奇怪的楼梯！图 10-15 显示了这种情况的样子。

![](img/2b5b059d88b6dd261650731fcdce517a_243_1.png)

图 10-15: 我们重置了 y 变量，这样就不会发生这种情况！

外层循环第二次运行时，它会输出 cube 列表中索引位置 1 的方块，如下所示：

```
[[57, 0, 0, 57],
[0, 0, 0, 0],
[0, 0, 0, 0],
[57, 0, 0, 57]]
```

这添加了立方体的下一部分，如图 10-16 所示。构建完立方体的这部分后，z 变量增加 1，y 变量再次重置为其原始值。

![](img/2b5b059d88b6dd261650731fcdce517a_244_0.png)

图 10-16: 第二个二维循环的结果，cube 索引 1

循环下次重复时，它会输出 cube 中索引位置 2 的二维列表：

```
[[57, 0, 0, 57],
[0, 0, 0, 0],
[0, 0, 0, 0],
[57, 0, 0, 57]]
```

图 10-17 显示了结果。同样，z 值增加 1，y 值被重置。

然后循环第四次也是最后一次重复，输出 cube 中的索引位置 3：

```
[[57, 57, 57, 57],
[57, 0, 0, 57],
[57, 0, 0, 57],
[57, 57, 57, 57]]
```

图 10-18 显示了完成的立方体结构。

![](img/2b5b059d88b6dd261650731fcdce517a_245_0.png)

图 10-17: 第三个二维循环的结果，cube 索引 2

![](img/2b5b059d88b6dd261650731fcdce517a_245_1.png)

图 10-18: 最后一个二维循环的结果，在最终的 cube 索引位置

尝试使用这个程序——使用不同的方块类型，尝试制作一个更大的立方体，或者任何你能想象到的其他东西！在下一节中，我将向你展示如何访问三维列表中的值，以便你可以做出一些这些更改。

## 访问三维列表中的值

三维列表内部的值可以像一维列表和二维列表一样更改，使用方括号和索引位置。

让我们从我们的三维钻石立方体列表开始：

```
cube = [[[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]],
 ,
 [[57, 0, 0, 57],
 [0, 0, 0, 0],
 [0, 0, 0, 0],
 [57, 0, 0, 57]],
 ,
 [[57, 0, 0, 57],
 [0, 0, 0, 0],
 [0, 0, 0, 0],
 [57, 0, 0, 57]],
 ,
 [[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]]]
```

我想将立方体正面左下角的方块改为金块。首先，我需要访问包含立方体正面的 cube 列表索引，即 0。因此，表达式的第一部分将如下所示：

```
cube[0]
```

如果打印此表达式的值，我将得到以下输出（我已对其进行格式化，以便更易于阅读）：

```
[[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]]
```

这个二维列表代表立方体的正面。接下来，我想访问底部行，即索引 3。因此，我在表达式中添加 [3]：

```
cube[0][3]
```

如果打印存储在此位置的列表，我将得到以下内容：

```
[57, 57, 57, 57]
```

最后，我想访问行中最左边的方块，即索引 3。因此，将左下角方块更改为金块的最终表达式如下所示：

```
cube[0][3][3] = 41
```

当我运行添加了这一行的 `cube.py` 程序时，我得到了一个由钻石制成的立方体，其中有一个单独的金块，如图 10-19 所示。

![](img/2b5b059d88b6dd261650731fcdce517a_247_0.png)

图 10-19: 带有单个金色角落的修改后的立方体

## 任务 #63：复制一座建筑

尽管使用 Python 程序在 Minecraft 中构建东西可以节省大量时间，但如果你和我一样，可能仍然会花费大量精力为建筑添加细节，例如图片和家具。有时你可能需要制作特定对象的完全相同的副本，而手动复制对象可能需要花费大量时间。逐个放置每个方块也是一项繁重的工作，而且你可能会把方块放错位置。显而易见的解决方案是制作一个程序，它可以复制 Minecraft 中的建筑，并在游戏中为你构建一个副本！

完成的程序需要做两件事：首先，它会复制游戏中的一个区域并将其存储在三维列表中，然后使用该三维列表构建复制的结构。

我在清单 10-10 中包含了程序的开头部分以帮助你。将清单复制到一个新文件中，并将其保存为 `forLoops` 文件夹中的 `duplicateArea.py`。

```
duplicateArea.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

def sortPair(val1, val2):
    if val1 > val2:
        return val2, val1
    else:
        return val1, val2
```



```
def copyStructure(x1, y1, z1, x2, y2, z2):
    # Sort the highest and lowest x, y, and z values
    x1, x2 = sortPair(x1, x2)
    y1, y2 = sortPair(y1, y2)
    z1, z2 = sortPair(z1, z2)

    width = x2 - x1
    height = y2 - y1
    length = z2 - z1

    structure = []

    print("Please wait...")

    # Copy the structure
    return structure
```

```
def buildStructure(x, y, z, structure):
    xStart = x
    yStart = y

    # Build the structure

    # Get the position of the first corner
    input("Move to the first corner and press enter in this window")
    pos = mc.player.getTilePos()
    x1, y1, z1 = pos.x, pos.y, pos.z

    # Get the position of the second corner
    input("Move to the opposite corner and press enter in this window")
    pos = mc.player.getTilePos()
    x2, y2, z2 = pos.x, pos.y, pos.z

    # Copy the building
    structure = copyStructure(x1, y1, z1, x2, y2, z2)

    # Set the position for the copy
    input("Move to the position you want to create the structure and press ENTER ->")
    pos = mc.player.getTilePos()
    x, y, z = pos.x, pos.y, pos.z
    buildStructure(x, y, z, structure)
```

### 清单 10-10：程序完成后将复制建筑。

该程序分为几个部分。首先，sortPair() 函数将一对值排序为一个元组，最小值位于第一个索引位置，最大值位于第二个索引位置。例如，如果给 sortPair() 传入参数 9 和 3，它将返回值为 (3, 9) 的元组，因为 3 小于 9；它使用此函数对 x、y 和 z 值进行排序，以便在计算时宽度、长度和深度变量始终为正数。

接下来，copyStructure() 函数 ② 从游戏世界中复制结构，但它不完整 ③。buildStructure() 函数 ④ 构建结构，但它也不完整 ⑤。你将在此任务中完成这两个函数。

我添加了一个小技巧，用于获取你想要复制的建筑的坐标以及游戏中你想要构建副本的位置：使用 input() 函数，程序首先要求你将角色移动到建筑的一个角落并按下 ENTER ⑥。input() 函数会使代码等待，直到你将玩家移动到想要的位置。一旦你按下 ENTER，它就会使用 getTilePos() 函数获取玩家的位置。我们在建筑的对角再次执行相同的操作 ⑦。然后 copyStructure() 函数使用这两组坐标来复制建筑 ⑧。（在复制较大的结构时，程序的这部分运行可能需要一段时间。）最后，你移动到想要构建建筑的位置并按下 ENTER ⑨，将玩家的最后位置传递给 buildStructure() 函数。

要完成程序，你的任务是完成 copyStructure() 和 buildStructure() 函数。在 copyStructure() 函数中添加三个嵌套循环，将参数中给定的坐标之间的所有方块复制到 ⑩ 处的三维列表中。要完成 buildStructure() 函数，添加三个嵌套 for 循环，从 ⑪ 处的三维列表中输出方块值。该函数应使用其参数中给定的坐标。

确保程序遍历结构内部的 x、y 和 z 位置。使用 for 循环更改 x、y 和 z 位置。

虽然 duplicateArea.py 是一个长程序，但它非常有用，值得付出努力。完成此任务后，你将能够在 Minecraft 世界中构建整个城市！我使用 duplicateArea.py 复制了探索时发现的一个有趣的悬崖。图 10-20 显示了我想要复制的悬崖。

![](img/2b5b059d88b6dd261650731fcdce517a_249_0.png)

图 10-20：我喜欢这个悬崖的外观，所以我复制了一个副本。

使用 duplicateArea.py 程序制作副本时，首先站在外部（如果你的结构是建筑）并靠近你想要复制的对象的底部角落。然后在 IDLE 中按下 ENTER。图 10-21 显示我站在第一个角落上。

![](img/2b5b059d88b6dd261650731fcdce517a_250_0.png)

```
Python 3.4.3 (v3.4.3:9b73f1c3e601, Feb 24 2015, 22:43:06) [MSC v.1600 32 bit (Intel)] on win32
Type "copyright", "credits" or "license()" for more information.
>>>
%Run duplicateArea.py
Move to the first corner and press enter in this window
```

图 10-21：首先，我移动到结构的一个角落并在 IDLE 中按下了 ENTER。

接下来，飞上去并绕到你想要复制的对象的对角，第二次按下 ENTER。图 10-22 显示我已飞入空中并绕着悬崖移动。

![](img/2b5b059d88b6dd261650731fcdce517a_250_1.png)

```
Python 3.4.3 (v3.4.3:9b73f1c3e601, Feb 24 2015, 22:43:06) [MSC v.1600 32 bit (Intel)] on win32
Type "copyright", "credits" or "license()" for more information.
>>>
%Run duplicateArea.py
Move to the first corner and press enter in this window
Move to the opposite corner and press enter in this window
```

图 10-22：然后，我移动到结构的对角并按下了 ENTER。

你会收到一条消息，要求你等待片刻，因为程序正在复制结构。移动到你想要构建副本的位置，并等待一条询问你想在哪里构建新结构的消息（图 10-23）。

![](img/2b5b059d88b6dd261650731fcdce517a_251_0.png)

图 10-23：我等了一会儿让结构复制。然后，我移动到我想要构建副本的位置并按下 ENTER 来构建它。

当你到达新建筑的正确位置时，按下 ENTER，副本就会就在你面前构建出来！图 10-24 显示我复制的悬崖。

![](img/2b5b059d88b6dd261650731fcdce517a_251_1.png)

图 10-24：原始悬崖的副本！

## 本章所学

本章内容广泛。你学习了如何将 for 循环与列表一起使用，并学习了如何使用 range() 函数。你还了解了更多关于 for 循环和列表的内容，例如反转列表、遍历字典和中断 for 循环。你使用嵌套循环创建了二维和三维列表，这对于构建一个很棒的 Minecraft 世界非常有用。

从生成楼梯和金字塔到复制结构和创作艺术，你现在对 Minecraft 的控制力比以往任何时候都更强。本章中的程序是本书中我最喜欢的一些程序，它们将帮助你创建自己的高级项目！

本章和第 9 章都强烈关注列表和 for 循环，它们密切相关。在第 11 章，你将继续学习文件和模块，它们与函数密切相关，并且你在本书中一直在使用它们。作为任务的一部分，你将学习如何将结构保存到文件中并从文件加载结构。

# 使用文件和模块保存和加载建筑

![](img/2b5b059d88b6dd261650731fcdce517a_253_0.png)

文件是计算的重要组成部分。它们允许你保存数据以进行长期存储，并加载数据以在程序中使用。迄今为止，你一直在使用的程序仅将数据存储在变量中。你要么在程序中使用了硬编码数据，要么从用户输入中获取了数据。虽然你可以用这些数据做出惊人的事情，但你仅限于单次会话和你自己的 Minecraft 世界。一旦你学会如何存储和检索数据，你就可以将 Minecraft 创作保存到任何 Minecraft 世界中，甚至是你朋友的游戏中！

在本章中，你将学习如何从文件获取输入以及如何将数据输出到文件。你将使用 Python 中的一些内置函数，并学习如何使用两个 Python 模块（pickle 和 shelf 模块）来存储整个 Minecraft 创作。

模块可以扩展 Python 所能实现的功能。使用模块，你可以在屏幕上绘制图片或运行网站。模块还为常见任务提供函数，因此你不必编写自己的解决方案。

你还将了解 pip，这是一个非常有用的安装新模块的程序。你将通过使用 Flask 模块创建一个连接到 Minecraft 并显示玩家位置的简单网站来尝试它。

## 使用文件

使用计算机时，你始终在处理文件。每当你编写文本文档或一些 Python 代码并保存它时，你都在处理文件。文本、图片、视频和音乐都是文件！即使是这本书，在我编写时也存储为文本文件。Python 的文件处理功能易于学习，将允许你创建文件、保存文件，并从文件中读取信息，以便在 Minecraft 中做一些酷的事情。让我们从基础开始，学习如何在 Python 中读取和写入文本文件。

### 打开文件

处理文件时，打开文件是第一步。在 Python 中打开文件，你使用 open() 函数，它接受两个参数：文件的位置及其权限。文件的位置是文件在计算机上存储的地方。你将以字符串形式将其传递给 open() 函数。文件的权限控制 Python 是否被允许读取或修改文件。

在 Python 中打开（或创建）名为 secretFile.txt 的文本文件，你将使用参数 "secretFile.txt"：

```
secretFile = open("secretFile.txt", "w")
```

第二个参数 "w" 是权限参数，它指定程序被允许对文件执行什么操作。在这种情况下，w 表示程序可以将数据写入文件 secretFile.txt。

当程序使用文件名调用 open() 函数时，Python 首先检查是否已存在同名文件。如果文件存在，Python 将在程序中使用该文件的内容。如果不存在，Python 将创建一个同名的新文件。

如果你没有在文件名中指定目录（文件夹和目录是同一回事），Python 将在程序所在的目录中查找文件。如果文件存储在不同的目录中，你必须在参数中指定该目录。例如，如果 secretFile.txt 在 secrets 目录中，第一个参数将是 "/secrets/secretFile.txt"：

```
secretFile = open("/secrets/secretFile.txt", "w")
```

如果你在参数中提供了一个不存在的目录，或者文件不存在，你将收到一条错误消息。

权限参数有四个选项：

- w 这表示仅写入。仅写入权限允许程序将新数据写入文件并覆盖文件中已有的内容，


但是程序无法读取文件的内容。如果你提供的第一个参数作为名称的文件不存在，程序会创建一个新文件。

- r 这表示只读。只读权限允许程序读取文件的内容，但程序不允许修改文件的内容。此权限不能用于创建新文件。

- r+ 这表示读写。读写权限允许程序读取和更改文件的内容。程序还可以覆盖文件中已有的任何内容。但是，如果文件不存在，不会创建新文件；相反，你会收到一个错误。

- a 这表示追加。追加权限允许程序仅将新数据写入文件末尾，保持文件的其他内容完整。程序也无法读取文件的内容。此权限可用于创建新文件。

使用每种权限的情况各不相同。假设你写下了一些前往你发现的绝佳钻石矿的路线，并且想要将路线加载到 Minecraft 中而不意外更改它们。在这种情况下，你会想要使用只读权限，以确保文件中的任何内容都不会更改。或者，如果你希望某人能够向文件添加数据，但又不希望他们看到文件中存储的其他数据，你会使用追加权限。例如，如果你想让朋友向共享旅行日志添加笔记，但又不让他们窥探里面阅读你所有的秘密宝藏，你可以使用追加权限。

接下来，你将学习如何将数据写入打开的文件，并学习如何关闭该文件以便稍后使用这些数据。

## 将数据写入文件并保存

write() 函数将数据写入程序已打开的文件。这是处理文件的核心功能，因为它允许你保存各种数据。你将要写入文件的数据作为参数提供给 write() 函数。

例如，让我们打开一个文件并向其中写入一个简单的字符串：

```
secretFile = open("secretFile.txt", "w")
secretFile.write("This is a secret file. Shhh! Don't tell anyone.")
secretFile.close()
```

首先，你必须使用 open() 函数打开文件。接下来，使用点表示法调用 write() 函数将字符串写入 secretFile.txt。然后，你需要调用 close() 函数来保存并关闭文件。请务必记住包含 close() 函数；否则，数据不会被存储在文件中。

运行程序，然后在文本编辑器中打开 secretFile.txt，查看你的秘密消息是否已保存。尝试更改字符串以向文件写入不同的内容，然后再次运行程序。会发生什么？旧消息应该已被新消息替换！尝试再次更改消息，但这次传入 "a" 而不是 "w"。现在会发生什么？很酷，对吧？

## 读取文件

read() 函数读取程序已打开的文件的全部内容。你可能希望在程序中使用数据、修改数据然后将其发回文件，或者输出数据以便轻松查看。无论出于何种原因，你都会使用 read() 函数来读取文件。

要读取文件，你必须先打开它，然后在完成时记得关闭它。在程序中处理文件时，养成这个习惯非常重要，可以避免错误！

让我们读取一个文件并输出其内容，以便查看它说了什么。这个程序 showSecretFile.py 使用 read() 和 print() 函数输出文件的内容：

```
secretFile = open("secretFile.txt", "r")
print(secretFile.read())
secretFile.close()
```

首先，我们打开文件，并将 "r" 作为权限参数传入，以便我们的程序可以从文件中读取。你也可以传入 "r+"，但在这种情况下我们不是在向文件写入，因此 "r" 是最佳选择。要打印 secretFile.txt 的内容，我们将 secretFile.read() 传递给 print 语句。最后，即使我们没有向文件写入任何数据，使用 close() 函数关闭它仍然是个好主意。

运行程序看看会发生什么。secretFile.txt 的内容应该会打印到屏幕上。现在你可以读取文件，而无需像平时一样在文本编辑器中打开它！

## 读取文件的一行

假设你有一个长文本文档，只想查看其中的一部分。这时 readline() 函数就派上用场了。与获取文件全部内容的 read() 函数不同，readline() 函数一次只获取文件的一行。

要尝试 readline() 函数，首先向 secretFile.txt 添加一些文本。

你可以使用文本编辑器，也可以使用你炫酷的新 Python 技能向其中写入大量信息！如果你使用 Python 向文件写入内容，每当想要换行时，就在字符串中添加 \n。例如，如果你将 "Cool\nDance\nParty" 写入文件，Python 会将 "Cool" 放在一行，将 "Dance" 放在下一行，将 "Party" 放在最后一行，如下所示：

```
Cool
Dance
Party
```

向 `secretFile.txt` 添加文本后，将此代码写入 Python 文件，并将文件保存为名为 `files` 的新文件夹中的 `showSecretLines.py`：

```
secretFile = open("secretFile.txt", "r")
print(secretFile.readline())
print(secretFile.readline())
print(secretFile.readline())
secretFile.close()
```

再次强调，在使用 `readline()` 函数从中读取之前，你必须先打开 `secretFile.txt`。因为你希望 `showSecretLines.py` 程序从文件读取数据，所以你必须再次传入 `r`（或 `r+`）。接下来，包含三个 print 语句来打印 `secretFile.txt` 的前三行。最后，使用 `close()` 关闭文件。

`readline()` 函数从文件的第一行开始。每次使用 `readline()` 函数时，它都会自动读取下一行。这个函数非常适合打印文本文件开头的几行。

> `readline()` 函数将文件转换为字符串列表，列表中的每个项代表一行。如果你想打印文本文档中间的一行，可以循环查找并打印列表中的特定字符串！

## 任务 #64：待办事项列表

有时你可能没有太多空闲时间玩 Minecraft。你可能会在短时间的会话中，花几天时间建造复杂的结构。当你添加打开门或将玩家传送到某个位置的程序时，你的建筑会变得更加复杂，并且可能需要更长时间才能完成。跨几天进行项目工作可能会让你忘记自己在做什么以及接下来需要做什么。我经常会这样。幸运的是，你可以制作一个程序来帮助你记住！

此任务中的程序会创建一个待办事项列表并在 Minecraft 聊天中显示它。你可以使用此程序来跟踪你的 Minecraft 目标，这样当你需要停止游戏时，可以轻松地从上次停止的地方继续。

要创建待办事项列表，你将编写两个独立的程序：一个用于编写列表，另一个用于显示列表。让我们从创建编写列表的程序开始。

### 第一部分：编写待办事项列表

首先，你需要一个程序来创建待办事项列表中的项目。清单 11-1 为你提供了开端，使用 `while` 循环和 `input()` 函数将项目添加到待办事项列表中。将其复制到 IDLE 中的一个文件，并将其保存为 `files` 文件夹中的 `inputToDoList.py`。

```
inputToDoList.py
1 toDoFile = ""
2 toDoList = ""
3 toDoItem = input("Enter a to-do list item: ")
4 while toDoItem != "exit":
5     toDoList = toDoList + toDoItem + "\n"
6     toDoItem = input("Enter a to-do list item: ")
7 # Write the to-do list to the file
8 # Close the file
```

### 清单 11-1：编写待办事项列表项目的程序开端

程序创建一个名为 toDoList 的空字符串 2，它将在你输入项目时存储待办事项列表的所有项目。然后，程序使用 input() 函数要求你向待办事项列表输入一个项目 3。while 循环接着检查输入是否不等于 "exit" 4；如果不等于，程序会使用 "\n" 在末尾添加新行，将你的项目添加到待办事项列表中 5。但是，如果你输入 "exit"，循环将不再运行，你将无法再向待办事项列表添加任何项目。

你的任务是完成这个程序。为此，你需要编写打开文件、将 toDoList 写入文件，然后关闭文件的代码。在程序开始处使用 open() 函数打开文件 1。你应该以写入权限打开它。将函数打开的文件命名为 toDoList.txt。如果目录中不存在该文件，你的程序将创建它。

在程序结束时，将待办事项列表的内容写入文件，以便你稍后可以访问它。使用 write() 函数将 toDoList 变量写入 toDoFile 6。文件写入后，请确保在最后一行使用 close() 函数关闭它 7。

图 11-1 展示了我使用该程序编写待办事项列表。完成后，我输入 exit。

![](img/2b5b059d88b6dd261650731fcdce517a_258_0.png)

图 11-1：输入要做的事情，例如建造蛋糕森林和玩捉迷藏




### 第 2 部分：显示待办事项列表

既然你已经有了一个将待办事项列表写入文件的程序，现在需要在 Minecraft 聊天中逐行显示该待办事项列表。清单 11-2 为你启动了该程序。将清单复制到一个新文件中，并将其保存为 files 文件夹中的 outputToDoList.py。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

todoList = [
for line in todoList:
    # Output "line" to the chat
```

### 清单 11-2：将待办事项列表文件输出到 Minecraft 聊天中的程序

清单 11-2 使用 for 循环将 todoList.txt 文件中的每一行逐一输出到 Minecraft 聊天中。目前，该程序尚不完整。要完成程序，请添加 open() 函数来打开使用 inputToDoList.py 创建的 todoList.txt 文件。确保文件具有读取权限。打开文件后，在 for 循环内添加代码，将 line 变量中存储的字符串输出到 Minecraft 的聊天中。为此，你需要使用 readline() 和 postToChat() 函数。

图 11-2 显示了我在 Minecraft 聊天中的待办事项列表。

![](img/2b5b059d88b6dd261650731fcdce517a_259_0.png)

图 11-2：现在当我回到建筑时，我可以看到需要做什么。

## 使用模块

模块是你可以导入到 Python 中的函数集合，这样你就不必在程序中编写这些函数。模块通常有特定用途，例如执行科学计算或制作游戏，Python 提供了大量可用的模块。你可能会惊讶地发现，在本书中你一直在使用模块！Minecraft Pi API 是一个模块：每次你编写 from mcpi.minecraft import Minecraft 时，你都在使用模块。Minecraft Pi API 模块允许你将 Python 程序连接到 Minecraft。因为它是由他人预先编写的，你可以使用模块的函数而无需自己编写代码。

Python 自带了一大堆你可以在程序中使用的模块。这些模块连同你在本书中迄今学到的所有 Python，统称为 Python 标准库。你也可以安装不属于标准库的模块；我们将在“使用 pip 安装新模块”（第 252 页）中进行操作。

在本节中，你将学习所有可以设置程序以使用模块的方法。作为示例，我们将使用 pickle 模块，它提供了比仅仅从文件写入和读取数据更高级的保存和加载数据的方式。现在让我们来看看 pickle 模块。

## pickle 模块

当你将复杂数据写入文件时，pickle 模块非常有用。例如，使用本章前面使用的标准函数来存储和检索字典和多维列表具有挑战性。pickle 模块正是派上用场的地方。

pickle 模块可以为你节省数小时编写和调试存储复杂数据的自定义解决方案的时间。你也可以在简单数据上使用 pickle 模块：例如，你可以使用它来存储数字，而无需将其转换为字符串再转换回来，而这是标准文件输入和输出所必需的。

换句话说，你可以使用 pickle 模块将变量的值保存在文件中，然后直接将变量的值读入另一个程序，无需任何额外处理。数据类型与存储值时保持相同，即使数据类型是字符串、整数、浮点数或布尔值。接下来，你将学习如何以 pickle 为例导入模块。然后你将使用 pickle 保存一些复杂数据——整个 Minecraft 建筑！

## 导入 pickle

要使用任何模块的函数，需要使用 import 关键字将其导入。实际上，你已经使用 import 关键字导入了模块，例如 time 模块，以及来自 Python Minecraft API 的函数。

将模块导入程序后，可以使用点号表示法来使用模块的函数。包括模块名、一个点号以及要使用的函数。让我们导入 pickle 模块并使用其中的几个函数：

```
import pickle
locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}
secretFile = open("secretfile.txt", "wb")
pickle.dump(locations, secretFile)
```

我们在 1 处导入 pickle 模块。接下来，我们使用特殊文件权限 "wb" 打开 secretfile.txt 2。使用 pickle 打开文件时，必须在文件权限中添加 b。在此示例中，"wb" 使用 pickle 模块要求的特殊格式将数据写入文件。

dump() 函数在 2 处将数据写入文件。pickle 模块的 dump() 函数将变量存储在文件中。它接受两个参数：要写入文件的数据以及要写入的打开的文件。此示例将特工位置存储在名为 locations 的字典中，然后将该字典转储到名为 secretfile 的文件中。因为 dump() 属于 pickle 模块，所以必须使用点号表示法通过 pickle.dump() 指定模块和函数。与 Python 的标准文件函数不同，dump() 函数会自动将数据保存到文件中——你不需要使用 close() 函数关闭文件。

pickle 模块还允许你读取存储的数据。你可以使用 pickle 的 load() 函数来读取文件的内容。它接受一个参数，即要加载的文件，并返回文件的内容。以下示例加载我们之前存储的 locations 字典。将此代码添加到程序中：

```
import pickle
secretFile = open("secretfile.txt", "rb")
locations = pickle.load(secretFile)
```

首先，我们使用权限 "rb" 打开文件 4，这允许你的程序读取 pickle 使用的特殊数据格式。然后我们加载字典。

加载字典后，你可以像处理其他字典一样处理它。例如，你可以访问其中一个键的值。只需在 pickle.load() 函数之后添加此代码：

```
print(locations["Phillipa"])
```

这将打印 "Mountains"，即 'Phillipa' 键的值。这是因为使用 pickle 将文件中的字典加载到程序时，字典保持不变——它仍然是一个字典，因此我们可以访问其键和值，并像使用任何其他 Python 字典一样使用它。你也可以对列表或变量做同样的操作。

## 使用 from 子句导入单个函数

导入模块意味着你可以访问该模块中的所有函数，但有时你只需要模块中的一个函数。如果只想导入一个函数，请在导入模块时使用 from 子句。该子句允许你在每次调用函数时无需包含模块名和点号表示法即可访问该函数。你只需编写 function() 而不是 module.function()。

有时当你使用 pickle 模块时，可能只想使用 dump() 函数，而不使用其他函数。为此，请将之前编写的代码更改为如下所示：

```
① from pickle import dump

locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}

secretFile = open("secretFile", "wb")
② dump(locations, secretFile)
```

第一行使用 from 子句仅从 pickle 模块导入 dump() 函数 ①。最后一行调用 dump() 函数 ②。请注意，它没有点号表示法。你只需调用函数名而无需引用模块名。

你也可以使用 from 从模块中导入多个函数。你只需用逗号分隔函数名即可。例如，如果你想在同一文件中从 pickle 导入 dump() 和 load() 函数，可以同时导入它们：

```
① from pickle import dump, load

locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}

secretFile = open("secretFile", "wb")
② dump(locations, secretFile)

③ locations = load(secretFile)
print(locations["Phillipa"])
```

第一行使用带有逗号的 from 子句同时导入 dump() 和 load() 函数 ③。这意味着在程序的后面部分，你可以使用这些函数而无需包含函数名和点号表示法，如 ② 和 ③ 所示。





## 使用 * 导入所有函数

你也可以导入模块中的所有函数，这样每次使用时就不需要在函数名前加上模块名和点号了。你只需在 import 语句末尾输入星号（*），如下所示：

```
from pickle import *
locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}
secretfile = open('secretfile', 'wb')
dump(locations, secretfile)
locations = load(secretfile)
print(locations['Phillipa'])
```

因为这段代码使用星号①导入了模块中的所有函数，所以在调用 dump() ② 和 load() ③ 函数时不需要使用点号。

*选项* 非常方便，但也有风险！如果你同时使用多个模块，两个模块可能会有相同的函数名。出现这种情况时，Python 会感到困惑，你可能会遇到错误。因此，在使用许多模块时，最好避免使用 *选项*，而只导入你需要使用的函数。

## 为模块起个绰号

有时你会想给模块重命名，因为它的名字太长，你想在程序中使用更短的名字。或者，你想改变模块的名字以便更容易记住。或者，也许你想改变它的名字，因为该模块与另一个模块同名，你想避免冲突。

你可以在 import 语句中使用 as 子句为模块赋予一个别名——一个绰号。例如，这段代码导入 pickle 模块并将其重命名为 p：

```
import pickle as p
```

现在，每次你想使用 pickle 模块时，都可以在程序中写 p 而不是 pickle。下面是实际应用的示例：

```
p.dump(locations, secretfile)
```

注意，这里使用的是 p.dump() 而不是 pickle.dump()。这样可以节省时间，因为你不需要一直输入 pickle！

## 任务 #65：保存建筑

在 Minecraft 中，建造东西是我最喜欢的部分。我花了几个小时建造房屋、城堡、村庄和许多其他东西。但当我搬到地图的另一部分或不同的世界时，我不得不把我的作品留在身后。我相信你也不得不放弃过一些很棒的作品。

如果你能保存自己的建筑，并在搬到不同世界时把它们带走，那该多酷？好吧，使用 pickle 和 Python API，你可以做到！

在此任务中，你将开发两个程序，用于在 Minecraft 游戏中保存和加载建筑。一个程序用于存储建筑，另一个用于加载建筑。这两个程序都基于第 10 章（第 225 页）的 duplicateArea.py。

### 第一部分：保存建筑

第一个程序将把建筑保存到文件中。清单 11-3 包含复制建筑的代码。将清单复制到 IDLE 中的一个文件，并将其保存为 files 文件夹中的 saveStructure.py。

saveStructure.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import pickle

def sortPair(val1, val2):
    if val1 > val2:
        return val2, val1
    else:
        return val1, val2

def copyStructure(x1, y1, z1, x2, y2, z2):
    x1, x2 = sortPair(x1, x2)
    y1, y2 = sortPair(y1, y2)
    z1, z2 = sortPair(z1, z2)

    width = x2 - x1
    height = y2 - y1
    length = z2 - z1

    structure = []

    print("Please wait..." )

    # Copy the structure
    for row in range(height):
        structure.append([])
        for column in range(width):
            structure[row].append([])
    for depth in range(length):
        block = mc.getBlock(x1 + column, y1 + row, z1 + depth)
        structure[row][column].append(block)

    return structure
```

```
### Get the position of the first corner
input("Move to the first position and press ENTER in this window")
pos1 = mc.player.getTilePos()

x1 = pos1.x
y1 = pos1.y
z1 = pos1.z

### Get the position of the second corner
input("Move to the opposite corner and press ENTER in this window")
pos2 = mc.player.getTilePos()

x2 = pos2.x
y2 = pos2.y
z2 = pos2.z

structure = copyStructure(x1, y1, z1, x2, y2, z2)

### Store the structure in a file
```

清单 11-3：将建筑存储到文件中的不完整代码

copyStructure() 函数将游戏中的一个区域复制到一组三维列表中①。它接受两组坐标作为参数。与 duplicateArea.py 相比，我在 copyStructure() 函数中做了一点小改动。我使用了 getBlockWithData() 函数而不是 getBlock() 函数②。getBlockWithData() 函数不仅获取某个坐标处方块的 ID，还会获取方块的状态。这对于楼梯等方块很有用，因为楼梯的方向存储在方块状态中。当复制结构时，楼梯和其他朝向特定方向的方块将以正确的方向建造。

我加入了一些巧妙的代码，让你可以使用玩家的位置来设置要复制的建筑的坐标。运行程序时，它会要求你移动到结构的第一个角，然后在 Python shell 中按 ENTER ③。程序使用玩家的位置来获取建筑的第一组坐标。接下来，它要求你移动到结构的对角并做同样的操作④。这样一来，你只需站在想要开始复制建筑的位置，而无需编写坐标或将它们硬编码到程序中。

这些坐标变量的值在⑤被传递给函数 copyStructure()。返回值存储在名为 structure 的变量中。

要收集代码，你需要使用 pickle 打开一个新文件。将新文件命名为“pickleFile”。然后编写代码将建筑存储到文件中。方法是使用 pickle 模块将 structure 变量的值写入文件⑥。

图 11-3 显示了我在 Minecraft 世界中建造的一座塔。

![](img/2b5b059d88b6dd261650731fcdce517a_266_0.png)

图 11-3：我想要复制的塔

使用 saveStructure.py 复制塔时，我移动到一个角并在 IDLE 中按 ENTER（图 11-4）。

![](img/2b5b059d88b6dd261650731fcdce517a_266_1.png)

图 11-4：站在塔的一个角旁边

然后我飞到塔的对角，并在 IDLE 中第二次按 ENTER（图 11-5）。

![](img/2b5b059d88b6dd261650731fcdce517a_267_0.png)

图 11-5：飞到塔的对角

按照相同的步骤使用 saveStructure.py 保存你自己的一个建筑。接下来，我们将完成过程的另一半，将保存的建筑加载到游戏中。

### 第二部分：加载建筑

第二个程序需要从文件（由 saveStructure.py 创建的名为 pickleFile.py 的文件）中将建筑加载到游戏中。清单 11-4 包含来自 duplicateArea.py 程序（第 225 页）的代码，用于放置存储在列表中的建筑。将清单复制到 IDLE 中的一个文件，并将其保存为 files 文件夹中的 loadStructure.py。

loadStructure.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import pickle

def buildStructure(x, y, z, structure):
    xStart = x
    zStart = z
    for row in structure:
        for column in row:
            for block in column:
                mc.setBlock(x, y, z, block.id, block.data)
                z += 1
            z = zStart
            y += 1
        x = xStart
```

```
### Open and load the structure file
structure =
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
buildStructure(x, y, z, structure)
```

清单 11-4：完成后，此程序将从文件构建一个建筑。

buildStructure() 函数➊完成了此程序中的大部分工作。它使用四个参数在游戏中构建结构：x、y 和 z 坐标以及存储在三维列表中的结构。

导入 pickle 模块，以便将结构加载到程序中，然后在➋将其存储在 structure 变量中。使用 open() 函数，打开你保存结构的 pickleFile 文件。然后使用 pickle 的 load() 函数将其加载到 structure 变量中。加载结构后，使用 pickle 的 close() 函数关闭 pickleFile。

清单 11-4 中还包含一些代码，用于获取玩家的位置，以在➌作为结构的起始位置。

加载结构并设置坐标后，将结构连同一个位置在➍传递给 buildStructure() 函数，它将构建保存的结构。

图 11-6 展示了程序的实际运行情况。我之前保存的建筑已被加载到游戏中，并在新位置重建。亲自试试吧——现在你有能力随身携带你的作品，无论走到哪里！

![](img/2b5b059d88b6dd261650731fcdce517a_268_0.png)

图 11-6：看，这是我塔的复制品！

但是，如果你创建了一个整个村庄并想把它带走怎么办？你可以使用 pickle 将每个建筑保存在单独的文件中，但这不太方便。pickle 模块非常适合保存单个建筑，但不太适合保存一堆建筑。这时就该轮到 shelf 模块出场了。让我们接下来看看。





## 使用 SHELVE 模块存储大量数据

pickle 模块一次只能存储一段数据。在某些程序中，你可能想存储多个变量；如果使用 pickle 模块，你需要创建多个文件，这可能难以管理。

Python 的 shelve 模块解决了这个问题。它可以在单个文件中存储多个数据项。它的工作方式类似于字典，每个数据值都有一个键，你可以使用该键来存储和检索数据。可以把 shelve 想象成一个架子：架子上的每个隔间存储不同的数据值。

### 使用 SHELVE 打开文件

导入 shelve 模块后，你将使用其 open() 函数打开文件。如果文件不存在，将创建一个新文件。

以下代码打开 locationsFile.db 文件，并将其存储在 shelfFile 变量中：

```
import shelve
shelfFile = shelve.open("locationsFile.db")
```

open() 函数只接受一个参数，即文件名。使用 shelve 模块时，无需指定文件权限，因为它会自动授予读写权限。

使用 shelve 模块命名文件时，必须在文件名末尾包含 .db 扩展名。你可以看到我的 locationsFile.db 文件末尾有 .db。

### 使用 SHELVE 添加、修改和访问项目

shelve 模块的工作方式类似于字典。要向文件添加数据，你可以使用带有键名的方括号来存储值。例如，假设一名名为 Beatrice 的特工正在潜艇上，我们想将 Beatrice 的位置存储在 shelfFile 字典中：

```
import shelve
shelfFile = shelve.open("locationsFile.db")
shelfFile['Beatrice'] = 'Submarine'
shelfFile.close()
```

首先我们打开文件。接下来，我们给 shelfFile 字典一个键 'Beatrice' 和值 'Submarine'。这一行在 shelfFile 字典中创建一个新项，键为 'Beatrice'，值为 'Submarine'。

然后我们使用 close() 函数将新数据添加到文件并安全关闭文件。

如果键已存在于 shelf 文件中，此代码会将旧值更新为新值。假设 Beatrice 完成任务并返回总部。你可以这样更新 Beatrice 的位置：

```
import shelve
shelfFile = shelve.open('locationsFile.db')
shelfFile['Beatrice'] = 'Headquarters'
shelfFile.close()
```

现在 Beatrice 键对应的值是 'Headquarters'。

从 shelve 访问值的工作方式也类似于字典。你使用键来访问特定值。例如，要打印 Beatrice 的位置，我们将使用以下代码：

```
import shelve
shelfFile = shelve.open('locationsFile.db')
print(shelfFile['Beatrice'])
```

这将输出 Beatrice 的位置，Headquarters。

与标准字典一样，shelve 模块可以存储任何数据类型，包括浮点数、字符串、布尔值、多维列表、其他字典等等。事实上，在下一个任务中，你将存储和访问多维列表以保存和加载多个结构！

## 任务 #66：保存结构集合

本任务中的程序将使用单个文件存储和加载所有已保存的结构。本任务再次分为两个程序：一个用于保存，另一个用于加载。

你需要将任务 #65 中的程序转换为使用 shelve 模块而不是 pickle 模块。你还将添加代码以获取用户输入，以便用户可以为他们的建筑命名。打开 saveStructure.py 和 loadStructure.py 文件，并将它们另存为 saveCollection.py 和 loadCollection.py。

与我们在上一个任务中所做的一样，让我们分两部分对这些程序进行更改。

### 第一部分：将结构保存到集合中

原始 saveStructure.py 文件的一部分在此处包含并添加了注释，以帮助识别你将进行更改的位置。以下是 saveCollection.py 的第一行和最后几行：

```
saveCollection.py
import pickle
--snip--
### Name the structure
structureName = input("What do you want to call the structure?")
```

```
### Store the structure in a file
pickleFile = open("pickleFile", "wb")
pickleFile.dump(structure)
```

文件中添加了一行额外的代码，以在使用 pickle 保存时询问你想将结构命名为什么 2。例如，我的程序版本会询问“What do you want to call the structure?”，我可以回答“House”或“Cake forest”之类的内容。确保为每个新结构使用不同的名称；如果新结构与另一个结构同名，旧结构将被新结构覆盖。

要将此程序更改为使用 shelve 模块而不是 pickle，你需要做两处更改。首先，将模块导入从 pickle 更改为 shelve 3。其次，将代码的最后几行更改为使用 shelve 而不是 pickle。打开一个名为 structuresFile.db 的文件，并使用 shelve.open() 函数将其存储在名为 shelfFile 的变量中 4。然后将 structure 变量存储在 shelf 字典中，使用 structureName 变量作为字典键的名称 5。它应该类似于这样：shelfFile[structureName] = structure。最后，在最后一行使用 close() 关闭 shelfFile。

### 第二部分：从集合中加载结构

现在你需要更改 loadCollection.py 文件。我删除了文件中间部分以节省空间，并使你需要更改的部分更容易看到：

```
import pickle
--snip--
structure = pickle.load("pickleFile")
structureName = input("Enter the structure's name")
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
buildStructure(x, y, z, structureDictionary[structureName])
```

我向代码中添加了一行额外的代码，用于询问你想构建的结构的名称 6。此外，我在最后一行添了一段代码，用于从 shelf 字典中获取结构并将其传递给 buildStructure() 函数。

你需要对这个程序做几处更改。首先，与 saveCollection.py 一样，将 import 从 pickle 更改为 shelve 7。其次，使用 shelve.open() 加载你在 saveCollection.py 中创建的 shelfFile 8。将 shelf.open() 函数返回的数据存储在变量 structureDictionary 中。代码应该类似于以下内容：structureDictionary = shelve.open('structuresFile.db')。

结构的所有数据（包括名称和方块）都存储在 structuresFile.db 文件中，这意味着在运行之前你不需要对 loadCollection.py 进行任何更改。你只需要在运行程序时输入你想要使用的结构名称即可。

让我们看看程序的实际运行情况，使用我 Minecraft 世界中的一个结构。首先，我使用 saveCollection.py 复制结构，方法是飞到结构的一个角并按下 ENTER（图 11-7）。

![](img/2b5b059d88b6dd261650731fcdce517a_272_0.png)

图 11-7 我移动到想要保存的结构的一个角。

接下来，我飞到结构的对角并再次按下 ENTER（图 11-8）。

![](img/2b5b059d88b6dd261650731fcdce517a_272_1.png)

图 11-8 我移动到对角。

然后程序提示我为我的结构输入一个名称。图 11-9 显示我将我的结构命名为 "cake tree"。

![](img/2b5b059d88b6dd261650731fcdce517a_273_0.png)

图 11-9：我输入想要保存结构的名称。

最后，我运行 loadCollection.py，飞到我想要建造结构副本的位置，并输入我想要建造的结构名称（图 11-10）。程序开始在我面前建造，就像魔法一样！

![](img/2b5b059d88b6dd261650731fcdce517a_273_1.png)

图 11-10：现在当我想要创建副本时，我只需输入结构名称，它就会建造。

你可以重复此过程，复制任意数量的建筑或结构；例如，我在图 11-11 中复制了一间小屋。在你复制一次结构后，只需运行 loadCollection.py 并输入结构名称，就可以随时加载它！





![](img/2b5b059d88b6dd261650731fcdce517a_274_0.png)

图 11-11：你可以使用该程序保存多个结构。这里我复制了一座小屋。

## 使用 PIP 安装新模块

除了 pickle 和 shelf，你还可以导入成千上万的其他模块用于 Python 程序。由于可用模块众多，正确安装它们非常重要。为了简化模块安装，Python 提供了一个名为 pip 的包管理器。包管理器是一种带有数据库的软件，数据库中包含可安装到你计算机上的其他软件。它还包含一些功能，使安装、升级和卸载其他软件变得简单直接。

pip 包管理器可以在 Python 中安装、升级和删除包。它还拥有一大批可在 Python 中使用的模块集合。本节将向你展示如何使用 pip 安装包，并展示 Flask 模块，你可以使用它来构建网站！

如果你使用的是最新版本的 Python 3，pip 是预安装的。如果你使用的是较早版本的 Python，pip 可能未预安装。获取 pip 最简单的方法是安装最新版本的 Python。（有关 Windows 的说明见第 3 页“安装 Python”，有关 Mac 的说明见第 13 页。）

让我们来看看如何使用 pip。根据你使用的操作系统，可以用几种方式使用 pip。请务必遵循与你的计算机相匹配的说明！

## 在 WINDOWS 上使用 PIP

在 Windows 上使用 pip 时，你需要打开 Windows 命令提示符。命令提示符类似于 Python shell。它允许你在一行上输入单个命令，按下 ENTER 键后命令即会运行。

要打开命令提示符，请按 Windows 键或打开“开始”菜单并搜索 cmd。打开程序后，你会看到一个黑色窗口（图 11-12）。

![](img/2b5b059d88b6dd261650731fcdce517a_275_0.png)

图 11-12：Windows 命令提示符

要在命令提示符中使用 pip，请输入 pip 后跟你希望它执行的操作。例如，让我们安装 Python 模块 Flask，你可以使用它在 Python 中制作网站。在命令提示符中输入以下命令：

```
> pip install Flask
```

在 Python 包索引网站 http://pypi.python.org/ 上，你可以找到许多其他可安装的 Python 模块。

## 在 MAC 或 RASPBERRY PI 上使用 PIP

如果你在 Mac 或 Raspberry Pi 上使用 pip，则需要在命令开头加上 sudo 才能使其工作。例如，输入这一行：

```
$ sudo pip install Flask
```

如果出现错误，请翻到第 1 章以再次检查 Mac 或 Raspberry Pi 的安装说明。

在 Python 包索引网站 http://pypi.python.org/ 上，你可以找到许多其他可安装的 Python 模块。

## 使用 PIP 中的模块：FLASK

Flask 是一个可用于开发网站的 Python 模块。在本节中，你将学习如何设置一个基本的 Flask 网站，然后将网站与 Minecraft 集成，以便你可以在网站上显示玩家的位置！使用 Flask，只需几行代码即可创建和管理网站。你只需像平时一样编写 Python 代码，并添加一些与 Flask 相关的额外信息。接下来，运行你的代码，它会创建一个你的计算机可以访问的网站。然后你可以在网络浏览器中查看该网站。

清单 11-5 创建了一个基本的 Flask 网站，其中包含关于我的最重要信息：我的名字。

```
from flask import Flask
app = Flask(__name__)

@app.route("/")
def showName():
    return "Craig Richardson"

app.run()
```

### 清单 11-5：使用 Flask 创建网站的 Python 程序

要使用 Flask，你首先需要使用 Flask() 函数创建 Flask 1。__name__ 参数告诉 Flask，你的 Flask 项目包含在这个文件中，不需要到其他地方查找程序的其他部分。请注意 __name__ 参数开头和结尾是两个下划线，而不是一个。

@app.route() 标签使用装饰器。装饰器为 Python 提供关于你的函数的附加信息。例如，在这个程序中，@app.route() 装饰器告诉 Flask 函数将用于网站的哪个部分。在这种情况下，“/”告诉 Flask showName() 函数将用于主页 2。函数中的 return 语句告诉 Flask 页面上将显示什么。在这个示例中，它返回我的名字，因此我的名字将显示在页面上 3。程序的最后一行告诉 Python 在运行此文件时启动 Flask 4。

将此文件保存为 files 文件夹中的 namePage.py。添加你自己的文本来制作自己的网站。

要运行网站，请在 IDE 中单击 Run > Run Module。程序运行并生成一个你可以在网络浏览器中打开的网站文件。要找到网站的位置，你需要阅读程序在开始运行时输出的代码行。当我运行程序时，输出如下：

```
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

从这一行，我可以知道，在网络浏览器中输入 http://127.0.0.1:5000/ 将带我进入我刚刚启动的 Flask 网站。现在当我打开网络浏览器并访问此网站时，我可以看到我的名字显示在页面上（图 11-13）。

> 你在这个程序中创建的网站目前仅在你的计算机上可用。只有你可以访问这个网站——互联网上没有其他人可以查看它。

![](img/2b5b059d88b6dd261650731fcdce517a_277_0.png)

图 11-13：看我的网站！你可以将这里显示的内容更改为任何你想要的内容。你会在你的网站上写什么？

要停止程序，请进入 IDLE 并按 CTRL-C 或单击 Shell ▶ Restart Shell。

> 本章仅对 Flask 进行了非常基本的介绍。Flask 非常值得学习，因为它允许你使用 Python 快速构建交互式网站。如果你想了解更多有关 Flask 的信息，请查看 Flask 网站上的此教程 http://flask.pocoo.org/docs/0.10/tutorial/。

## 任务 #67：位置网站

Python 的最佳特性之一是可以轻松地将不同模块的功能集成到单个程序中。你在本书中一直在使用 Minecraft Python API 模块，并且刚刚了解了 Flask 模块。只需几个步骤，你就可以将两者集成。

在这个任务中，你将结合 Minecraft Python API 和 Flask，在网页上显示玩家的位置。

在 IDLE 中创建一个新文件，并将其保存为 files 文件夹中的 positionPage.py。

你需要从 Minecraft 获取玩家的位置，并使用 Flask @app.route("") 标签中的一个函数将其显示在网页上。你可以基于清单 11-5 中的示例编写代码。使代码以“x 10, y 110, z 12”的格式显示位置。

运行程序并查看你的网页。很酷，对吧？使用 Flask，你可以创建包含各种信息的网页。你甚至可以将这些页面上传到互联网与朋友分享！

## 你学到了什么

在本章中，你了解了如何在 Python 中使用文件。你学习了如何使用 Python 的标准库读取和写入文件，从而在创建自己的程序时对文件进行控制。你还学习了如何使用模块，模块扩展了 Python 的功能以及你在 Python 中可以做的事情。

你探索了 pickle 模块、shelf 模块和 pip 包管理器。pickle 和 shelf 模块用于不同的目的。pickle 模块保存单个变量的值，尤其是当它包含多维列表或字典时，使用标准库存储和打开会很困难。shelf 模块具有与 pickle 模块相同的优势，但它给你更多灵活性，可以一次在类似字典的结构中存储多个值。通过 pip，你学习了如何安装新模块。你还了解了 Flask 模块，这是一种使用 Python 快速构建网站的灵活方式。

有了这些知识，你完成了四个任务。第一个任务允许你创建待办事项列表，你可以在 Minecraft 游戏中显示它以提醒自己正在做什么。第二个任务使保存建筑并将其加载到当前世界和其他世界中成为可能。第三个任务修改了第二个任务，以便你可以将所有建筑存储在单个文件中，而不是为每个建筑存储一个文件。最后一个任务向你展示了如何使用 Flask 模块创建一个显示玩家当前位置的网页。

你迄今为止做得很棒！下一章是最后一章。你将学习类和面向对象编程，这是一种流行的编程风格，允许你重用代码。




# 12 面向对象编程：让你的代码更有“类”

![](img/2b5b059d88b6dd261650731fcdce517a_279_0.png)

可重用性是编程中非常重要的一个方面。它可以节省时间和精力。你在循环和函数中已经见过这一点，现在你将学习面向对象编程。

面向对象编程是一种将函数和变量组合在一起以创建类的编程方法。每个类都可以用来创建与该类共享相同变量和函数的对象。你可以从同一个类创建许多对象，从而使该类的变量和函数可重用。

当函数是类的一部分时，它被称为方法；当变量是类的一部分时，它被称为属性。

在本章中，你将学习面向对象编程，并使用类来重用代码。掌握面向对象编程和类会让构建程序变得轻而易举，你甚至可以使用面向对象编程来制作游戏。在本章的任务中，你将使用类来制作一些基本程序。你将从创建一个简单的建筑开始，但很快你就会建造一个整个城镇。

## 面向对象基础

面向对象编程非常流行，你可以用它来创建各种酷炫的软件，但它可能是一个难以理解的概念。让我们把它与更熟悉的东西联系起来：你自己。

你是一个人。你拥有一些方法：你可以吃、呼吸、睡觉、数到 10，以及做很多其他事情。你也拥有一些属性：姓名、年龄、身高、鞋码等等。

你的朋友 Mary 拥有和你相同的方法：她也可以吃、呼吸、睡觉、数到 10，以及做很多其他事情。她也拥有相同的属性（姓名、年龄等），尽管它们包含不同的值。

事实上，每个人都有这些方法和属性。你可以将人描述为一个类。你和 Mary 都是人，所以可以说你们都是 Person 类中的对象。

在面向对象编程中，对象被称为类的实例。所有对象都共享类的方法和属性，但每个对象的属性值可以不同。

让我们进入 Python 并创建一个类。

## 创建类

你将先创建一个类，然后从该类创建所有对象。要创建一个类，你需要使用 class 关键字、你想为类命名的名称，以及括号中的对象类（我将在“继承类”一节中解释对象类，第 274 页）：

```
class ClassName(object):
    def __init__(self):
        # Body of init
```

将类名大写是一种良好的做法。这样更容易区分类和函数，函数应以小写字母开头。

创建新类时，需要包含 __init__() 方法，并将 self 作为参数传入。self 参数是类中每个方法所必需的。它引用该方法所属的类。__init__() 方法告诉 Python 当你在程序中首次使用类时，你希望类做什么。这称为初始化类，__init__() 正是此词的缩写。

例如，让我们创建一个名为 Cat 的类，然后制作一些猫对象。Cat 类将为每只猫存储两个属性：它们的名字和以千克为单位的体重。每个猫对象都会有自己的名字和体重值。在 IDLE 的文本编辑器中打开一个新文件，并将其保存为名为 classes 的新文件夹中的 catClass.py。输入以下代码以创建一个名为 cat 的类：

```
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight
```

## 创建对象

使用新创建的类，让我们创建一些猫对象，也就是 Cat 类的实例。

初始化对象类似于创建变量。要初始化对象，你需要输入对象名称、等号 (=) 和类名。你将参数传递给括号中的类，就像函数调用一样。

例如，让我们领养一只猫并给它命名为 Fluff。使用 Cat 类，我们可以通过在 catClass.py 的最后一行添加以下代码来创建一个名为 fluff 的猫对象（注意它没有缩进）：

```
catClass.py

class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

fluff = Cat("Fluff", 4.5)
```

创建对象时，你提供的参数数量取决于其 __init__() 函数中的参数。这里我们包含两个参数，一个用于名称 ("Fluff")，一个用于体重 (4.5)。创建对象时不需要包含 self 参数，因为 Python 会自动添加 self 参数。

创建对象也称为调用构造函数。__init__() 方法通常被称为构造函数，因为它在被调用时构建一个类。__init__() 方法是一种特殊的方法，因为你不按名称引用它。相反，当你使用类名创建对象时，它会运行。例如，这里的代码 fluff = Cat("Fluff", 4.5) 调用 __init__() 方法，该方法构建一个名为 fluff 的 Cat 对象。

接下来，你将学习如何访问 fluff 对象的属性。

## 访问属性

你可以访问对象的属性以获取有关该对象的更多信息。例如，在 catClass.py 的 fluff 对象之后添加以下代码，以打印 fluff 对象的 weight 属性：

```
catClass.py

print(fluff.weight)
```

运行程序时打印的值应该是 4.5，因为创建对象时你将 weight 属性设置为了这个值。

请注意，我们在对象名称 fluff 和 weight 属性之间使用点号表示法。点号表示你想要使用属于特定对象的属性。在这种情况下，weight 属性的值属于 fluff 对象。每当你获取或设置对象属性的值时，都会使用点号表示法。

你可以像更改任何其他变量一样更改属性的值——使用等号 (=)。例如，让我们将 Fluff 的体重改为 5，因为他在冬季假期期间长胖了。我们通过将 fluff 对象中的 weight 属性更改为 5 来做到这一点：

```
catClass.py
fluff.weight = 5
```

现在，每当你访问 fluff 对象上的 weight 属性时，它都将是 5。

利用你现在关于创建类及其实例的知识，让我们在 Minecraft 中制作一些酷炫的东西。

## 任务 #68：位置对象 AS

在本书中，你已将房屋、城堡或宫殿等位置存储在你的 Minecraft 世界中。你已使用变量、列表、元组和字典以多种方式来做到这一点。

你也可以使用面向对象编程来创建和存储相关信息，例如位置。例如，你可以使用对象来存储许多不同位置的坐标。

每个位置都有 x、y 和 z 坐标，但每个位置的值都不同。通过创建位置类，你可以存储和访问不同位置的坐标。这将帮助你跟踪在 Minecraft 中构建的所有精彩事物。你将能够轻松访问所有 Minecraft 创作的坐标，以便可以瞬间将玩家传送到那里！

清单 12-1 包含 Location 类的开头部分。代码完成后，可以用于在单个对象中存储位置的坐标。将代码复制到 classes 文件夹中的一个名为 locationClass.py 的新文件中。

```
locationClass.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

class Location(object):
    def __init__(self, x, y, z):
        self.x = x
        # Add the y and z attributes here

bedroom = Location(64, 52, -8)
mc.player.setTilePos(bedroom.x, bedroom.y, bedroom.z)
```




要开始这个类，我包含了 class 关键字并将类命名为 Location。在 ① 处是初始化名为 bedroom 的对象的代码，它将存储我 Minecraft 家中卧室的位置。setTilePos() 方法将玩家的位置设置为卧室的位置——即卧室对象的 x、y 和 z 属性。但是，程序不完整。你需要完成类的 __init__() 方法，并将 y 和 z 属性设置为传递给 __init__() 方法的参数的值。我在 ② 处设置了 x 属性的值，但你的任务是为 y 和 z 属性做同样的事情。别忘了在 ① 处使用你自己卧室的位置！

![](img/2b5b059d88b6dd261650731fcdce517a_283_0.png)

图 12-1：程序已将玩家传送到我的卧室。

## 奖励目标：家，甜蜜的家

你想传送到房子里的哪些其他房间？使用 Location 类创建更多对象，以时尚的方式在房子里穿梭！

## 理解方法

类可以包含方法，即与类关联的函数。编写类方法可以让你创建该类所有实例都可以使用的函数。这是一种节省时间和重用代码的好方法，因为你只需编写一个方法。

要创建方法，你在类的主体中使用 def 关键字编写一个函数。你在之前的章节中已经使用过 def 关键字来创建函数。方法也是使用 def 关键字创建的，但它们缩进在所属类下面。例如，让我们更新 catClass.py 中的 Cat 类。我们希望猫能够吃东西，所以让我们向 Cat 类添加一个名为 eat() 的方法。跟着操作，输入代码并对 catClass.py 进行更改：

```
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def eat(self, food):
        self.weight = self.weight + 0.05
        print(self.name + " is eating " + food)
```

请注意，方法定义和方法体缩进了额外的四个空格，以便 Python 知道它们属于该类。

与函数一样，方法可以接受参数。这里 eat() 方法接受一个名为 food 的参数，用于说明猫在吃什么。eat() 方法将猫的 weight 属性增加 0.05，然后打印一条消息，说明猫正在吃这种食物。

创建对象后，你可以调用其类的任何方法。例如，你可以使用 fluff 对象调用 eat() 方法。将此代码添加到 catClass.py 的末尾：

```
fluff = Cat("Fluff", 4.5)
fluff.eat("tuna")
```

这里我们看到了之前的代码，其中我们创建了一个名为 fluff 的对象，它属于 Cat 类。然后我们调用 eat() 方法并给它传递参数 "tuna"。当你运行程序时，输出将如下所示：

```
Fluff is eating tuna
```

现在 Fluff 正愉快地吃金枪鱼。请记住，eat() 方法还会增加 weight 属性。在调用 eat() 方法后，添加代码以打印 Fluff 的体重。

你还可以通过在一个方法中调用另一个方法来从类内部调用方法。让我们在 Cat 类内部创建另一个名为 eatAndSleep() 的方法。eatAndSleep() 方法调用 eat() 方法，然后打印猫正在睡觉。将此代码添加到 catClass.py 中，就在 eat() 方法之后（确保按所示缩进新方法，以便 Python 知道它是类的一部分）：

```
def eatAndSleep(self, food):
    self.eat(food)
    print(self.name + " is now sleeping...")
```

要从所属类内部调用方法，你在方法名称开头添加 self.。这里使用 self.eat() 调用 eat() 方法。请注意，这与在类外部调用方法不同。在类外部调用时，你只需输入对象名称和要调用的方法。例如，以下代码在 Fluff 对象上调用新的 eatAndSleep() 方法。将其添加到你的 catClass.py 文件中。这应该是你程序中的最后一行代码：

```
fluff.eatAndSleep("tuna")
```

运行程序时，你应该得到以下输出：

```
Fluff is eating tuna
Fluff is now sleeping...
```

以下是完整的程序，以便你可以看到所有部分的位置：

```
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def eat(self, food):
        self.weight = self.weight + 0.05
        print(self.name + " is eating " + food)

    def eatAndSleep(self, food):
        self.eat(food)
        print(self.name + " is now sleeping...")

fluff = Cat("Fluff", 4.5)
print(fluff.weight)
fluff.eat("tuna")
fluff.eatAndSleep("tuna")
```

让我们将你学到的新技能带入 Minecraft 的世界！

## 任务 #69：鬼屋

使用 Python 和 Minecraft 进行编程的最好之处在于，你可以从一个荒谬的想法开始并将其发扬光大。你的想法可能起初很小，但只需几行代码，你就可以非常快速地构建一个有趣的程序。

在游戏中建造一座鬼屋，30 秒后又消失，难道不有趣吗？如果你愿意，房子随后可以在别处重新出现，然后再次消失。

以下是鬼屋程序的第一个版本。将清单 12-2 保存为 classes 文件夹中名为 ghostHouse.py 的文件。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

class Building(object):
    def __init__(self, x, y, z, width, height, depth):
        self.x = x
        self.y = y
        self.z = z
        self.width = width
        self.height = height
        self.depth = depth

    def build(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 4)
        mc.setBlocks(self.x + 1, self.y + 1, self.z + 1,
                     self.x + self.width - 1, self.y + self.height - 1,
                     self.z + self.depth - 1, 0)
        # Call the buildDoors() and buildWindows() methods here

    def clear(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 0)
        # Remove the doors and windows here

    pos = mc.player.getTilePos()
    x = pos.x
    y = pos.y
    z = pos.z

ghostHouse = Building(x, y, z, 10, 6, 8)
ghosthouse.build()
time.sleep(30)

ghosthouse.clear()
ghosthouse.x = 8
```

### 清单 12-2 Building 类创建一个建筑。

清单 12-2 使用一个名为 Building ① 的类，带有 __init__() 方法来设置房子的位置和大小。它创建一个名为 ghosthouse ② 的 Building 对象。建筑物出现，然后在 30 秒后使用 build() ③ 和 clear() ④ 方法神秘地消失。唯一的问题是，它看起来不像一座房子。现在它看起来像一个由圆石制成的大型空壳。

你需要让鬼屋看起来更像一座房子，而不是一个空壳，因为鬼壳不如鬼屋吓人。为了让建筑物看起来更像房子，你的任务是添加一个在房子前面建造门的方法和一个添加窗户的第二个方法。从 build() 方法内部调用这两个方法，以便它们同时构建 ⑤。

添加建造门和窗户的方法后，你需要更新 clear() 方法以删除它们🔲，否则，当房子消失时，它们会被留下。

添加额外方法后，通过更改 ghosthouse 对象的 x、y 和 z 属性并添加更多对 build() 和 clear() 方法的调用，将建筑物移动到新位置。我已经为你开始了此操作，更改了房子的 x 位置🔲

运行程序时，鬼屋应该突然出现，然后在 30 秒后消失，只在别处重新出现。真吓人！

图 12-2 显示了我的鬼屋。

![](img/2b5b059d88b6dd261650731fcdce517a_287_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_287_1.png)

图 12-2：鬼屋出现，然后消失。





## 奖励目标：房屋改造

目前，鬼屋非常基础。使用你在本书中学到的出色 Python 技能，向 build() 函数添加任何你想要的内容来自定义你的房子。

## 使用方法返回值

与函数一样，方法也可以使用 return 关键字返回值或对象的属性。例如，假设我们想将猫 Fluff 的体重从千克转换为克。1 千克等于 1000 克，因此要进行转换，你需要将 weight 属性乘以 1000 并返回它。将以下 getWeightInGrams() 方法添加到 catClass.py 中的 Cat 类：

```python
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def getWeightInGrams(self):
        return self.weight * 1000
```

要输出方法返回的值，你需要创建一个对象并调用该方法。在以下代码中，使用了 fluff 对象，并在 print() 函数内部调用该方法来获取猫的体重（克）：

```python
fluff = Cat("Fluff", 4.5)
print(fluff.getWeightInGrams())
```

现在当你运行文件时，它将输出以下内容：

4500

在下一个任务中，我们将扩展鬼屋程序，添加一个返回建筑物信息的方法。

## 任务 #70：鬼城堡

我在我的 Minecraft 世界中为建造的不同地方想了各种各样的名字：海滩房屋、植物农场、动物农场、储藏室、宫殿、水下宫殿、水下宫殿，还有更多。问题是这些名字只存在于我的脑海中！使用类，你可以为所建造的事物创建位置和大小等属性，就像你在任务 #69（第 263 页）中看到的那样。你还可以包含名称！

让我们给鬼屋命名，并让 Python 为我们记住它。我们将更新来自任务 #69 的 Building 类，添加一个返回建筑物名称的额外方法。将清单 12-3 复制到 classes 文件夹中的一个名为 ghostCastle.py 的新文件中。

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### import time

class NamedBuilding(object):
    def __init__(self, x, y, z, width, height, depth, name):
        self.x = x
        self.y = y
        self.z = z

        self.width = width
        self.height = height
        self.depth = depth

        self.name = name

    def build(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 4)
        mc.setBlocks(self.x + 1, self.y + 1, self.z + 1,
                     self.x + self.width - 1, self.y + self.height - 1,
                     self.z + self.depth - 1, 0)

    def clear(self):
        mc.setBlocks(self.x, self.y, self.z,
                     self.x + self.width, self.y + self.height,
                     self.z + self.depth, 0)

    def getInfo(self):
        # Add the body of the getInfo() method here

        pos = mc.player.getTilePos()
        x = pos.x
        y = pos.y
        z = pos.z
        ghostCastle = NamedBuilding(x, y, z, 10, 16, 16, "Ghost Castle")
        ghostCastle.build()
        mc.postToChat(ghostCastle.getInfo())

time.sleep(30)
ghostCastle.clear()
```

清单 12-3：NamedBuilding 类与 Building 类非常相似，只是它有一个名为 name 的额外属性和一个返回建筑物描述的额外方法。

首先，我将类名更改为 NamedBuilding，以免与之前任务中的 Building 类混淆 ①。我向构造函数添加了一个名为 name 的额外参数和属性 ②。该参数允许你为建筑物命名，构造函数将名称分配给 name 属性 ③。

你的任务是向新类 NamedBuilding 添加一个名为 getInfo() 的方法，该方法返回建筑物的名称和位置。我已在 ④ 处为你添加了 getInfo() 方法的开头部分。你只需添加方法体即可。在 ⑤ 处对 ghostCastle 对象调用 getInfo() 方法，以便将方法返回的字符串输出到 Minecraft 聊天中。例如，如果鬼城堡位于 x = -310, y = 64, z = 1081，则 getInfo() 方法应返回字符串 "ghost Castle's location is at -310, 64, 1081"。

图 12-3 展示了我的可运行程序。虽然鬼城堡更高，但它看起来像任务 #69 中的房子。这是因为两者的 build() 方法相同，但请随意修改你的代码版本，使你的建筑看起来更像城堡。

![](img/2b5b059d88b6dd261650731fcdce517a_290_0.png)

图 12-3：显示了鬼城堡的描述。

## 奖励目标：热烈欢迎

如果你走进任何建筑物时，其名称能在聊天中自动显示，那该多酷啊？嗯，这是可能的，但有点挑战性。如果你想尝试，可以使用任务 #32（第 120 页）中的 showerpy 程序作为起点。该文件应该在你的 iStatements 文件夹中。你可以使用该程序来检测玩家的坐标，如果玩家在建筑物内部，则调用建筑物对象的 getInfo() 方法。

## 创建多个对象

你可以通过使用同一个类构造函数创建不同名称的对象，从同一个类中创建多个对象（请记住，构造函数是 `__init__()` 方法的另一个名称）。例如，假设我们找到了一只名为 Stella 的第二只猫，它现在和 Fluff 是朋友了。打开 `catClass.py`

```python
class Cat(object):
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

fluff = Cat("Fluff", 4.5)
stella = Cat("Stella", 3.9)
```

现在我们有两个猫对象，fluff 和 stella。它们具有相同的属性，name 和 weight，但值不同。

将以下代码添加到 `catClass.py` 中以打印猫的名字：

```python
print(fluff.name)
print(stella.name)
```

当你运行文件时，你将得到以下输出：

```
Fluff
Stella
```

两个猫对象也可以访问相同的方法。两者都可以调用 `eat()` 函数。将此代码添加到 `catClass.py`：

```python
fluff.eat("tuna")
stella.eat("cake")
```

输出将如下所示：

```
Fluff is eating tuna
Stella is eating cake
```

编写类可以让创建大量对象变得非常容易。让我们尝试用 Minecraft 创建多个对象！

## 任务 #71：鬼镇

比一个鬼屋更可怕的是什么？没错，是两个鬼屋。但三个鬼屋会更可怕。三个以上的鬼屋呢？我需要停止思考这个问题，否则今晚我就睡不着了！

在任务 #69（第 263 页）中，你创建了一个构建会消失的房子的类。现在你可以使用同一个类创建多个对象，Python 将记住每个对象的属性和方法。你可以创建任意数量的房子，并可以轻松地让它们出现和消失。

你的任务是创建四个或更多鬼屋对象，并将它们排列成一个村庄。过一段时间后，让它们全部消失并在地图上的其他地方重新出现，就像真正的鬼镇一样。

在 IDLE 中打开 ghostHouse.py——我们将使用它作为基础。当你在 ghostHouse.py 程序中创建房子时，你的代码应该如下所示：

```python
ghostHouse = Building(17, 22, -54, 10, 6, 8)
ghostHouse.build()
time.sleep(30)
ghostHouse.clear()
```

将 ghostHouse.py 另存为名为 ghostVillage.py 的新文件，然后在文件中使用 Building 类创建三个或更多对象来构建村庄。为了帮助你入门，我在清单 12-4 中创建了一个名为 shop 的第二个对象。我还设置了变量 x、y 和 z 来保存玩家的当前位置，我们使用 player.getTilePos() 来查找该位置。这使得在你周围构建村庄变得更加容易。

```python
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
ghostHouse = Building(x, y, z, 10, 6, 8)
shop = Building(x + 12, y, z, 8, 12, 10)
### Create more ghost building objects here
ghostHouse.build()
shop.build()
### Build more ghost building objects here
time.sleep(30)
ghostHouse.clear()
shop.clear()
```

清单 12-4：创建多个鬼屋对象

图 12-4 显示了我的鬼村庄。30 秒后，鬼屋建筑物突然消失。





![](img/2b5b059d88b6dd261650731fcdce517a_293_0.png)

图 12-4：看看幽灵村里的所有幽灵建筑！

## 类属性

有时你可能希望为类中的每个对象实例设置相同值的属性。每次创建对象时都向类传递相同的参数是多余的。相反，你可以在类中创建一个预设属性，该类中的所有对象实例都将共享这些属性。

当多个对象共享相同的属性时，这被称为类属性。例如，我们创建的所有猫对象都归克雷格（我）所有。我可以重新查看 catClass.py 文件中的 Cat 类，创建一个名为 owner 的类属性，并将其设置为 "Craig"。

catClass.py

```python
class Cat(object):
    owner = "Craig"

    def __init__(self, name, weight):
        self.name = name
        self.weight = weight
```

如你所见，类属性在名称前不使用 self。在此示例中，owner 是类属性，而 self.name 是属性。请注意，你在 __init__() 函数之外定义类属性。

类属性的工作方式与对象中的任何其他属性相同。例如，你可以像访问普通属性一样访问类属性的值。在此示例中，要查找 Fluff 的主人，我们可以打印 fluff 对象的 owner 类属性：

catClass.py

```python
fluff = Cat("Fluff", 4.5)
print(fluff.owner)
```

打印的值应该是 "Craig"。如果我们打印 Stella 的主人，值也会相同，因为类属性在该类中的每个对象都是相同的：

```python
stella = Cat("Stella", 3.9)
print(stella.owner)
```

此处打印的值也是 "Craig"。你可以更改单个对象的类属性值。这将更改该对象的属性值，但不会更改类中其他对象的值。例如，Stella 已被我的朋友马修领养，因此我们需要将 Stella 的主人更改为 "Matthew"：

```python
stella.owner = "Matthew"
print(stella.owner)
print(fluff.owner)
```

当打印 stella 的 owner 属性时，它显示 "Matthew"，但 fluff 的主人仍然是 "Craig"。
在对 catClass.py 所做的所有更改之后，最终程序如下所示。它也可在本书资源中找到：https://www.nostarch.com/pythonwithminecraft/。

```python
class Cat(object):
    owner = "Craig"

    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def eat(self, food):
        self.weight = self.weight + 0.05
        print(self.name + " is eating " + food)

    def eatAndSleep(self, food):
        self.eat(food)
        print(self.name + " is now sleeping...")

    def getWeightInGrams(self):
        return self.weight * 1000

fluff = Cat("Fluff", 4.5)
print(fluff.owner)
stella = Cat("Stella", 3.9)
print(stella.owner)

print(fluff.weight)
fluff.eat("tuna")
fluff.eatAndSleep("tuna")

print(fluff.getWeightInGrams())

print(fluff.name)
print(stella.name)
fluff.eat("tuna")
stella.eat("cake")
stella.owner = "Matthew"
print(stella.owner)
print(fluff.owner)
```

现在你已经了解了如何使用对象，让我们看看如何通过继承使它们更加强大。

## 理解继承

当类与其他类共享相同的方法和属性时，就会发生继承。例如，鸭子是一种鸟类。它们与其他鸟类共享相同的方法（飞行、进食等），并且与其他鸟类具有相同的属性（体重、翼展等）。因此，你可以说鸭子从鸟类类继承了它们的属性和方法。图 12-5 在图表中显示了这种关系。

![](img/2b5b059d88b6dd261650731fcdce517a_295_0.png)

图 12-5：企鹅和鸭子都是鸟类。

其他类继承的类称为超类；从超类继承的类称为子类。

继承很有用，因为它允许你在相似对象之间创建细微差别。例如，企鹅也是一种鸟类，但它们可以在水下游泳，不像大多数鸟类那样。要表示企鹅，你需要创建一个从鸟类类继承但具有适应水下游泳能力的子类。这些适应性就是你创建子类的原因：你可以保留主超类的功能，避免重新编写代码，只需在子类中添加所需的方法和属性。

### 继承类

当子类从超类继承时，子类可以使用超类的所有方法和属性。子类还可以添加额外的类和属性，而无需更改原始超类。

让我们用鸟类示例来说明这一点。首先，我们将在 IDLE 中打开一个新文件，将其命名为 `birdClass.py`，然后添加以下代码来创建一个类：

```python
class Bird(object):
    def __init__(self, name, wingspan):
        self.name = name
        self.wingspan = wingspan

    def birdcall(self):
        print("chirp")

    def fly(self):
        print("flap")
```

我们创建了一个名为 Bird 的类，但请注意 Bird 类继承自 object。object 类是所有其他类将在此基础上构建的基类。所有类都继承自 object 类，当没有其他超类可继承时，你会使用它。即使存在多个继承级别，许多类相互继承，object 类始终是最高继承级别上使用的超类。

Bird 类的 `__init__()` 方法接受两个参数来设置两个属性：鸟的名称和其翼展。它有两个方法：`birdcall()` 和 `fly()`。目前，`birdcall()` 方法只打印 "chirp"，而 `fly()` 方法只打印 "flap"。

在同一文件中，使用 Bird 类创建一个名为 `gardenBird` 的对象：

```python
gardenBird = Bird("Geoffrey", 12)
gardenBird.birdcall()
gardenBird.fly()
```

此代码将输出：

```
chirp
flap
```

现在你已经创建了超类，可以创建一个从超类继承但拥有自己方法的子类。你将在下一节中完成此操作。

### 为子类添加新方法

让我们在 birdClass.py 中添加一个名为 Penguin 的企鹅类。因为企鹅可以在水下游泳，所以你可以向 Penguin 类添加一个名为 swim() 的额外方法：

```python
class Penguin(Bird):
    def swim(self):
        print("I'm swimming")
```

当你定义子类并希望它从另一个超类而不是 object 继承时，你将要继承的超类名称放在括号中。请注意，我没有为 Penguin 类创建 __init__() 方法。原因是它从 Bird 类继承，因此它使用 Bird 类的 __init__() 方法。让我们使用该 __init__() 方法，并通过创建一只企鹅来测试 swim() 函数：

```python
sarahThePenguin = Penguin("Sarah", 10)
sarahThePenguin.swim()
```

此代码将输出以下内容：

```
swimming
```

Penguin 类也可以使用 fly() 和 birdcall() 方法，因为它从 Bird 继承了它们。

```python
sarahThePenguin.fly()
sarahThePenguin.birdcall()
```

在此示例中，输出将如下所示：

```
flap
chirp
```

但是，flap 和 chirp 对企鹅来说没有意义，因为企鹅不会飞，它们的鸟鸣声更像呱呱声！我们将在第 278 页的“重写方法和属性”中学习如何重写继承的方法并修复此问题。

但首先，让我们回到 Minecraft，使用继承创建一些新的幽灵建筑。

## 任务 #72：幽灵旅馆

房屋和旅馆都是建筑物：它们都有门、窗户、房间、楼梯和墙壁。旅馆只是带有阳台、许多房间和漂亮入口的花哨房屋。

你如何使用已经为幽灵房屋创建的代码来编程一些幽灵旅馆？建筑物的基本结构是相同的。因此，假设唯一的区别是幽灵旅馆有额外的方法来在房间内创建地毯，并在建筑物边缘添加花朵。这意味着幽灵旅馆类可以继承幽灵房屋类的所有方法。然后，幽灵旅馆类只需要两个额外的方法来处理地毯和花朵。

在 IDLE 中，创建一个新文件，并将其保存为 classes 文件夹中的 ghostHotel.py。将 ghostHouse.py 程序中 Building 类的代码复制并粘贴到该文件中。

创建一个名为 FancyBuilding 的新类，它继承自 Building 类。FancyBuilding 类应该有一个名为 upgrade() 的新方法，该方法在建筑物内部添加地毯，并在墙壁周围添加花朵。清单 12-5 显示了我为 upgrade() 方法编写的代码，但请随意自定义你的旅馆。

ghostHotel.py

```python
### Create a FancyBuilding class here

def upgrade(self):
    # Carpet
    mc.setBlocks(self.x + 1, self.y, self.z + 1,
                 self.x + self.width - 1, self.y, self.z + self.depth - 1,
                 35, 6)

    # Flowers
    mc.setBlocks(self.x - 1, self.y, self.z - 1,
                 self.x - 1, self.y, self.z + self.depth + 1,
                 37)
    mc.setBlocks(self.x - 1, self.y, self.z - 1,
                 self.x + self.width + 1, self.y, self.z - 1,
                 37)
    mc.setBlocks(self.x + self.width + 1, self.y, self.z - 1,
                 self.x + self.width + 1, self.y, self.z + self.depth + 1,
                 37)
    mc.setBlocks(self.x - 1, self.y, self.z + self.depth + 1,
                 self.x + self.width + 1, self.y, self.z + self.depth + 1,
                 37)

    # Create an instance of the FancyBuilding class
    # Call the build() and upgrade() methods
```

### 清单 12-5：FancyBuilding 类的一个方法，用于向建筑物添加地毯和花朵

创建类并添加新方法后，创建 FancyBuilding 类的一个实例并将其命名为 ghostHotel。使用 build() 方法构建幽灵旅馆，然后使用 upgrade() 方法添加额外内容。

图 12-6 显示了我花哨的幽灵旅馆。





![](img/2b5b059d88b6dd261650731fcdce517a_299_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_299_1.png)

图 12-6：看看那些花和那块地毯！

### 附加目标：花哨村庄

在第 71 个任务中，你创建了一个鬼村，其中所有建筑看起来都差不多。在现实城镇中很少看到完全相同的建筑。通过创建几个继承自 Building 类的类来修改鬼村程序。例如，你可以创建一个 Shop 类、一个 Hospital 类和一个 Restaurant 类。然后在创建对象时，你可以使用不同的类来选择要创建哪种类型的建筑。

## 重写方法和属性

子类可以重新定义其超类中的方法和属性。当你想为方法使用相同的名称，但希望它在子类中表现不同时，这很有用。

在第 273 页的“理解继承”中，我们创建了 Bird 类和 Penguin 类。Penguin 类继承自 Bird，因此共享了它的所有方法。但是企鹅不会飞，它们的鸟鸣声更像是呱呱声而不是啁啾声。因此，我们应该修改 fly() 和 birdcall() 方法来反映这一点。打开 birdClass.py 并添加以下代码：

```python
class Penguin(Bird):
    def swim(self):
        print("swimming")

    def birdcall(self):
        print("sort of a quack")

    def fly(self):
        print("Penguins cannot fly :(")
```

我对 Penguin 类做了两处更改。我添加了 birdcall() 方法和 fly() 方法。因为这两个方法的拼写与 Bird 超类中的相同，所以它们将重写超类的方法。

通过将以下代码添加到 birdClass.py 来调用这些方法：

```python
sarahThePenguin.fly()
sarahThePenguin.birdcall()
```

现在运行程序，你将得到以下输出：

```
Penguins cannot fly :(
sort of a quack
```

重写超类中的方法将改变该方法对子类的行为，但不会改变超类。因此企鹅将无法飞行，但其他继承自 Bird 的鸟类仍然能够飞行。

你还可以在子类中重写 __init__() 方法。这意味着在创建子类对象时，它可以具有与超类不同的属性或行为。

例如，让我们在同一文件中创建 Bird 的 Parrot 子类。鹦鹉可以有不同的颜色，因此让我们在 __init__() 方法中包含一个额外的 color 属性参数：

```python
class Parrot(Bird):
    def __init__(self, name, wingspan, color):
        self.name = name
        self.wingspan = wingspan
        self.color = color
```

我为 Parrot 类包含了一个新的 __init__() 方法，与原始 Bird 类相比，它多了一个 color 参数。

现在当我们创建一个新的 Parrot 对象时，可以访问 color 属性。我们还可以访问 birdcall() 和 fly() 方法，因为它们是从 Bird 超类继承的：

```
birdClass.py
freddieTheParrot = Parrot("Freddie", 12, "blue")
print(freddieTheParrot.color)
freddieTheParrot.fly()
freddieTheParrot.birdcall()
```

这段代码将输出以下内容：

```
blue
flap
chirp
```

请记住，你可以重写子类从超类继承的任何方法；你甚至可以重写 __init__() 方法。这使你能对对象及其众多属性和方法进行大量控制。

在对 birdClass.py 做了所有更改后，最终程序如下所示。它也可在本书资源中找到：https://www.nostarch.com/pythonwithminecraft/。

```
birdClass.py
class Bird(object):
    def __init__(self, name, wingspan):
        self.name = name
        self.wingspan = wingspan
    def birdcall(self):
        print("chirp")
    def fly(self):
        print("flap")
class Penguin(Bird):
    def swim(self):
        print("swimming")
    def birdcall(self):
        print("Sort of a quack")
    def fly(self):
        print("Penguins cannot fly :(")
class Parrot(Bird):
    def __init__(self, name, wingspan, color):
        self.name = name
        self.wingspan = wingspan
        self.color = color
```

```
gardenBird = Bird("Geoffrey", 12)
gardenBird.birdcall()
gardenBird.fly()
sarahThePenguin = Penguin("Sarah", 10)
sarahThePenguin.swim()
sarahThePenguin.fly()
sarahThePenguin.birdcall()
freddieTheParrot = Parrot("Freddie", 12, "blue")
print(freddieTheParrot.color)
freddieTheParrot.fly()
freddieTheParrot.birdcall()
```

你将在下一个任务中尝试重写方法和属性。

## 任务 #73：鬼树

你已经创建了几种形式的鬼建筑。让我们进一步提升，创建一棵鬼树。这是个绝妙的主意，但我们该如何实现呢？Building 类用于建筑，建筑有墙壁和天花板——树木没有墙壁或天花板。别担心！你可以通过修改鬼建筑类来绕过这个问题。

与鬼建筑一样，鬼树将使用 build() 和 clear() 方法出现和消失。但是这些方法需要以不同的方式工作，因为树木与房屋外观不同。因此，你需要创建一个继承自 Building 类的类，然后重写 build() 和 clear() 方法。

为了让你入门，我从 forest.py 文件（第 149 页）中提取了创建树木的函数，并将其放在清单 12-6 中。将其复制到 classes 文件夹中的一个名为 ghostTree.py 的新文件中。

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

### Paste the ghosthouse.py program here
### Create a Tree class here

def growTree(x, y, z):
    """
    Creates a tree at the coordinates given """
    wood = 17
    leaves = 18

    # Trunk
    mc.setBlocks(x, y, z, x, y + 5, z, wood)

    # Leaves
    mc.setBlocks(x - 2, y + 6, z - 2, x + 2, y + 6, z + 2, leaves)
    mc.setBlocks(x - 1, y + 7, z - 1, x + 1, y + 7, z + 1, leaves)

    # Create build() and clear() methods for the Tree class here
```

要完成程序，请将 ghostHouse.py 中 Building 类的代码复制并粘贴到新文件中。然后创建一个名为 Tree 的新类，使其继承自 Building 类。在 Tree 类中，添加 build() 方法和 clear() 方法，以重写 Building 类中的方法并建造一棵树而不是房子。确保在最终的 growTree() 方法中，在属性前面包含 self 参数。

创建程序后，创建一个名为 ghostTree 的 Tree 对象。调用 build() 方法让树出现，等待片刻，然后使用 clear() 让它消失。

图 12-7 显示了我程序的运行结果。

![](img/2b5b059d88b6dd261650731fcdce517a_303_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_303_1.png)

图 12-7：这是一棵诡异的树！

## 附加目标：鬼森林

修改 ghostforest.py 中的代码来建造一片鬼森林。你觉得在鬼森林里能找到什么样的宝藏？

## 你学到了什么

你刚刚学习了当今编程中最重要概念之一的基础知识：面向对象编程！你学习了如何编写类和创建对象，并学习了如何使用继承来自定义类和对象行为。你不仅可以在 Minecraft 中应用这项非常有用的技能，还可以应用于你选择进行的下一项任何编程冒险中！

# 后记

![](img/2b5b059d88b6dd261650731fcdce517a_305_0.png)

这是一个重大时刻。你刚刚读完了这本书。对我来说，对你来说，这都是一段漫长的旅程！自从我开始写这本书以来，我留过好几次胡子，住过三个不同的城市，还发现香蕉不产生种子。老实说，写这东西让我玩得很开心。有些时候很难也很累，但我坚持了下来，因为我想让你读它。

自从你开始读这本书以来，你已经学习了很多内容。你学习了 Python 编程的基础知识，并制作了一些非常酷的程序，利用这些概念在 Minecraft 中做出了令人惊叹的事情。你学习了变量、数学运算、字符串、输入、布尔值、if 语句、while 和 for 循环、函数、列表和字典、模块、文件和类。当你开始读这本书时，你可能是个完全的初学者，但有了这些知识，你将能够在 Python 中做一些非常高级的事情。





无论你未来选择用编程做什么，我都诚心祝愿你好运。对我来说，编程曾是一项精彩的爱好，幸运的是它变成了我的全职工作。如果我们有机会当面见面，记得互相击掌庆祝！

# 方块 ID 速查表

当列出两个数字时，第二个数字是方块状态。星号（*）标记的方块可在 Minecraft: Pi Edition 中使用。

- 196 金合欢门方块
- 161 金合欢树叶
- 6, 4 金合欢树苗
- 162 金合欢木
- 5, 4 金合欢木板
- 126, 4 金合欢木台阶
- 125, 4 金合欢木台阶（双）
- 157 激活器轨道
- 38, 2 葱
- 1, 5* 安山岩
- 38, 3 蔚蓝矮蓍
- 138 信标
- 26* 床
- 7* 基岩
- 194 桦木门方块
- 18, 2* 桦木树叶
- 6, 2* 桦木树苗
- 17, 2* 桦木
- 5, 2* 桦木木板
- 126, 2 桦木木台阶
- 125, 2 桦木木台阶（双）
- 38, 1 蓝兰花
- 47* 书架
- 117 酿造台
- 44, 4* 砖台阶
- 43, 4* 砖台阶（双）
- 108* 砖楼梯
- 45* 砖块
- 39* 棕色蘑菇
- 99 棕色蘑菇方块
- 62* 燃烧的熔炉
- 81* 仙人掌
- 92 蛋糕方块
- 171, 15 黑色地毯
- 171, 11 蓝色地毯
- 171, 12 棕色地毯
- 171, 9 青色地毯
- 171, 7 灰色地毯
- 171, 13 绿色地毯
- 171, 3 浅蓝色地毯
- 171, 8 浅灰色地毯
- 171, 5 黄绿色地毯
- 171, 2 洋红色地毯
- 171, 1 橙色地毯
- 171, 6 粉色地毯
- 171, 10 紫色地毯
- 171, 14 红色地毯
- 171 白色地毯
- 171, 4 黄色地毯
- 141 胡萝卜
- 118 大釜
- 54* 箱子
- 155, 1* 凿制石英块
- 179, 1 凿制红砂岩
- 24, 1 凿制砂岩
- 98, 3 凿制石砖
- 82* 黏土
- 173 煤块
- 16* 煤矿石
- 3, 1* 粗泥土
- 4* 圆石
- 44, 3* 圆石台阶
- 43, 3* 圆石台阶（双）
- 67* 圆石楼梯
- 30* 蜘蛛网
- 127 可可
- 98, 2* 破损石砖
- 58* 工作台
- 37* 蒲公英
- 197 深色橡木门方块
- 161, 1 深色橡木树叶
- 6, 5 深色橡木树苗
- 162, 1 深色橡木
- 5, 5 深色橡木木板
- 126, 5 深色橡木木台阶
- 125, 5 深色橡木木台阶（双）
- 168, 2 深色海晶石
- 151 日光探测器
- 32 枯萎灌木
- 31* 枯萎灌木
- 28 探测器轨道
- 57* 钻石块
- 56* 钻石矿石
- 1, 3* 闪长岩
- 3* 泥土
- 23 发射器
- 122 龙蛋
- 158 投掷器
- 133 绿宝石块
- 129 绿宝石矿石
- 116 附魔台
- 119 末地传送门
- 120 末地传送门框
- 121 末地石
- 60* 农田
- 31, 2* 蕨类植物
- 51 火
- 140 花盆
- 10* 流动的岩浆
- 8* 流动的水
- 61* 熔炉
- 20* 玻璃
- 102* 玻璃板
- 95, 15* 黑色染色玻璃
- 95, 11* 蓝色染色玻璃
- 95, 12* 棕色染色玻璃
- 95, 9* 青色染色玻璃
- 95, 7* 灰色染色玻璃
- 95, 13* 绿色染色玻璃
- 95, 3* 浅蓝色染色玻璃
- 95, 8* 浅灰色染色玻璃
- 95, 5* 黄绿色染色玻璃
- 95, 2* 洋红色染色玻璃
- 95, 1* 橙色染色玻璃
- 95, 6* 粉色染色玻璃
- 95, 10* 紫色染色玻璃
- 95, 14* 红色染色玻璃
- 95* 白色染色玻璃
- 95, 4* 黄色染色玻璃
- 74* 发光的红石矿石
- 89* 金石
- 41* 金块
- 14* 金矿石
- 1, 1* 花岗岩
- 2* 草方块
- 31, 1* 草方块
- 13* 砂砾
- 172 硬化黏土
- 170 干草卷
- 154 漏斗
- 79* 冰
- 178 倒置日光探测器
- 101 铁栏杆
- 42* 铁块
- 71* 铁门方块
- 15* 铁矿石
- 167 铁活板门
- 91 南瓜灯
- 84 唱片机
- 195 丛林门方块
- 18, 3 丛林树叶
- 6, 3 丛林树苗
- 17, 3 丛林木
- 5, 3 丛林木板
- 126, 3 丛林木台阶
- 125, 3 丛林木台阶（双）
- 65* 梯子
- 22* 青金石块
- 21* 青金石矿石
- 175, 3 大蕨
- 69 杠杆
- 175, 1 丁香
- 111 莲花叶
- 103* 西瓜方块
- 105* 西瓜秧
- 52 刷怪笼
- 48* 苔石
- 98, 1* 苔石砖
- 110 菌丝体
- 112* 下界砖
- 44, 6* 下界砖台阶
- 43, 6* 下界砖台阶（双）
- 114* 下界砖楼梯
- 90 下界传送门
- 153 下界石英矿石
- 115 下界疣
- 87 下界岩
- 25 音符盒
- 64* 橡木门方块
- 85* 橡木栅栏
- 107* 橡木栅栏门
- 18* 橡木树叶
- 6* 橡木树苗
- 17* 橡木
- 5* 橡木木板
- 126 橡木木台阶
- 125 橡木木台阶（双）
- 53* 橡木楼梯
- 49* 黑曜石
- 38, 5 橙色郁金香
- 38, 8 路边雏菊
- 174 紧实冰
- 160, 15 黑色染色玻璃板
- 160, 11 蓝色染色玻璃板
- 160, 12 棕色染色玻璃板
- 160, 9 青色染色玻璃板
- 160, 7 灰色染色玻璃板
- 160, 13 绿色染色玻璃板
- 160, 3 浅蓝色染色玻璃板
- 160, 8 浅灰色染色玻璃板
- 160, 5 黄绿色染色玻璃板
- 160, 2 洋红色染色玻璃板
- 160, 1 橙色染色玻璃板
- 160, 6 粉色染色玻璃板
- 160, 10 紫色染色玻璃板
- 160, 14 红色染色玻璃板
- 160 白色染色玻璃板
- 160, 4 黄色染色玻璃板
- 175, 5 牡丹
- 155, 2* 柱状石英块
- 38, 7 粉色郁金香
- 33 活塞
- 34 活塞头
- 3, 2* 积雪土
- 1, 6* 光滑安山岩
- 1, 4* 光滑闪长岩
- 1, 2* 光滑花岗岩
- 38 罂粟花
- 142 土豆
- 27 动力铁轨
- 148 重量压力板
- 147 轻量压力板
- 168 海晶石
- 168, 1 海晶石砖
- 86 南瓜
- 104 南瓜秧
- 155* 石英块
- 44, 7* 石英台阶
- 43, 7* 石英台阶（双）
- 156* 石英楼梯
- 66 铁轨
- 40* 红色蘑菇
- 100 红色蘑菇方块
- 12, 1 红沙
- 179 红砂岩
- 182 红砂岩台阶
- 181 红砂岩台阶（双）
- 38, 4 红色郁金香
- 152 红石块
- 124 红石灯（激活）
- 123 红石灯（未激活）
- 73* 红石矿石
- 93 红石中继器（关闭）
- 94 红石中继器（开启）
- 75 红石火把（关闭）
- 76 红石火把（开启）
- 175, 4 玫瑰丛
- 12* 沙子
- 24* 砂岩
- 44, 1* 砂岩台阶
- 43, 1* 砂岩台阶（双）
- 128* 砂岩楼梯
- 169 海灯
- 165 史莱姆方块
- 179, 2 光滑红砂岩
- 24, 2 光滑砂岩
- 78* 雪层
- 80* 雪块
- 88 灵魂沙
- 19 海绵
- 193 云杉门方块
- 18, 1* 云杉树叶
- 6, 1* 云杉树苗
- 17, 1* 云杉木
- 5, 1* 云杉木板
- 126, 1 云杉木台阶
- 125, 1 云杉木台阶（双）
- 63* 竖立告示牌方块
- 29 粘性活塞
- 11* 静止岩浆
- 9* 静止水
- 1* 石头
- 44, 5* 石砖台阶
- 43, 5* 石砖台阶（双）
- 109* 石砖楼梯
- 98* 石砖
- 70 石制压力板
- 44* 石台阶
- 43* 石台阶（双）
- 83* 甘蔗
- 175 向日葵
- 46* TNT
- 46, 1* TNT，手动引爆
- 175, 2 高草（双）
- 50* 火把
- 132 绊线
- 131 绊线钩
- 106 藤蔓
- 68* 墙壁告示牌方块
- 19, 1 湿海绵
- 59* 小麦作物
- 38, 6 白色郁金香
- 72 木制压力板
- 44, 2* 木台阶
- 43, 2* 木台阶（双）
- 96 木活板门
- 35, 15* 黑色羊毛
- 35, 11* 蓝色羊毛
- 35, 12* 棕色羊毛
- 35, 9* 青色羊毛
- 35, 7* 灰色羊毛
- 35, 13* 绿色羊毛
- 35, 3* 浅蓝色羊毛
- 35, 8* 浅灰色羊毛
- 35, 5* 黄绿色羊毛
- 35, 2* 洋红色羊毛
- 35, 1* 橙色羊毛
- 35, 6* 粉色羊毛
- 35, 10* 紫色羊毛
- 35, 14* 红色羊毛
- 35* 白色羊毛
- 35, 4* 黄色羊毛





# INDEX

## SYMBOLS & NUMBERS

- + (addition operator), 48–49
- ++ (addition shorthand), 62
- * (asterisk), importing all functions with, 241
- / (division operator), 58
- /= (division shorthand), 62
- "" (double quotation marks), for strings, 66
- = (equal sign), assigning values to variables with, 28
- == (equal to), 84
- ** (exponential operator), 60–61, 91–92
- > (greater than), 88
- >= (greater than or equal to), 89–90
- # (hash mark), for comments, 35
- < (less than), 88–89
- <= (less than or equal to), 89–90
- * (multiplication operator), 58
- *= (multiplication shorthand), 62
- != (not equal to), 86–87
- ' (single quotation marks), for strings, 66
- [] (square brackets), for defining lists, 168
- - (subtraction operator), 48
- -= (subtraction shorthand), 62
- """ (triple quotation marks), for docstrings, 152–153
- 2D lists, 208–213, 216
- 3D lists, 218–225

## A

- a (append permission), 233
- addition operator (+), 48–49
- shorthand (++), 62
- aliases, for modules, 241
- and operator, 93
- API (application programming interface), Minecraft
  - Python
    - installing on Mac, 15
    - installing on Windows, 6
- append permission (a), 233
- append() function, 171–172
- application programming interface. See API
- arguments, 34, 147–148
  - line breaks in, 138
  - math operators in, 54–55
- arrays. See lists
- asterisk (*), importing all functions with, 241
- attributes, 257. See also variables
  - accessing, 259–260
- class, 271–273

## B

- block hits program, 180–182, 196–198
- scoreboard, 192–194, 205–206
- blocks
  - changing, 52–53, 138–139, 196–198
  - finding highest, 90
  - identifying, 85
  - IDs
    - cheat sheet, 283
    - finding by, 97–98, 186–187, 207–208
    - reminder program, 155–156
  - moving, 163–165
  - placing, 49, 55–56
    - by user input, 74–75
  - random, 160–161, 183
  - replacing, 173–174
  - stacking, 49–50
  - continued
    - state, 158–159
    - wool, setting color by name, 158–159
- Boolean operators. See logical operators.
- Boolean values, 82–83
- break statements, 139, 207
- building quickly, 55–57

## C

- chat
  - persistent, 139–140
  - posting to, 67–68, 69–70
  - usernames, 72–73
- cheat sheet, block IDs, 283
- choice() function, 182
- class attributes, 271–273. See also attributes, global variables
- classes, 257–260, 273–274
- close() function, 233–234, 247–248
- color of wool blocks, setting by name, 158–159
- command prompt, 21, 23–24
- comments, 35, 152–153
- comparators, 83–91, 104–105, 131–132
- concatenation, 71–72, 83
- conditions, 81, 104–105, 131–132
- connecting to Minecraft, 34
- constructor, 259
- coordinates, 31–32
- copying structures, 225–229, 242–246, 248–252
- count variables, 124, 127–128
- crater program, 105–106
- curse program, 128–129

## D

- dance floor, generating, 135–137
- data. See also files
  - storing with variables, 28
  - types, 31
- debugging, 42–44
- decimal values, 37–38
- decrementing values, 128
- def keyword, 146
- del keyword, 172–173
- delays, setting in programs, 39–40
- dictionaries. See also shelve module
  - defining, 188–189
  - items
    - accessing, 189
    - adding, 191–192
    - changing, 191–192
    - deleting, 192
    - looping over, 205
    - readability, 205
- diving contest program, 132–134
- division operator (/), 58
  - shorthand (/=), 62
- docstrings, 152–153
- double quotation marks (""), dump() function, 239–240

## E

- elif statements, 109–110, 112–113
- else statements, 107, 141, 206–207
- elif statements. See else statements
- statements
- equal to (==), 84
- equal sign (=), assigning values to variables with, 28
- errors
  - debugging, 42–44
  - handling, 76–78
  - index, 168–169
  - scope, 162
  - syntax, 30
  - type, 147–148, 154–155
- exception handling, 76–78
- exponential operator (**), 60–61, 91–92
- expressions, 47–48

## F

- false (Boolean value), 82
- files, 231–235
  - opening, 232–233, 247
  - reading, 234–235
  - saving, 233–234, 247–248
  - shelve module, using with, 247–248
  - writing to, 233–234
- Flask module, 253–255. See also modules, pip
- floats, 37–38
  - converting to strings, 71–72
- flower, training, creating, 130–131
- forest, building, 148–150
- for loops, 195–196
  - with dictionaries, 205
  - generating 2D lists with, 216
  - with multidimensional lists, 208–213, 218–225
- for-else loops, 206–207
- functions, 145. See also methods
  - arguments, 147–148
  - calling, 146–147
  - defining, 146
  - returning values with, 153–155, 179, 266

## G

- getblock() function, 85
- getheight() function, 90
- getPos() function, 56
- getTilePos() function, 51
- ghost structures
  - castle, 266–268
  - hotel, 275–277
  - house, 263–265
  - tree, 280–281
  - village, 269–271
- gifts program, 110–111
- global variables, 162–163
- greater than (>), 88
- greater than or equal to (>=), 89–90

## H

- hardcoded values, 68
- hash marks (#), for comments, 35
- "Hello, Minecraft World", posting to chat, 67–68
- hot and cold game, 141–143

## I

- IDLE, 20–24
- if statements, 103–105
  - with Boolean operators, 119–120
  - in functions, 157–158
  - with lists, 185–186
  - nested, 115, 137
  - with range checks, 117
- importing modules, 39–40, 238–241
- immutable
  - strings, 175
  - world, 82–83, 108–109
- in operator, 185–186
- increment, 127–128
- indentation, 76, 104, 146
- index, of a list, 168–169, 213–214, 223–225
- infinite loops, 127–128
- inheritance, 273–275, 278–280
- __init__() method, 258–260, 278–280
- input
  - numbers only, 77–78
  - placing blocks by, 74–75
- input() function, 68–69
- installation. See Mac, Raspberry Pi, Windows
- int() function, 74
- integers, 31
  - converting to a string, 71–72
  - range checks, 117, 135
- iteration, 123–124

## J

- Java
  - installing on Mac, 14
  - installing on Windows, 4–5
- joining strings, 71–72

## K

- keys, in dictionaries, 188–189

## L

- lava trap, setting, 52–53
- len() function, 179
- less than (<), 88–89
- less than or equal to (<=), 89–90
- lists, 167–169, 208–213
  - copying, 183–185
  - creating, 168
  - generating with range(), 198–199, 200–201
  - index positions of, 168–169, 213–214, 223–225
  - items in
    - accessing, 168–169
    - adding, 171–172
    - changing, 169
    - deleting, 172–173
    - finding, 185–186
    - inserting, 172
    - length, 179
    - slicing, 184–185
  - three-dimensional, 218–225
  - two-dimensional, 208–213, 216
- list slice, 184–185
- list() function, 200–201
- load() function, 241
- local variables, 162–163
- logical operators, 92–100
  - and, 93
    - and if statements, 119–120
    - and while loops, 134–135
  - not, 96–97
  - or, 95
  - order of operations, 98–99
- loops. See for loops, while loops

## M

- Mac, setup instructions, 11–18
- magic wand program, 196–198
- math module, 142
- math operators, 48–58
  - addition (+), 48–49
  - exponential (**), 60–61, 91–92
  - division (/), 58
  - multiplication (*), 58
  - order of operations, 61
  - shorthand, 62
  - subtraction (–), 48
- methods, 257, 261–263. See also classes, functions
  - adding to subclasses, 275
  - inheritance, 274
  - overriding, 278–280
  - returning values with, 266
- Midas touch program, 138–139
- Minecraft
  - API (application programming interface)
    - installing on Mac, 15–16
    - installing on Windows, 6–7
  - connecting programs to, 34
  - game
    - installing on Mac, 12–13
    - installing on Windows, 2–3
  - playing offline
    - on Mac, 18
    - on Windows, 9–10
  - server
    - installing on Mac, 15–16
    - installing on Windows, 6–7
  - worlds, creating new
    - on Mac, 17
    - on Windows, 8–9
- modules, 238–241
  - installing with pip, 252–253
  - nicknames for, 241
  - pickle, 238–241
  - shelve, 247–248
  - time, 39–40
- moving block program, 163–165
- multiplication operator (*), 58
- shorthand (*=), 62

## N

- nicknames, for modules, 241
- night vision sword program, 186–187
- not equal to (!=), 86–87
- not operator, 96–97

## O

- object-oriented programming, 257–258
- objects, 257–260, 269–270
- offline, playing Minecraft
  - on Mac, 18
  - on Windows, 9–10
- open() function, 232–233, 247





## O

- 运算符。参见逻辑运算符，数学运算符
- 或运算符，95
- 运算顺序
  - 逻辑运算符，98–99
  - 数学运算符，61
- OS X，安装说明，11–18

## P

- 包管理器，252
- 参数，函数的参数，148
- 权限，文件的，232–233, 239
- pickle 模块，238–241
- 枕头，建造，202–203
- pip，使用它安装模块，252–253
- 像素艺术，214–215
- pollBlockHits() 函数，180–182, 196–198
- 位置，玩家的，31–33。另见传送
  - 更改，34
  - 查找，51, 56
  - 在特定环境中，85–86, 87–88, 90–91, 93–96
  - 在特定位置，91–92, 100–101
  - 最高和最低，169–171
- postToChat() 函数，67–68
- print() 函数，66–67
- 进度条，173–174
- 金字塔，建造，203–204
- Python
  - 在 Mac 上安装，13
  - 在 Windows 上安装，3–4
- Python shell，20–21, 23–24

## Q

- 引号
  - 用于文档字符串，152–153
  - 用于字符串，66

## R

- r（读取权限），233
- r+（读写权限），233
- randint() 函数，62–63
- random 模块，62–63, 182–183
- 范围检查，117, 135
- range() 函数，198–199, 200–201
- 树莓派，安装说明，18–19
- 读写权限 (r+)，233
- 读取权限 (r)，233
- read() 函数，234
- readline() 函数，234–235
- 重构，150–152
- return 关键字，153–155, 179, 266
- reversed() 函数，201–202
- 运行程序，36

## S

- 作用域，变量的，162–163
- 记分板，方块击中游戏的，192–194, 205–206
- 秘密通道，建造，115–116
- 服务器
  - 在 Mac 上安装，15
  - 在 Windows 上安装，6
- setBlock() 函数，49, 158–159
- setBlocks() 函数，55–56
- setPos() 函数，38
- setTilePos() 函数，34–35
- setting() 函数，82–83
- 安装说明
  - 适用于 Mac，11–18
  - 适用于树莓派，18–19
  - 适用于 Windows，2–11
- shell，20–21, 23–24
- sleeve 模块，247–248
- 简写运算符，62
- 射击程序，120–122
- 观光指南，创建，190–191
- 单引号 (')，用于字符串，66
- sleep() 函数，39–40
- 切片，列表的，184–185
- 滑动程序，177–178
- 粉碎，预防，82–83, 108–109
- Spigot
  - 在 Mac 上，15–18
  - 在 Windows 上，6–11

## T

- 传送，31–35, 40–42
  - 按位置名称，190–191, 260–261
  - 按得分，113–114
  - 精确地，38–39
  - 到随机位置，125–126
  - 限制，118–119
- 文本
  - 参见文件，字符串
- 文本编辑器，21–23
- 三维列表，218–225
- 抛出异常，76
- time 模块，39–40
- 待办事项列表，235–237
- 三引号 (""")，用于文档字符串，152–153
- True（布尔值），82
- try-except 语句，76–78
- 元组，175–176, 179
- 二维列表，208–213, 216
- TypeError，147–148, 154–155

## U

- UnboundLocalError，162
- 用户名，添加到聊天中，72–73

## V

- 值
  - 在字典中，188–189, 191–192
  - 变量的值，28
- 变量，28–31, 168
  - 为其赋值，28
  - 更改其值，31
  - 全局，162–163
  - 局部，162–163
  - 命名，28–29
  - 语法，29–30

## W

- w（写入权限），232–233
- 等待，在程序中，39–40
- 魔杖，魔法，196–198
- 水之诅咒程序，128–129
- 风化墙，建造，217–218
- 网站，使用 Flask 创建，253–255
- while 循环，123–124
  - 条件，131–132
  - 结束，127–128, 139
  - 与 if 语句一起使用，137
  - 无限，127–128, 130
  - 与 return 语句一起使用，160
- while-else 语句，141
- Windows，安装说明，2–11
- 羊毛方块，按名称设置颜色，158–159
- 世界 (Minecraft)，在 Mac 上创建新世界，17
  - 在 Windows 上，8–9
- 写入权限 (w)，232–233
- write() 函数，233–234

## X

- x、y 和 z 坐标，31–32

## 更多适合好奇孩子的智慧书籍！

![](img/2b5b059d88b6dd261650731fcdce517a_319_0.png)

**教你的孩子学编程**
Python 编程家长友好指南
Bryson Payne 著
2014 年 12 月，336 页，$29.95
ISBN 978-1-59327-614-0
彩色

![](img/2b5b059d88b6dd261650731fcdce517a_319_1.png)

**给孩子的 Python 编程书**
编程趣味入门
Jason R. Briggs 著
2012 年 12 月，344 页，$34.95
ISBN 978-1-59327-407-8
彩色

![](img/2b5b059d88b6dd261650731fcdce517a_319_2.png)

**ScratchJr 官方图书**
帮助你的孩子学习编程
Marina Umaschi Bers 和 Mitchel Resnick 著
2015 年 10 月，160 页，$19.95
ISBN 978-1-59327-671-3
彩色

![](img/2b5b059d88b6dd261650731fcdce517a_319_3.png)

**Ruby 魔法师**
少儿编程入门
Eric Weinstein 著
2014 年 12 月，352 页，$29.95
ISBN 978-1-59327-566-2
双色

![](img/2b5b059d88b6dd261650731fcdce517a_319_4.png)

**用 Scratch 学编程**
游戏、艺术、科学与数学的可视化编程入门
Majed Marji 著
2014 年 2 月，288 页，$34.95
ISBN 978-1-59327-543-3
彩色

![](img/2b5b059d88b6dd261650731fcdce517a_319_5.png)

**超级 Scratch 编程大冒险！**
通过制作酷炫游戏学编程
The LEAD Project 著
2013 年 10 月，160 页，$24.95
ISBN 978-1-59327-531-0
彩色

## 资源

访问 https://www.nostarch.com/pythonwithminecraft/ 获取更新、Minecraft 任务的程序文件以及安装文件。

## 要求

按照本书进行学习，你需要以下内容！

### 如果你使用的是 Windows 7、8 或 10

- Minecraft 的官方付费版本，可从 https://minecraft.net/ 获取
- Python 3，可从 http://www.python.org/downloads/ 免费获取
- Java，可从 http://www.java.com/en/download/ 免费获取
- 本书随附的设置文件夹，可从 https://www.nostarch.com/pythonwithminecraft/ 免费获取（包含 Python Minecraft API 和 Spigot 服务器）

有关详细说明，请参见第 2 页中的“设置你的 Windows 电脑”。

### 如果你使用的是 OS X 10.10 或更高版本

- Minecraft 的官方付费版本，可从 https://minecraft.net/ 获取
- Python 3，可从 https://www.python.org/downloads/mac-osx/ 免费获取
- Java 开发工具包 (JDK)，可从 http://www.oracle.com/technetwork/java/javase/downloads/index.html 免费获取
- 本书随附的设置文件夹，可从 https://www.nostarch.com/pythonwithminecraft/ 免费获取（包含 Python Minecraft API 和 Spigot 服务器）

有关详细说明，请参见第 11 页中的“设置你的 Mac”。

### 如果你使用的是树莓派

你根本不需要安装任何东西——树莓派预装了免费版本的 Minecraft！有关详细信息，请访问 http://www.raspberrypi.org/。有关详情，请参见第 18 页中的“设置你的树莓派”。

## 方块编程入门

![](img/2b5b059d88b6dd261650731fcdce517a_321_0.png)

你战胜过苦力怕，深入洞穴探险，甚至可能去过末地并返回——但你是否曾将剑变成魔法棒？转眼间建造一座宫殿？设计过自己会变色的迪斯科舞池？在《用 Minecraft 学编程》中，你将使用 Python 的强大功能完成所有这些以及更多内容。Python 是一门免费语言，被数百万专业程序员和初学者所使用！

- 精确显示挖掘稀有方块的位置
- 施放法术，使一连串鲜花（如果你够大胆，则是钻石！）跟随你的每一个动作
- 使用卑鄙的岩浆陷阱和会引发巨大洪水的水之诅咒来捣乱

从简短简单的 Python 课程开始，然后运用你的新技能修改 Minecraft，立即产生非常酷的效果。学习如何定制 Minecraft 来制作小游戏、复制整座建筑，并将无聊的方块变成金子。你还将编写以下程序：

- 带你在你的 Minecraft 世界中进行自动传送之旅
- 轻松建造巨大的纪念碑、金字塔、森林等！
- 制作在触发隐藏开关时打开的秘密通道
- 创建一个会消失并在其他地方重新出现的鬼镇

### 关于作者

Craig Richardson 是一名软件开发人员和 Python 教育工作者。他曾为树莓派基金会任教，教授高中计算机课程，并主持过许多关于使用 Minecraft 进行 Python 编程的研讨会。

本书中的代码可在 Windows 7 或更高版本、OS X 10.10 或更高版本，或树莓派上运行。（有关详细要求，请参见最后一页。）

