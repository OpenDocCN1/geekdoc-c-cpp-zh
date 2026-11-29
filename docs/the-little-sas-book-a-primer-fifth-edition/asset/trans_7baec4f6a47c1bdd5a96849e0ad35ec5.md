

## 1.9 查看结果

查看输出的方式取决于你使用的操作系统环境以及提交程序的方式。

### SAS 窗口环境

如果你在 Microsoft Windows 下的 SAS 窗口环境中提交程序，那么默认情况下输出会进入 Results Viewer（结果查看器）窗口，并以 HTML 格式显示。在 UNIX 下，输出默认也会以 HTML 格式显示，但会显示在一个单独的 Web 浏览器窗口中。在 z/OS 下，输出会以文本形式显示在 Output（输出）窗口中。

### 批处理模式

如果你以批处理模式提交程序，那么输出会保存在你计算机上的一个文件中，你需要使用操作系统环境的命令来查看该输出文件（也称为清单，listing）。例如，如果你在 UNIX 系统上以批处理模式执行 SAS 程序，那么输出会保存在扩展名为 .lst 的文件中。要查看该文件，你可以使用 cat 或 more 命令。

### Results Viewer 窗口

在 Microsoft Windows 下的 SAS 窗口环境中提交程序后，你的结果会进入 Results Viewer 窗口。Results Viewer 窗口会自动打开，并显示在其他所有已打开的程序窗口之上。下图显示了提交一个包含 ANOVA（方差分析）过程的程序后，你的 Results Viewer 窗口可能呈现的样子。注意，Results Viewer 窗口会自动向下滚动，以便你看到该过程输出的末尾。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_34_0.png)

### Results 窗口

当输出内容很多时，Results 窗口会非常有帮助。Results 窗口就像你输出的目录。它列出了每个产生输出的过程，如果你在 Results 树中打开或展开某个过程，就可以看到该过程输出的各个部分。可以通过单击加号（+）来展开结果树，也可以右键单击某个结果并选择 **Expand All**（全部展开）。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_35_0.png)

双击你想查看的输出，它就会出现在 Results Viewer 窗口的顶部。下图显示了在 Results Viewer 窗口中双击 **Overall ANOVA**（总体 ANOVA）项之后，你的 Results Viewer 窗口会呈现的样子。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_35_1.png)

## 1.10 SAS 数据集库

在使用 SAS 数据集之前，你必须告诉 SAS 到哪里去找它。这通过建立一个 SAS 库来实现。SAS 库只是存储 SAS 数据集（以及其他类型的 SAS 文件）的位置。根据你的操作系统环境，SAS 库可能是你计算机上的一个文件夹或目录，也可能是一个物理位置，比如硬盘、闪存盘或光盘。要建立库，你所要做的就是为你的库起一个名字，并告诉 SAS 它在哪里。有几种方法可以做到这一点，包括使用 LIBNAME 语句（在第 2.18 至 2.19 节中介绍）以及使用 SAS 窗口环境中的 New Library（新建库）窗口。

启动 SAS 窗口环境时，你会看到基本的 SAS 窗口，包括左侧的 SAS Explorer 窗口。（如果 Explorer 窗口位于 Results 窗口下方，单击它的选项卡将其调到前面。）如果你双击 Libraries 图标，Explorer 会打开 Active Libraries（活动库）窗口，显示当前已定义的所有库。要返回 Explorer 中的上一个窗口，可以从菜单栏选择 View -> Up one level（视图 -> 上一级），或者单击 Explorer 窗口使其成为活动窗口，然后单击工具栏上的 Up One Level（上一级）按钮。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_36_1.png)

### Active Libraries 窗口

打开 Active Libraries 窗口时，你至少会看到三个库：SASHELP、SASUSER 和 WORK。你可能还有其他用于特定 SAS 产品的库（例如 SAS/GRAPH 软件的 MAPS 库），或者由你或与你共事的人建立的库。SASHELP 库包含控制 SAS 会话的信息以及示例 SAS 数据集。WORK 库是 SAS 数据集的临时存储位置，它也是默认库。如果你创建 SAS 数据集时没有指定库，SAS 会把它放入 WORK 库，并在你结束会话时将其删除。如果你更改了 SAS 窗口环境的默认设置，这些信息将存储在 SASUSER 库中。你也可以在 SASUSER 库中存储 SAS 数据集、SAS 程序和其他 SAS 文件。不过，许多人更愿意为他们的 SAS 文件创建一个新库。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_36_2.png)

## 创建新库

你可以使用 New Library 窗口创建新的 SAS 库。要打开此窗口，可以从菜单栏选择 **Tools ▶ New Library**（工具 ▶ 新建库），或者右键单击 Active Libraries 窗口，并从弹出菜单中选择 **New**（新建）。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_1.png)

在 New Library 窗口中，输入你想要创建的库的名称。这个名称称为 libref，是 library reference（库引用）的缩写。libref 必须不超过 8 个字符；以字母或下划线开头；并且只能包含字母、数字或下划线。在此窗口中，已输入名称 BIKES 作为 libref。在 Path（路径）字段中，输入你希望存储数据集的文件夹或目录的完整路径，或者单击 **Browse...**（浏览...）按钮导航到该位置。如果你不想每次启动 SAS 时都定义库引用，那么勾选 **Enable at startup**（启动时启用）复选框。单击 **OK**（确定），然后你的新库引用就会出现在 Active Libraries 窗口中。

下面是 Active Libraries 窗口，显示了新创建的 BIKES 库。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_2.png)

## 1.11 在 Viewtable 窗口中查看数据集

除了列出当前库和创建新库之外，你还可以使用 SAS Explorer 打开 SAS 数据集，在 Viewtable 中查看。编写程序时，检查你创建的数据集以确保其正确总是一个好做法。Viewtable 是查看 SAS 数据集的一种方式。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_38_0.png)

首先，像上一节所示那样双击 Explorer 窗口中的 Libraries 图标。这将打开 Active Libraries 窗口，显示你系统上当前定义的所有库。如果你双击某个库图标，SAS 会打开一个 Contents（内容）窗口，向你显示该特定库中的所有 SAS 文件。

要返回 Explorer 中的上一个窗口，可以从菜单栏选择 View ▶ Up one level（视图 ▶ 上一级），或者单击 Explorer 窗口使其成为活动窗口，然后单击工具栏上的 Up One Level（上一级）按钮。

### Contents 窗口

此窗口显示库的内容。SAS 数据集由一个图标表示，该图标显示一个小数据表和一个红球。右侧所示的库包含三个数据集，分别名为 CUSTOMERS、MODELS 和 ORDERS。如果你双击某个数据集，SAS 会打开一个 Viewtable 窗口显示该数据集。（如果你还没有自己的 SAS 数据集，你可以查看 SASHELP 库中随 SAS 提供的示例数据集。SASHELP 库中的 CLASS 数据集是一个值得查看的好例子。）

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_38_1.png)

### Viewtable 窗口

此窗口允许你创建、浏览和编辑数据集。当你第一次打开 SAS 数据集时，数据处于浏览模式，因此你不能做任何更改。要切换到编辑模式，从菜单栏选择 Edit ▶ Edit Mode（编辑 ▶ 编辑模式）。使用 Viewtable 创建和编辑数据集在第 2.2 节中有更详细的讨论。此图显示了 BIKES 库中名为 MODELS 的数据集。

VIEWTABLE: Bikes.Models

| # | 型号名称 | 自行车类型 | 标价 | 车架材质 |
|---|---|---|---|---|
| 1 | Black Bora | 场地车 | $7,995.00 | 铝 |
| 2 | Data Beize | 公路车 | $3,399.00 | 铬钼钢 |
| 3 | Jet Stream | 场地车 | $1,130.00 | 铬钼钢 |
| 4 | Metal | 公路车 | $1,995.00 | 碳纤维复合材料 |
| 5 | Norheater | 山地车 | $889.00 | 铝 |
| 6 | Aero | 山地车 | $345.00 | 铝 |
| 7 | Santacruz | 山地车 | $2,255.00 | 钛 |
| 8 | Trade Wind | 公路车 | $7,695.00 | 铝 |

