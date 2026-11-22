

以写入模式打开文件时要非常小心。如果打开一个已存在的文件进行写入访问，PHP 会创建一个新文件并覆盖并销毁旧文件的内容。

## 现实世界中

"r+" 和 "w+" 修饰符用于另一种文件访问形式，称为随机访问，它允许同时读写同一文件。虽然这是一个非常有用的工具，但我不会在本书中花太多时间讲解它。本章中的顺序访问方法足以解决简单的文件存储问题；本书其余部分描述的 XML 和关系数据库技术并不比随机访问模型更困难，并且提供了更强大的功能。

## 向文件写入

saveSonnet 程序以写入访问方式打开 sonnet76.txt 文件。如果当前目录中已存在一个文件，它将被销毁。$fp 变量存储文本文件的文件指针。完成此操作后，可以使用 fputs() 函数将数据实际写入文件。

你可能已经注意到一个趋势。大多数文件访问函数都以字母 f 开头：fopen()、fclose()、fputs()、fgets()、feof()。这一约定继承自 C 语言。它可以帮助你记住某个特定函数用于处理文件。当然，PHP 中以 f 开头的每条语句不一定都是文件函数（foreach 是个很好的例子），但 PHP 中大多数以 f 开头的函数名都是文件处理命令。

fputs() 函数需要两个参数。第一个是文件指针，它告诉 PHP 将数据写入到何处。第二个参数是要写入文件的文本。

## 关闭文件

fclose() 函数告诉系统，你的程序已完成对文件的操作，应该将其关闭。

驱动器系统比计算机内存慢得多，并且需要很长时间才能加速。因此，当程序遇到 fputs() 命令时，它并不总是立即将数据保存到磁盘上的文件中。相反，它将数据添加到一个特殊的内存缓冲区中，只有当缓冲区中有足够的数据或程序遇到 fclose() 命令时，才将数据写入物理磁盘。这就是为什么关闭文件很重要。如果程序在没有遇到 fclose() 语句的情况下结束，PHP 应该会自动为你关闭文件，但本应发生的事情和实际发生的事情往往是两码事。

## 从驱动器系统加载文件

你可以从文件系统中检索信息。如果使用 "r" 访问修饰符打开文件，可以从文件中读取信息。

## 介绍 loadSonnet.php 程序

如图 6.6 所示的 loadSonnet.php 程序加载由 saveSonnet.php 保存的十四行诗，并以配得上大师作品的方式显示它。

![](img/0491b556bd59d854a92ff3f00714cc3a_231_0.png)

**图 6.6**
文件已从驱动器系统加载，并使用层叠样式表（CSS）技巧进行了一些美化。

loadSonnet 程序的代码如下：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>LoadSonnet</title>
<style type = "text/css">
body{
background-color: darkred;
color: white;
font-family: "Brush Script MT", script;
font-size: 1.5em;
text-align: center;
}
</style>

</head>
<body>
<div>
<?php
$fp = fopen("sonnet76.txt", "r");

//first line is title
$line = fgets($fp);
print "<h1>$line</h1>\n";

//print rest of sonnet
while (!feof($fp)){
$line = fgets($fp);
print "$line <br />\n";
} // end while

fclose($fp);

?>
</div>
</body>
</html>
```

## 使用 CSS 美化输出

CSS 样式是改善文本外观的最佳方式。通过设置一个简单的样式表，我可以在不更改文本的情况下快速改善十四行诗的外观。请特别注意，我如何指定多种字体，以防用户系统上未安装我偏好的字体。

## 使用“r”访问修饰符

要从文件中读取，必须通过以“r”访问方式打开该文件来获取文件指针。如果文件不存在，你将得到 FALSE 结果，而不是文件指针。

你可以打开 Internet 上任何位置的文件进行读取访问。如果将 URL 作为文件名提供，可以像读取本地文件一样读取 URL。但是，不能打开 URL 文件进行输出。

我使用 fopen() 命令和“r”访问修饰符打开了 sonnet76.txt，并再次将得到的整数复制到 $fp 文件指针变量中。

## 使用 feof() 检查文件末尾

当从文件中读取数据时，你的程序通常不知道文件长度。fgets() 命令用于从文件中获取数据，一次读取文件的一行。由于在读取文件之前无法确定文件中有多少行，PHP 提供了一个名为 feof() 的特殊函数，它代表文件末尾（显然是由冗余部门命名的）。

如果文件中还有更多数据行，此函数返回 FALSE。当程序到达数据文件末尾时，它返回 TRUE。大多数读取文件数据时，你会使用一个 while 循环，只要 feof() 为假就继续。设置此循环的最简单方法是使用如下语句：

```
while (!feof($fp)){
```

feof() 函数需要一个文件指针作为其唯一参数。

## 使用 fgets() 从文件读取数据

fgets() 函数从文件中获取一行数据，将该值作为字符串返回，并将一个特殊指针移动到文件的下一行。通常，此函数在循环内部调用，直到 feof() 为 TRUE。

## 将文件读入数组

将文件加载到内存中的数组中进行处理通常很有用。你经常会发现自己需要对数组的每一行执行某些操作。PHP 提供了一些功能来简化此类操作。cartoonifier.php 程序演示了一种在不使用文件指针的情况下操作整个文件的方法。

## 介绍 cartoonifier.php 程序

如图 6.7 所示的 cartoonifier.php 程序是对高级服务器技术的一种真正严肃且重要的应用。

该程序将整个十四行诗加载到数组中，逐行处理，并通过执行查找和替换操作将其转换为一种独特的卡通方言。

![](img/0491b556bd59d854a92ff3f00714cc3a_234_0.png)

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Cartoonify</title>
</head>
<body>
<div>
<?php
$fileName = "sonnet76.txt";
$sonnet = file($fileName);
$output = "";
foreach ($sonnet as $currentLine){
$currentLine = str_replace("*", "w", $currentLine);
$currentLine = str_replace("!", "w", $currentLine);
$output .= rtrim($currentLine) . "<br />\n";
} // end foreach
$output .= "You wascally wabbit!<br />\n";

print $output;

?>
</div>
</body>
</html>
```

## 使用 file() 将文件加载到数组中

一些快捷文件处理技巧不需要你创建文件指针。你可能还记得第 1 章“探索 PHP 环境”中的 readfile() 命令。该命令只是读取文件并将其回显到输出。file() 命令类似，因为它不需要文件指针。它以输入方式打开文件并返回一个数组，每个文件行占用一个数组元素。这可以使文件操作变得容易，因为你可以使用 foreach 循环逐行处理并进行修改。

![](img/0491b556bd59d854a92ff3f00714cc3a_235_0.png)

将文件读入数组很有吸引力，因为它很简单；一旦文件在内存中，你就可以快速处理它。问题出在处理非常大的文件时。计算机内存是有限的，大文件可能会导致问题。对于较大的数据文件，尝试在循环中使用 fgets() 函数的逐行方法。

## 使用 str_replace() 修改文件内容

在 foreach 循环内部，使用 str_replace() 函数将所有出现的 "*" 和 "!" 转换为字母 "w" 很简单。生成的字符串被添加到 $output 变量中，最终将其打印到屏幕上。

