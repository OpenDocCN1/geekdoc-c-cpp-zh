

此输出显示，以下行导致了问题：

```
mCitations = new string[mNumCitations];
```

现在，你可以使用 list 命令显示当前堆栈帧中出错行周围的代码：

```
(gdb) list
35     // Copy the article name, author, etc.
36     mArticle = src.mArticle;
37
38     // Copy the number of citations
39     mNumCitations = src.mNumCitations;
40     // Allocate an array of the correct size
41     mCitations = new string[mNumCitations];
42     // Copy each element of the array
43     for (int i = 0; i < mNumCitations; i++) {
44         mCitations[i] = src.mCitations[i];
45     }
```

在 GDB 中，你可以使用 print 命令打印当前作用域中可用的值。为了找到问题的根本原因，你可以尝试打印一些变量。错误发生在 copy() 方法内部，因此检查 src 参数的值是一个好的开始：

```
(gdb) print src
$1 = (const ArticleCitations &) @0x7fff5ffffe60: {
  vptr.ArticleCitations = 0x40f1bf0 <vtable for ArticleCitations+16>,
  mArticle = "Author with no citations", mCitations = 0x7ffffffff080,
  mNumCitations = -1}
```

啊哈！问题就在这里。这篇文章本不应该有任何引用。为什么 mNumCitations 被设置为奇怪的值 -1？再看一下 readFile() 中没有引用的情况的代码。在这种情况下，mNumCitations 似乎被错误地设置为 -1。修复方法很简单：你始终需要将 mNumCitations 初始化为 0，而不是在没有引用时将其设置为 -1。另一个问题是，readFile() 可以在同一个 ArticleCitations 对象上多次调用，因此你还需要释放之前分配的 mCitations 数组。以下是修复后的代码：

```
void ArticleCitations::readFile(string_view fileName)
{
// Code omitted for brevity

delete [] mCitations; // Free previously allocated citations.
mCitations = nullptr;
mNumCitations = 0;
if (count != 0) {
    // Allocate an array of strings to store the citations.
    mCitations = new string[count];
    mNumCitations = count;
    // Clear the stream state.
    inputFile.clear();
    // Seek back to the start of the citations.
    inputFile.seekg(citationsStart);
}
// Code omitted for brevity
}
```

正如本示例所示，错误并不总是立即显现。通常需要使用调试器并坚持不懈才能找到它们。

## 使用 Visual C++ 2017 调试器

本节解释了与前一节中描述的相同的调试过程，但使用的是 Microsoft Visual C++ 2017 调试器，而不是 GDB。

首先，你需要创建一个项目。启动 VC++，单击“文件”➤“新建”➤“项目”。在左侧的项目模板树中，选择“Visual C++”➤“Win32)”或“Windows 桌面”。然后在窗口中间的列表中选择“Win32 控制台应用程序”（或“Windows 控制台应用程序”）模板。在底部，你可以指定项目名称和保存位置。将项目名称指定为 ArticleCitations，选择保存项目的文件夹，然后单击“确定”。将打开一个向导。在此向导中，单击“下一步”，选择“控制台应用程序”，选择“空项目”，然后单击“完成”。

创建新项目后，你可以在“解决方案资源管理器”中看到项目文件列表。如果此停靠窗口不可见，请转到“视图”➤“解决方案资源管理器”。当前解决方案中不应有任何文件。在“解决方案资源管理器”中右键单击 ArticleCitations 项目，然后单击“添加”➤“现有项目”。将可下载源代码存档中 06_ArticleCitations\06_VisualStudio 文件夹中的所有文件添加到项目。完成此操作后，你的“解决方案资源管理器”应类似于图 27-1。

![](img/824a9160aaa61f71870f6e44ff1591b0_992_0.png)

图 27-1

VC++ 2017 尚未自动启用 C++17 功能。由于本示例使用了 C++17 中的 `std::string_view`，因此你需要告诉 VC++ 启用 C++17 功能。在“解决方案资源管理器”窗口中，右键单击 ArticleCitations 项目，然后单击“属性”。在属性窗口中，转到“配置属性”➤“C/C++”➤“语言”，并将“C++ 语言标准”选项设置为“ISO C++14 标准”或“ISO C++ 最新草案标准”，以你的 Visual C++ 版本中可用的为准。

Visual C++ 支持所谓的预编译头，这超出了本书的范围。一般来说，如果编译器支持，我建议使用预编译头。但是，ArticleCitations 实现不使用预编译头，因此你需要为此特定项目禁用该功能。在“解决方案资源管理器”窗口中，右键单击 ArticleCitations 项目，然后单击“属性”。在属性窗口中，转到“配置属性”➤“C/C++ 预编译头”，并将“预编译头”选项设置为“不使用预编译头”。

现在你可以编译程序。单击“生成”➤“生成解决方案”。然后将 `paper1.txt` 和 `paper2.txt` 测试文件复制到你的 ArticleCitations 项目文件夹，即包含 ArticleCitations.vcxproj 文件的文件夹。

取决于你的 VC++ 2017 版本，你可能看不到任何向导。相反，将自动创建一个包含四个文件的新项目：stdafx.h、stdafx.cpp、targetver.h 和 ArticleCitations.cpp。如果是这种情况，请在“解决方案资源管理器”（视图 ➤ 解决方案资源管理器）中选择这些文件并将其删除。

使用“调试”➤“开始调试”运行应用程序，并首先指定 paper1.txt 文件来测试程序。它应该正确读取文件并将结果输出到控制台。然后，测试 paper2.txt。调试器将中断执行，并显示类似于图 27-2 的消息。

![](img/824a9160aaa61f71870f6e44ff1591b0_993_0.png)

图 27-2

这会立即显示发生崩溃的行。如果你只看到反汇编代码，请在反汇编代码的任意位置右键单击，然后选择“转到源代码”。你现在可以通过将鼠标悬停在变量名称上来检查变量。如果你将鼠标悬停在 src 上，你会注意到 mNumCitations 是 -1。原因和修复方法与前面的示例完全相同。

你可以通过检查调用堆栈（“调试”➤“窗口”➤“调用堆栈”）得出相同的结论。在此调用堆栈中，你需要找到第一行包含你编写的代码。如图 27-3 所示。

![](img/824a9160aaa61f71870f6e44ff1591b0_993_1.png)

图 27-3

与 GDB 一样，你会发现问题出在 copy() 中。你可以双击调用堆栈窗口中的该行，跳转到代码中的正确位置。

与其将鼠标悬停在变量上以检查其值，你还可以使用“调试”➤“窗口”➤“自动”窗口，该窗口显示变量列表。图 27-4 显示了此列表，其中 src 变量已展开以显示其数据成员。从此窗口，你还可以看到 mNumCitations 是 -1。

![](img/824a9160aaa61f71870f6e44ff1591b0_994_0.png)

图 27-4

## 从 ArticleCitations 示例中汲取的教训

你可能会倾向于忽略此示例，认为它太小，不足以代表实际调试。尽管有错误的代码不长，但你编写的许多类即使在大型项目中也不会大很多。想象一下，如果你在将此示例与项目其余部分集成之前没有彻底测试它。如果这些错误后来出现，你和其他工程师将不得不花更多时间缩小问题范围，然后才能像这里所示那样对其进行调试。此外，本示例中显示的技术适用于所有调试，无论规模大小。

## 摘要

本章最重要的概念是调试的基本定律：编码时避免错误，但在代码中为错误做计划。编程的现实是错误会出现。如果你正确地为程序做好了准备，包括错误日志、调试跟踪和断言，那么实际调试将容易得多。

除了这些技术，本章还介绍了调试错误的具体方法。实际调试时最重要的规则是重现问题。然后，你可以使用符号调试器或基于日志的调试来追踪根本原因。内存错误尤其困难，占旧版 C++ 代码中大多数错误。本章描述了内存错误的各种类别及其症状，并展示了程序中调试错误的示例。

调试是一项难以掌握的技能。要将你的 C++ 技能提升到专业水平，你需要大量练习调试。

