
collabREate 服务器的最后一个特性是能够将用户限制为特定类型的更新。例如，一个用户可能被限制为仅订阅的配置，而另一个用户可能只被允许发布评论，第三个用户则被允许发布所有类型的更新。

## ida-x86emu

逆向工程二进制文件通常涉及手工逐行跟踪代码，以便理解某个函数的行为方式。为了做到这一点，你需要对你所分析的指令集有扎实的理解，并且在遇到不熟悉的指令时，需要一份 handy 的参考资料来刷新记忆。指令模拟器可以是一个有用的工具，用于跟踪一系列指令执行过程中发生的所有寄存器和 CPU 状态变化。ida-x86emu 插件就是这样一个模拟器，第 21 章已对其进行了详细讨论，其信息在此再次列出。

| 名称 | ida-x86emu |
| --- | --- |
| 作者 | Chris Eagle |
| 分发形式 | 适用于 SDK v6.1 的源码，以及适用于从 5.0 起所有版本 IDA（包括 IDA Freeware）的二进制文件。源码向后兼容 SDK 4.9 版本。 |
| 价格 | 免费 |
| 描述 | 用于 IDA 的嵌入式 x86 指令模拟器 |
| 信息 | http://www.ida-book.com/ida-x86emu/ |

该插件以源码和二进制两种形式分发，兼容 IDA SDK 4.6 及更高版本。插件随构建脚本和项目文件一起分发，以便于在 Windows 平台上使用 MinGW 工具或 Microsoft Visual Studio 构建，在非 Windows 平台上使用 g++ 构建。分发内容中还包含一个预编译的二进制版本，供 IDA freeware 使用。ida-x86emu 兼容所有基于 Qt 的 IDA 版本；不过，在 IDA 6.0 之前，该插件仅兼容 IDA 的 Windows GUI 版本。

该插件的开发充分考虑了自修改代码的情况，其工作方式是：从当前 IDA 数据库中读取指令字节，解码该指令，然后执行相应的操作。这些操作可能涉及更新模拟器内部的寄存器变量，或者在自修改代码的情况下将数据写回数据库。模拟的栈和堆是通过分配新的 IDA 段来实现的，这些段会被适当地读取和写入。有关使用 ida-x86emu 的更详细信息，请参阅第 21 章。

## Class Informer

回想第 8 章的内容，C++ 程序可能包含可帮助你恢复类名和类层次结构的信息。这些内嵌信息的设计目的是支持 C++ 运行时类型识别（RTTI）。

Sirmabus 开发的 C++ Class Informer 插件旨在协助逆向工程使用 Microsoft Visual Studio 编译的 C++ 代码。Class Informer 通过识别虚函数表（vtables 或 vftables）和 RTTI 信息，然后提取相关的类名和继承信息，将 Igor Skochinsky 在其 OpenRCE 文章《逆向 Microsoft Visual C++13》中所描述的过程的大部分自动化了。

| 名称 | Class Informer |
| --- | --- |
| **作者** | Sirmabus |
| **分发形式** | 仅二进制 |
| **价格** | 免费 |
| **描述** | MSVC C++ 类标识符 |
| **下载** | http://www.macromonkey.com/downloads/IDAPlugins/Class_Informer102.zip |

激活后，Class Informer 会显示图 23-4 所示的选项对话框，允许用户指定 Class Informer 应在二进制文件的哪些位置扫描 vtable，并允许用户控制 Class Informer 输出的详细程度。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_532_0.png)

*图 23-4：Class Informer 选项对话框*

用户点击 Continue 后，Class Informer 开始扫描，根据二进制文件的大小以及 Class Informer 遇到的虚函数表数量，这可能需要一些时间。完成后，Class Informer 会在 IDA 中打开一个新的选项卡式窗口，以汇总其发现结果。下面给出的是一份部分列表，可代表 Class Informer 的输出。

- **Vftable** 0041A298
- **方法计数** 0003
- **类与结构信息** ChildClass; [MI]

13. 参见 http://www.openrce.org/articles/full_view/23。

|  |  |  |
| --- | --- | --- |
| 0041A2A8 | 0003 | ChildClass: SuperClass1, SuperClass2; [MI] |
| 0041A2B8 | 0003 | SuperClass1; [SI] |
| 0041A2C8 | 0003 | SuperClass2; [SI] |
| 0041A2D8 | 0004 | BaseClass; [SI] |
| 0041A2EC | 0005 | SubClass; BaseClass; [SI] |

对于发现的每个虚函数表，Class Informer 都会显示该表的地址 **1**、方法计数 **2**（等于表中包含的函数指针数量），以及从内嵌 RTTI 信息中派生出的每个类的摘要信息 **3**。恢复的类信息包括类名、任何超类的名称，以及该类是继承自单个基类（[SI]）还是多个基类（[MI]）的指示。对于发现的每个 vtable，Class Informer 还会将结构模板应用于与该类关联的所有 RTTI 相关数据结构，并按照 Microsoft 的名称修饰方案为每个结构以及该类的 vtable 命名。对于任何可能逆向工程任意复杂度的 Visual C++ 代码的人来说，这都能节省大量时间。

## MyNav

严格来说，Joxean Koret 的 Python 脚本（被称为 *MyNav*）虽然不算插件，但无疑称得上是一个有用的 IDA 扩展，其有用程度足以让 MyNav 在 2010 年 Hex-Rays 插件编写大赛中夺得头名。¹⁴ *mynav.py* 脚本应在你加载二进制文件且初始自动分析完成之后启动。启动后，MyNav 会向 IDA 的 Edit ► Plugins 菜单添加 20 个新菜单选项，此时你就可以开始使用一系列新功能了。

| **名称** | MyNav |
| --- | --- |
| **作者** | Joxean Koret |
| **分发形式** | Python 源码 |
| **价格** | 免费 |
| **描述** | 调试跟踪与代码覆盖率工具 |
| **信息** | <http://code.google.com/p/mynav/> |

MyNav 新增的功能包括：一个受 Zynamix 的 BinNavi 启发的函数级（而非基本块级）图形浏览器、诸如显示任意两个函数之间代码路径之类的额外图形功能，以及若干旨在增强 IDA 调试能力的功能。

在调试方面，MyNav 会记录调试会话的信息，并允许你将某次调试会话的结果用作后续会话的过滤器。在任何一次调试会话之后，MyNav 都会显示一张图，仅高亮显示该会话期间执行过的那些函数。利用 MyNav 提供的能力，可以快速缩小范围，找出负责程序中特定行为的函数集合。例如，如果你恰好对负责发起网络连接和下载某些内容的函数感兴趣，你可以创建一个除发起网络连接之外什么都做的会话，然后再进行第二次会话，在第二次会话中你确实建立网络连接。通过排除第一次调试会话期间执行的所有函数，最终得到的图将只包含负责发起网络连接的那些函数的节点。如果你试图在非常大的二进制文件中刻画函数特征，这个功能非常有用。

¹⁴. 参见 <http://www.hex-rays.com/contest2010/mynav>。

有关 MyNav 功能的完整讨论，请参阅 Joxean 的博客，$^{15}$ 在那里你会找到若干演示 MyNav 部分能力的视频演示。

## IdaPdf

基于文档的恶意软件正变得越来越普遍。恶意 PDF 文件就是一类文档文件的例子，它们被设计用来利用文档查看软件中的漏洞。分析恶意 PDF 文件（或就此而言的任何文档文件）要求你理解所分析文件的结构。在剖析此类文件的结构时，你的目标通常是发现任何内嵌代码，如果该文档被成功利用来攻陷用于查看它的计算机，这些代码可能会被执行。现存的少数 PDF 分析工具主要针对命令行用户，其目标是便于提取那些最终可能被载入 IDA 作进一步分析的信息。

| 名称 | IdaPdf |
| --- | --- |
| 作者 | Chris Eagle |
| 分发形式 | C++ 源码 |
| 价格 | 免费 |
| 描述 | 用于剖析和浏览 PDF 文件的 PDF 加载器与插件 |
| 信息 | http://www.idabook.com/idapdf/ |

IdaPdf 由一个 IDA 加载器模块和一个 IDA 插件模块组成，两者都旨在便于分析 PDF 文件。IdaPdf 的加载器组件能够识别 PDF 文件并将其载入一个新的 IDA 数据库。加载器负责将 PDF 拆分为各个独立组件。在加载过程中，加载器会尽一切努力提取并过滤所有 PDF 流对象。由于加载器模块在加载过程完成后会被卸载，因此还需要第二个组件，即 IdaPdf 插件，才能在初始加载之外提供 PDF 分析能力。插件模块在识别出已加载 PDF 文件后，会枚举该文件所包含的所有 PDF 对象，并打开一个新的

15. 参见 http://www.joxankort.com/blog/2010/03/02/mynav-a-python-plugin-for-ida-pro/。
