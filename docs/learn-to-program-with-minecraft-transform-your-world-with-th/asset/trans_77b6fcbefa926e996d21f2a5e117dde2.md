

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

