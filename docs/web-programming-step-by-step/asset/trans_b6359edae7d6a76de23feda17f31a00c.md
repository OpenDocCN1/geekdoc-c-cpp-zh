

扩展到他的个人网页。该缩写最初代表 "Personal Home Page"。随后 PHP 被其他开发者采纳并扩展为今天的这种语言。在此过程中，缩写 PHP 被更改为代表 "PHP Hypertext Processor"。（没错；PHP 中的第一个 P 代表 PHP。它是一个递归缩写。）PHP 当前的网络主页是 http://www.php.net/，这是一个非常有用的网站，包含可下载的 PHP 安装程序、关于语言语法的详细文档，以及所有 PHP 类和函数的 API 规范。

![](img/b9238616310716971170a44e5b96fc70_167_0.png)

图 5.2 Rasmus Lerdorf，PHP 的创建者

PHP 是一种过程式语言，与 C 和 Perl（另一种脚本语言）有许多相似之处。PHP 是动态且弱类型的。它可用于许多流行的操作系统，例如 Windows、Mac OS X 和 Linux。PHP 在 Web 上极其流行且广泛；它目前是 Apache Web 服务器中安装最广泛的第 1 个附加模块。PHP 的简单性和广泛可用性是其最强大的两个优势，也是我们选择它作为本教材服务器端语言的两个原因。PHP 的其他优点包括完全免费、开源，并与各种服务器和架构具有广泛的兼容性。如果您想在家中进行自己的 PHP 编码和测试，PHP 也很容易安装在您自己的计算机上。（不过，有人说编程语言的成功完全取决于其创建者是否有胡须！请参阅参考文献部分，查看一些支持数据的链接。）

如果您之前已经学习过 Java、C、C++ 或类似语言，那么 PHP 的许多基本编程概念和语法对您来说会感觉很熟悉。由于本教材假设您之前学习过此类语言，我们将在本章中相对快速地介绍 PHP 的语法，除非它与您可能之前见过的内容有显著不同。

### 解释型

翻译为机器指令并即时执行，而不是提前编译。

然而，PHP 与您使用过的其他语言之间存在许多根本差异。PHP 源代码不是被编译，而是由 Web 服务器动态翻译和执行，即解释执行。PHP 的语法也比 Java 和 C 更宽松。它的数据类型更少且更松散，变量不需要声明，错误通常是静默的。

比类，因此它更多是一种过程式编程语言，而非面向对象语言。最后，与作为独立程序运行不同，大多数 PHP 代码包含在网页中，并与该页面的 HTML 内容集成。

PHP 推广了在 HTML 内容中嵌入代码的概念。因此，许多 PHP 程序看起来像 HTML 文档，只是在页面的各个地方注入了 for 循环和函数调用。

### 自我检查

- 1. 静态 Web 内容和动态 Web 内容有什么区别？哪种是 PHP 代码？
- 2. 哪台计算机运行 PHP 代码？PHP 代码在 Web 页面发送到用户计算机之前还是之后运行？
- 3. 编译型语言和解释型语言有什么区别？PHP 是哪种？

## 5.2 PHP 基本语法

示例 5.1 是我们的第一个 PHP 程序示例。其代码将保存到带有 .php 扩展名的文件中，例如 hello.php。所示输出是在用户浏览器中查看的生成网页上将出现的内容。

```
<?php
print "Hello, world!";
?>
```

你好，世界！

示例 5.1 第一个 PHP 程序

回顾本章前面的内容，服务器端程序必须通过 Apache 或 Microsoft IIS 等 Web 服务器软件查看才能看到其输出。图 5.3 中的两张截图说明了这一点。左图显示如果您从本地硬盘在浏览器中查看页面，页面的样子。右图显示通过 Web 服务器查看时同一程序的样子。

![](img/b9238616310716971170a44e5b96fc70_168_0.png)

图 5.3 在本地查看的 PHP 输出（不佳）和在服务器上查看的 PHP 输出（良好）

从技术上讲，此 PHP 程序的输出是一个 HTML 页面，其全部内容是消息 "Hello, world!"。PHP 程序的一般语法如示例 5.2 所示。

```
<?php
statements;
?>
```

示例 5.2 PHP 程序语法模板

前面的 PHP 页面在我们的浏览器中显示，但它不是一个有效的 HTML 页面。其全部内容是 "Hello, world!"，没有 <!DOCTYPE> 或 <html> 和 <body> 标签等等。我们可以插入额外的 print 语句来输出这些标签，但有一种更好的方法。PHP 最强大的功能之一是 PHP 代码可以嵌入到常规 HTML 内容中。PHP 页面一般语法的更准确描述如示例 5.3 所示。

HTML 内容

```
<?php
statements;
?>
```

HTML 内容

示例 5.3 嵌入式 PHP 内容语法模板

特殊标签 `<?php` 和 `?>` 可以被视为模式切换器。一个页面可以包含任意数量的这些 PHP 块。PHP 块外的任何代码都被视为普通 HTML 文本，但块内的任何代码都被视为 PHP 代码。当 Web 服务器在将 PHP 页面发送回您的浏览器之前进行处理时，它会查找页面中的任何 `<?php ... ?>` 块，并执行其中的 PHP 代码。这些 PHP 块的输出将插入到 HTML 中，在页面的该位置。一旦所有 PHP 块都已执行并且它们的输出已插入页面，完整的页面文本将发送回您的浏览器。

前一个 Hello World 程序的有效 HTML 版本（利用混合 PHP 和 HTML）如示例 5.4 所示。它看起来与前一个示例相同，但其输出将通过 W3C HTML 验证器。我们将在后面关于嵌入式 PHP 的部分更详细地探讨混合 PHP 与 HTML。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
<?php
print "Hello, world!";
?>
</p>
</body>
</html>
```

你好，世界！

示例 5.4 带有有效 HTML 的 PHP 程序

从样式角度来看，了解如何正确缩进与 HTML 代码混合的 PHP 代码可能有点令人困惑。我们的约定是：每次打开新 HTML 标签时（打开 `<?php` 标签时除外）增加缩进，每次打开新的 PHP 开始 { 大括号时增加缩进，并在标签结束或遇到 } 大括号时减少缩进。

### 5.2.1 print 语句

任何编程语言中最基本的任务之一是生成输出。在 PHP 中，这是通过 print 语句完成的。（还有一个 echo 语句表现相同，但我们觉得 print 更熟悉，因此我们的示例不会使用 echo。）其语法如示例 5.5 所示。示例 5.6 演示了几个 print 语句。

```
print "text";
```

示例 5.5 print 语句语法模板

与本章将展示的所有 PHP 语法一样，print 语句只有放在 PHP 块内才会执行。如果放在外面，代码本身将被显示；单词 "print" 将出现在页面上，连同要打印的文本。这可能不是您想要的。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
<?php
print "Hello, World!\n";
print "Escape \'characters\' are the same as in Java!\n";
print "You can have
line breaks in a string\n";
print 'A string can use "single-quotes". It\'s cool!';
?>
</p>
</body>
</html>
```

你好世界！转义 "字符" 与 Java 中相同！你可以在字符串中有换行 字符串可以使用 "单引号"。很酷！

示例 5.6 print 语句

查看示例 5.6 的输出时，您可能会好奇为什么所有文本都出现在同一行，尽管有几个 print 语句，每个语句末尾都有显式的 \n 换行符。请记住，PHP 代码的输出直接插入到 HTML 文本中，然后被视为 HTML 的一部分。和您回忆的那样，浏览器在页面布局 HTML 时大多会忽略空白。如果我们在浏览器中查看页面源代码，我们会看到示例 5.7 中显示的文本。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
Hello World!
Escape "characters" are the same as in Java!
You can have
line breaks in a string
A string can use "single-quotes". It's cool!
</p>
</body>
</html>
```

示例 5.7 查看 PHP 输出的源代码

如果我们希望每个字符串都出现在自己的一行上，我们就必须用某种 HTML 标签将它们包围起来以实现该效果，例如将每个放入自己的段落中，使用 <p>，插入

