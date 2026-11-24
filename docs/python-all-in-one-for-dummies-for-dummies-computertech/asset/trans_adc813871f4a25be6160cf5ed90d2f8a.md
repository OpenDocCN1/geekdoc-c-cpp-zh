

## 缩进计数，大有讲究

从编写代码的基本风格来看，真正让 Python 与其他语言不同的一点是，它使用缩进而不是括号和花括号之类的符号来表示代码“块”或“段”。本书不假设你熟悉其他语言，所以如果你对此不了解，也不用担心。但如果你碰巧熟悉 JavaScript 之类的语言，你就会知道，要控制“谁包含谁”，需要处理大量的括号之类的符号。例如，下面是一些 JavaScript 代码。如果你熟悉“魔法八球”玩具，可能能感觉到这个程序在做什么。但那并不重要。只需注意，这里面有大量的括号、花括号和分号：

```
document.addEventListener("DOMContentLoaded", function () { var question =
    prompt("Ask magic 8 ball a question:"); var answer = Math.floor(Math.random()
    * 8) + 1; if (answer == 1) {alert("It is certain."); else if (answer == 2)
    {alert("Outlook good."); else if (answer == 3) {alert("You may rely on
    it."); else if (answer == 4) {alert("Ask again later."); else if (answer ==
    5) {alert("Concentrate and ask again."); else if (answer == 6) {alert(
    "Reply hazy, try again."); else if (answer == 7) {alert("My reply is
    no."); else if (answer == 8) {alert("My sources say no.") else {alert
    ("That’s not a question.");alert("The end."));
```

那段代码一团糟，读起来也不愉快。我们可以通过将其拆分为多行并对其中一些行进行缩进，来稍微让阅读变得容易一些。在 JavaScript 中，这样做不是必须的，但可以这样做，以便让人类更容易阅读代码，如下所示：

```
document.addEventListener("DOMContentLoaded", function () {
    var question = prompt("Ask magic 8 ball a question");
    var answer = Math.floor(Math.random() * 8) + 1;
    if (answer == 1) {
        alert("It is certain");
    } else if (answer == 2) {
        alert("Outlook good");
    } else if (answer == 3) {
        alert("You may rely on it");
    } else if (answer == 4) {
        alert("Ask again later");
    } else if (answer == 5) {
        alert("Concentrate and ask again");
    } else if (answer == 6) {
        alert("Reply hazy, try again");
    } else if (answer == 7) {
        alert("My reply is no");
    }
    alert("My reply is no");
} else if (answer == 8) {
 alert("My sources say no")
} else {
 alert("That's not a question");
 alert("The end");
}
```

在 JavaScript 中，所有的括号和花括号都是必需的，因为它们标识代码段的开始和结束位置。为了可读性而进行的缩进是可选的。

在 Python 中，情况恰恰相反，因为 Python 不使用花括号或任何其他特殊字符来标记代码块的开始和结束。缩进本身就标记了这些位置。因此，这些缩进绝非可选——事实上它们是必需的，并且对代码的运行方式有相当大的影响。但好处是，当你阅读代码时（作为人类，而不是计算机），相对容易看出发生了什么，而且不会被大量额外的引号所分散注意力。下面是用 Python 编写的 JavaScript 代码示例：

```
import random
question = input("Ask magic 8 ball a question")
answer = random.randint(1,8)
if answer == 1:
    print("It is certain")
elif answer == 2:
    print("Outlook good")
elif answer == 3:
    print("You may rely on it")
elif answer == 4:
    print("Ask again later")
elif answer == 5:
    print("Concentrate and ask again")
elif answer == 6:
    print("Reply hazy, try again")
elif answer == 7:
    print("My reply is no")
elif answer == 8:
    print("My sources say no")
else:
    print("That's not a question")
print("The end")
```

你可能注意到，Python 代码顶部有一行以单词 import 开头。这种行在 Python 中非常常见，你将在下一节中了解原因。

## 使用 Python 模块

Python 成功的秘诀之一在于，它由一个相对简单、简洁的核心语言组成。这就是你首先需要学习的部分。除了这个核心语言之外，还有许多模块可供你免费获取并在自己的代码中使用。这些模块也是用核心语言编写的，但你不需要查看甚至不需要知道这一点，因为你可以从基本的核心语言中访问模块的所有功能。

大多数模块都是针对某种特定应用，例如科学、数字、人工智能、处理日期和时间，或者……其他任何东西。其妙处在于，其他人（可能是许多人）花了大量时间创建、测试和微调模块，这样你就不必自己做了。你只需要将想要的模块导入到自己的 .py 文件中，并按照每个模块可用文档中的说明使用模块的功能即可。

前面的示例 Magic 8 Ball 程序以这一行开头：

```
import random
```

事实证明，核心 Python 语言中没有内置用于生成随机数的功能。虽然我们可能能想出某种方法来生成，但没有必要，因为其他人已经想出了如何做到这一点，并免费提供了代码。在程序开头使用 import random 告诉程序，我们想要使用该模块的功能来生成随机数。然后，在程序后面，我们使用这一特定代码行生成 1 到 8 之间的随机数：

```
answer = random.randint(1,8)
```

使用现有模块让我免于重复造轮子，去想如何从核心语言生成随机数。而且，Python 有数以百计的免费模块，这意味着你几乎永远不需要重复造任何轮子。你只需要知道要将哪个模块导入到你的程序中即可。

现在，你可能想知道所有模块在哪里，以及在哪里可以获取它们。老实说，它们在网上随处可见。但很可能，你永远不需要去下载任何模块，因为你已经拥有了世界上所有最广泛使用的模块。之所以拥有它们，是因为它们随 Anaconda 一起提供，当你下载并安装 Anaconda 时。要亲自查看，请执行以下步骤：

- 1. 在计算机上以通常方式打开 Anaconda。
- 2. 单击左侧栏中的环境。

你看到右侧的那些东西实际上是已经安装在你计算机上的 Python 模块，随时可以按需导入和使用。（参见图 3-4。）当你向下滚动浏览名称时，你会发现你已经拥有大量模块。在右侧栏中，你甚至可以看到模块的版本。

![](img/dcee1ad8be3cf272156328b546ca6285_74_0.png)

### 图 3-4：已安装的模块。

你可能还会注意到，右侧栏中的一些版本号是彩色的，并且显示有一个箭头。这些表示可能有更新版本可供下载的模块。与编程语言一样，模块会随着作者的改进和新功能的添加而随时间和版本演变。不过，你不需要始终拥有最新版本。如果你拥有的版本工作正常，可以继续使用它。

关于 Anaconda 的许多好处之一是，为了获取最新版本，你不需要执行任何奇怪的 pip 命令，正如许多旧版 Python 教程告诉你的那样。相反，只需单击要下载的模块的箭头或版本号即可。事实上，你可以单击任意多个。然后单击右下角的应用。Anaconda 会完成所有脏活累活：查找当前模块，确定是否确实有更新版本可用，然后（如果可用）下载该版本。

当所有下载完成后，你会看到一个类似于图 3-5 所示的对话框。如果没有列出任何名称，则意味着所有选定的模块实际上都是最新的，因此你可以单击取消，然后单击左侧窗格中的主页返回到 Anaconda 的主页。另一方面，如果你确实看到在“以下包将被修改”下列出了一些名称，请单击应用以安装最新版本。

