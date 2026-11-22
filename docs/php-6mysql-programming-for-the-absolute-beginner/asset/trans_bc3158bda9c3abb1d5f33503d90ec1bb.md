

任何字符串中的字符数。我可以使用 strlen($theWord) - 1 来计算需要的字母数量。这个被砍掉首字母的新单词存储在 $restOfWord 变量中。

## 使用 strstr() 在一个字符串中搜索另一个字符串

下一个任务是确定单词的首字符是否为元音。你可以采用多种方法解决这个问题，但也许最简单的是使用搜索函数。我创建了一个包含所有元音的字符串 ("aeiouAEIOU")，然后搜索了元音字符串中 $firstLetter 变量的存在。

strstr() 函数非常适合这项任务。它接受两个参数：你要查找的字符串（在在线文档中被赋予可爱的名称 haystack）和你要搜索的字符串（the needle）。

要在字符串常量 "aeiouAEIOU" 中搜索 $firstLetter 变量的值，我使用了以下代码行：

```
if (strstr("aeiouAEIOU", $firstLetter)){
```

如果在 haystack 中未找到 needle，strstr() 函数返回值 FALSE。如果找到了 needle，它返回 needle 在 haystack 参数中的位置。在此例中，我真正关心的只是 $firstLetter 是否在变量列表中被找到。如果是，那么它就是元音，这将改变我修改单词的方式。

## 使用连接运算符

在 PHP 中，大多数时候你可以使用字符串插值来组合字符串值。但是，有时你需要一个正式的操作来组合字符串。将两个字符串合并的过程称为连接。（我喜欢简单的想法有复杂的名称。）句号 (.) 是 PHP 的连接运算符。

如果猪拉丁语中的单词以元音开头，它应该以字符串 "way" 结尾。我使用了字符串连接来实现这一点：

```
$newWord = $theWord . "way";
```

当单词以辅音开头时，创建新单词的公式稍微复杂一些，但仍然通过字符串连接来完成：

```
$newWord = $restOfWord . $firstLetter . "ay";
```

![](img/0491b556bd59d854a92ff3f00714cc3a_199_0.png)

测试表明，使用连接方法构建字符串比插值快得多。如果速度是个问题，你可能希望使用字符串连接而不是字符串插值。

## 完成 PIGIFY 程序

创建新单词后，我将其和一个尾随空格添加到了 $newPhrase 变量中。当 foreach 循环执行完毕后，$newPhrase 包含原始短语的猪拉丁语翻译。

## 在字符和 ASCII 值之间转换

虽然在 pigify 程序中不是必需的，但单词搜索程序需要能够随机生成一个字符。我通过随机生成一个 ASCII 值并将该数字转换为相应的字符来实现这一点。（ASCII 是计算机内存中用于将字符存储为二进制数字的代码。）ord() 函数在此情况下很有用。大写字母在 ASCII 中由 65 到 90 之间的数字表示。

要获取一个随机大写字母，我可以使用以下代码：

```
$theNumber = rand(65, 90);
$theLetter = chr($theNumber);
```

![](img/0491b556bd59d854a92ff3f00714cc3a_200_0.png)

PHP6 最重要的特性之一是对一种称为 Unicode 的 ASCII 增强版的支持。Unicode 标准允许以多种世界语言创建文本，并且是 PHP 的受欢迎的补充。对于这本入门书，我将使用英文 UTF-8 形式的 Unicode，它在功能上等同于旧的 ASCII 标准。

## 返回单词搜索创建器

单词搜索程序存储在三个文件中。首先，用户将单词列表和谜题信息输入到 HTML 页面中。该页面调用主程序 wordFind_find.php，该程序分析单词列表、创建谜题并将其打印出来。最后，用户有机会打印一个答案密钥，它是由一个简单的 PHP 程序创建的。

## 从用户处获取谜题数据

wordFind.html 页面是用户进入单词查找系统的入口。该页面是一个带有多个基本元素的标准 XHTML 表单：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Puzzle Maker</title>
<link rel = "stylesheet"
type = "text/css"
href = "wordfind.css" />
</head>
<body>
<h1>Word Puzzle Maker</h1>
<form action = "wordfind.php"
method = "post">
<fieldset>
<label>puzzle name:</label>
<input type = "text"
name = "name"
value = "My Word Find" />
<label>height:</label>
<input type = "text"
name = "height"
value = "10"
size = "5" />
<label>width:</label>
<input type = "text"
name = "width"
value = "10"
size = "5" />
<label>Word List:</label>
<textarea rows="10" cols="60" name = "wordList"></textarea>
<p>Please enter one word per row, no spaces</p>
<button type="submit">
make puzzle
</button>
</fieldset>
</form>
</body>
</html>
```

表单的 action 属性指向 wordfind.php 程序，这是系统中的主程序。我使用 post 方法将数据发送到程序，因为我预计会向程序发送大字符串。get 方法只允许向服务器发送少量数据，因为该信息被编码到 URL 中。

表单为谜题名称、高度和宽度提供了基本文本框。这些数据决定了谜题的构建方式。wordlist 文本区域预计将容纳一个单词列表，这些单词将创建谜题。

## 设置响应页面

wordFind 系统中大部分工作都在 wordFind.php 页面中完成。该程序有一小部分 HTML 来设置场景，但该文件的绝大部分由 PHP 代码组成。

```
<?php session_start() ?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Word Find Puzzle</title>
<link rel = "stylesheet"
    type = "text/css"
    href = "wordFind.css" />

</head>

<body>

<?php
// word Find
// by Andy Harris, 2008
// for PHP6/MySQL programming for the Absolute Beginner.
// Generates a word search puzzle based on a word list
// entered by user. User can also specify the size of
// the puzzle and print out an answer key if desired
```

请注意代码开头的注释。由于此程序的代码比本书中你见过的大多数程序要复杂一些，我决定更仔细地对其进行注释。我在这里的注释基本上概述了此程序的计划。

在程序中添加注释是个非常好的主意，这样你可以更容易地确定它们的作用。当你离开代码几天之后，你会惊讶地发现自己对自己的代码理解得多么少。良好的注释可以使代码维护容易得多，并使其他人以后更容易修改和改进你的程序。

## 使用空数据集

在程序的生产版本中，我不期望 PHP 代码在没有 HTML 页面的情况下被调用，因此我放置了一个指向正确页面的链接。如果你在没有 HTML 的情况下直接运行 PHP 页面，用户将看到指向原始页面的链接，而不是错误消息。

```
//check for a word list
if (!filter_has_var(INPUT_POST, "wordList")) {
print <<< HERE
<p>
This program is meant to be run from the
<a href = "wordFind.html">wordFind</a>
page.
</p>
HERE;
} else {
```

## 构建程序的主逻辑

程序的主逻辑首先从用户的表单中检索单词列表和谜题参数。然后它尝试将列表转换为数组。这种文本分析有时称为解析。

然后程序反复尝试构建棋盘，直到成功。一旦程序成功创建了棋盘，它就会创建答案密钥，并使用 addFools() 函数添加随机字母。最后，程序打印完成的谜题。

```
} else {
//get puzzle data from HTML form
$boardData = array(
"width" => filter_input(INPUT_POST, "width"),
"height" => filter_input(INPUT_POST, "height"),
"name" => filter_input(INPUT_POST, "name")
);
```

//try to get a word list from user input

