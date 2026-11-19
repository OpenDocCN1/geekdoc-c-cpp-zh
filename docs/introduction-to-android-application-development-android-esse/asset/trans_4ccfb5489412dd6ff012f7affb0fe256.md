

## 提取方法

现在你已准备好使用第二个工具。按照以下步骤提取方法：

- 1. 选择第一个代码块中的所有五行代码。
- 2. 右键单击并选择“重构 > 提取 > 方法”（或在 Windows 上按 Ctrl+Alt+M，在 Mac 上按 Command+Alt+M）。
- 3. 为方法命名，选择可见性级别，选择要包含的参数，选择参数类型，然后为参数变量输入名称，最后单击“确定”并观察奇迹发生。

默认情况下，新方法位于当前方法下方。如果其他代码块实际上是相同的（即其他块中的语句顺序完全相同），类型也全部相同，以此类推，它们也将被替换为对该新方法的调用。你可以在“提取方法”对话框中显示的其他出现次数计数中看到这一点。如果该计数与你预期的不符，请检查代码是否完全遵循相同的模式。现在，你应该拥有类似于以下内容的代码：

```
addTextToRowWithValues(newRow, scoreUserName, textColor, textSize);
```

使用此代码比使用原始代码更容易，而且几乎不需要输入即可创建！如果重构前有十个实例，使用这个有用的 Android Studio 功能，你已经节省了大量时间。

## 重新组织代码

有时，重构代码不足以使其整洁且易于阅读。在开发复杂的 Activity 过程中，你可能会发现文件中散布着许多嵌入式类和方法。一个快速的 Android Studio 技巧可以解救你。在编辑器中打开相关文件，突出显示你想要移动的代码。

只需单击并拖动你突出显示的代码，直接在编辑器中将其放置在你希望出现的位置。你是否有一个仅从某个类调用但对所有类可用的方法？只需将其拖入该类即可。你甚至可以通过选择、拖动然后释放，在编辑器中跨文件拖动突出显示的代码。此外，你还可以在拖动所选内容到所需位置时按住 Ctrl 键来复制代码。

## 使用意图操作

“意图操作”功能——通过将鼠标悬停在可能有问题的代码上并单击 Alt+Enter，或单击相关代码行左侧的灯泡图标即可访问——不仅用于修复可能的问题。它会弹出一个菜单，列出可对突出显示的代码执行的各种任务，并显示可能生效的更改。一个有用的意图操作——提取字符串资源——是一种意图操作，允许你从代码中的字符串字面量提取字符串资源，并将其快速移动到 Android 字符串资源文件中，代码会自动更新以使用该字符串资源。考虑一下“提取字符串资源”将如何应用于以下两行代码：

```
Log.v(DEBUG_TAG, "something happened");
String otherString = "This is a string literal";
```

更新后的 Java 代码如下所示：

```
Log.v(DEBUG_TAG, getString(R.string.something_happened));
String otherString = getString(R.string.string_literal);
```

并且这些条目已添加到字符串资源文件中：

```
<string name="something_happened">Something happened</string>
<string name="string_literal">This is a string literal</string>
```

该过程还会弹出一个对话框，用于自定义字符串名称并指示它应出现在哪个备用资源文件中（如果有）。

“意图操作”功能可用于布局文件，提供许多 Android 特定选项来执行提取尺寸和字符串等任务。

## 提供 Javadoc 风格的文档

常规代码注释很有用（只要做得正确）。Javadoc 风格的注释会出现在代码补全对话框和其他位置，因此更加有用。要快速为方法或类添加 Javadoc 风格的注释，只需输入 /**，然后按 Enter 或 Return 键，将出现一个 Javadoc 风格的注释块，其中已列出关联的参数和返回属性。

## 解决神秘的构建错误

偶尔，你可能会发现 Android Studio 发现了构建错误，而片刻之前却没有。在这种情况下，你可以尝试几个快速的 Android Studio 技巧。

第一个方法是，如果对 Gradle 脚本进行了任何更改，请尝试同步项目以刷新依赖项。只需右键单击项目并选择“同步‘MyApp’”或按 Ctrl+Alt+Y。这可能会直接解决问题，或者显示错误消息，帮助你调试构建项目时出了什么问题。

你可以尝试的另一种方法是运行“清理项目”命令。Android Studio 在项目上运行 make 命令，然后重建项目。

## 摘要

在本附录中，你学习了利用 Android Studio 提供的许多强大功能的有用提示和技巧。你学习了组织 Android Studio IDE 的许多提示。你还学习了为应用程序编写 Java 代码的有用技巧。Android Studio 的众多功能使开发 Android 应用程序成为一种愉快的体验。

## 测验问题

- 1. 判断题：可以在 Android Studio 内使用源代码控制。
- 2. 在 Android Studio 中最大化编辑器窗口的键盘快捷键是什么？
- 3. 描述如何同时查看两个源文件窗口。
- 4. 判断题：在 Android Studio 中不可能在两个不同的窗口中查看同一文件的两个不同部分。
- 5. 重新格式化 Java 代码的键盘快捷键是什么？
- 6. 提取变量的键盘快捷键是什么？
- 7. 使用意图操作的键盘快捷键是什么？

## 练习

- 1. 练习使用本附录中提到的各种键盘快捷键。
- 2. 使用 Android Studio 或 IntelliJ IDEA 文档或互联网，发现至少一个本附录中未提及的用于 Android 开发的其他有用键盘快捷键。
- 3. 练习重新排列 Android Studio 中的各种 UI 元素，直到你对自己的布局感到满意为止。

## 参考资料和更多信息

- Android 工具：“Android Studio 概览”：http://d.android.com/tools/studio/index.html
- Android 工具：“Android Studio 技巧和窍门”：http://d.android.com/tools/studio-tips.html
- IntelliJ IDEA 帮助：“快速入门”：https://www.jetbrains.com/idea/help/intellij-idea-quick-start-guide.html
- IntelliJ IDEA 帮助：“不可错过的键盘快捷键”：https://www.jetbrains.com/idea/help/keyboard-shortcuts-you-cannot-miss.html
- Oracle Java SE 文档：“如何为 Javadoc 工具编写文档注释”：http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html

## 快速入门：Android 模拟器

Android SDK 提供的最有用的工具是模拟器。开发者使用模拟器为各种硬件快速开发 Android 应用程序。本快速入门并非模拟器命令的完整文档，而是旨在帮助你快速上手常见任务。有关功能和命令的完整列表，请参阅 Android SDK 提供的模拟器文档。

Android 模拟器与 Android Studio 集成，或可通过命令行说明访问。模拟器也可在 Android SDK 的 tools/ 子目录中找到，你可以将其作为独立进程启动。启动模拟器的最佳方式是使用 Android 虚拟设备管理器。本附录重点介绍如何使用随 Android Studio 提供的模拟器和 Android 虚拟设备管理器。

## 模拟现实：模拟器的用途

Android 模拟器（参见图 B.1）模拟了应用程序运行的真实设备环境。作为开发者，你可以配置模拟器，使其与你计划部署应用程序的设备高度相似。

以下是有效使用模拟器的一些提示：

- 你可以使用键盘命令轻松与模拟器交互。
- 模拟器窗口内的鼠标单击有效，滚动和拖动也有效。键盘箭头按钮也有效。不要忘记侧面按钮，例如音量控制——这些也有效。
- 如果你的计算机有 Internet 连接，你的模拟器也有。浏览器有效。你可以使用 F8 键切换网络。
- 不同的 Android 平台版本在模拟器上显示略有不同的底层用户体验（Android 操作系统的基础）。例如，旧版平台目标具有基本的主屏幕，并使用应用程序抽屉来存储已安装的应用程序，而较新的平台版本（如 Android Marshmallow 及更高版本）则使用更简洁的控件。模拟器使用基本用户界面，该界面经常被制造商和运营商覆盖或更换皮肤。

