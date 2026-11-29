

```php
for ($row = 1; $row <= 2; $row++) {
    for ($col = 1; $col <= 6; $col++) {
?>
    <img src="vocab.jpg" alt="vocab guy" />
<?php
    }
?>
<br />
<?php
}
?>
```

另外，页面的前十行（head 部分、body 的开始部分以及一级标题）与 index.php 中的完全相同。当我们有像这样包含大量相同 HTML 文本的页面时，消除冗余的优雅方法是将重复代码放入单独的文件中，并使用 include 函数将该文件包含到两个页面中，如前面本章所述。这个共享文件（我们将其命名为 top.html）的内容如示例 5.83 所示。

### 示例 5.83 共享文件 top.html

可以从 index.php 和 word.php 中删除重复内容，并替换为：
include("top.html");

## 显示每日单词

现在让我们来处理棘手的部分：读取并显示每日单词。让我们为此创建另一个名为 read_random_word 的新函数。该函数必须从文件中获取一个随机单词，并在页面上显示其定义。它将执行以下步骤：

- 使用 file 函数读取文件的行。每行包含一个单词及其定义。
- 使用 rand 函数随机选择其中一行。
- 使用 explode 拆分行的制表符分隔标记（单词、词性、定义）。
- 使用 list 函数将这些标记存储到变量中。
- 返回 HTML 模式，并在 blockquote 标签中将标记作为输出显示。

示例 5.84 显示了实现每个步骤的函数代码。

```php
<?php
include("top.html");
$WORDS_FILENAME = "words.txt";

# reads a random word line from disk and displays its text
function read_random_word() {
global $WORDS_FILENAME;
$lines = file($WORDS_FILENAME);
$random_index = rand(0, count($lines) - 1);
$random_line = $lines[$random_index];
$tokens = explode("\t", $random_line);
list($word, $part, $definition) = $tokens;
?>

<blockquote>
<p>
<?= $word ?> -
<span class="partofspeech"><?= $part ?></span>. <br />
<?= $definition ?>
</p>
</blockquote>

<?php
}
?>
```

### 示例 5.84 读取随机词汇单词的函数

word.php 中带有 ??? 的部分现在可以替换为对我们新函数的调用。

```php
<p>Your word of the day is:</p>
<?php
read_random_word();
?>
```

我们基本完成了；现在让我们向 CSS 文件添加另一个样式，以使单词的词性显示为等宽字体的 span。

```css
.partofspeech {
 font-family: monospace;
 font-weight: bold;
}
```

## 5.5.3 最终文件内容

在讨论过的所有更改之后，我们得到了示例 5.85 到示例 5.88 中所示的最终四个页面文件。这些文件，加上 vocab.jpg 图像和 words.txt 输入文件，构成了整个完成的两页网站。

```php
<?php
include("top.html");
$HIT_COUNTER_FILENAME = "hits.txt";

# Reads hit count from disk, increments/writes it, and returns it.
function hit_counter() {
    global $HIT_COUNTER_FILENAME;
    if (file_exists($HIT_COUNTER_FILENAME)) {
        $hits = file_get_contents($HIT_COUNTER_FILENAME);
    } else {
        $hits = 0;
    }
    $hits++;
    file_put_contents($HIT_COUNTER_FILENAME, $hits);
    return $hits;
}
?>
<p>Welcome to Jessica's GRE vocab word of the day page! Each time
you visit, a random word and its definition will be shown.</p>
<p><a href="word.php">See my word of the day!</a></p>
<p>This page has been accessed <?= hit_counter() ?> times.</p>
</body>
</html>
```

### 示例 5.85 index.php 的最终内容

```html
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
```

### 示例 5.86 top.html 的最终内容

```css
blockquote {
    font-style: italic;
}
body {
    padding: 1em 1em;
    font-family: Garamond, serif;
    font-size: 14pt;
}
.partofspeech {
    font-family: monospace;
    font-weight: bold;
}
```

### 示例 5.87 word.css 的最终内容

```php
<?php
include("top.html");
$WORDS_FILENAME = "words.txt";

# reads a random word line from disk and displays its text
function read_random_word() {
    global $WORDS_FILENAME;
    $lines = file($WORDS_FILENAME);
    $random_index = rand(0, count($lines) - 1);
    $random_line = $lines[$random_index];
    $tokens = explode("\t", $random_line);
    list($word, $part_of_speech, $definition) = $tokens;
    ?><blockquote>
<p><?= $word ?> -
<span class="partofspeech"><?= $part ?></span>. <br />
<?= $definition ?>
</p>
</blockquote>
<?php
}
?>
<div>
<?php
for ($row = 1; $row <= 2; $row++) {
    for ($col = 1; $col <= 6; $col++) {
        ?><img src="vocab.jpg" alt="vocab guy" />
        <?php
    }
    <br />
    <?php
}
?>
</div>
<p>Your word of the day is:</p>
<?php
read_random_word();
?>
</body>
</html>
```

### 示例 5.88 word.php 的最终内容

## 章节总结

- PHP 是一种免费、动态、弱类型的过程式编程语言，用于编写在 Web 服务器上执行的程序。
- 当客户端从服务器请求 PHP 文件时，服务器读取程序文件并执行它。程序的输出随后通过网络发送回客户端。
- PHP 包含 int、float、boolean、string、array、object 和 NULL 类型。PHP 会根据需要在类型之间进行转换，并且在混合类型时通常会做“正确的事”。
- 变量的值可以直接注入字符串；这称为解释字符串。
- PHP 可以将任何值用作布尔测试；等于 0、空字符串、NULL 或空数组的值被视为“假值”，所有其他值都被视为“真值”。
- PHP 支持标准控制语句，如 if/else、for 和 while，以及一种特殊的 foreach 循环，用于遍历数组的内容。
- PHP 代码可以嵌入到 HTML 页面中。这提供了更无缝、更易读的源代码，并帮助您避免输出 HTML 文本的混乱 print 语句。
- 表达式块对于将单个表达式的结果嵌入页面很有用。
- PHP 允许您通过将代码放入函数中，并使用 include 函数将整个文件相互包含，来减少冗余。
- PHP 有一种强大的数组类型，用于存储可调整大小的索引元素集合。该语言具有许多用于搜索、排序、拆分和连接以及以其他方式操作数组的函数。
- PHP 具有用于读取和写入文件及目录的简单函数，例如 file_get_contents、file 和 scandir。
- PHP 可以创建带有构造函数、字段和方法的对象类，就像许多面向对象的语言一样。
- PHP 对象使用 $this 引用来引用自己的字段和方法。

## 参考资料

- PHP 主页：http://www.php.net/
- 类型：http://www.php.net/manual/en/language.types.php
- 运算符：http://www.php.net/manual/en/language.operators.php
- 表达式：http://www.php.net/manual/en/language.expressions.php
- 数学函数：http://www.php.net/manual/en/ref.math.php
- 字符串函数：http://www.php.net/strings
- 控制语句：http://www.php.net/if
- 数组函数：http://www.php.net/manual/en/ref.array.php
- 文件系统函数：http://www.php.net/manual/en/ref.filesystem.php
- W3Schools PHP 教程：http://www.w3schools.com/PHP/
- 实用 PHP 编程：http://budzailla.com/phpwiki/（免费在线 PHP 书籍）
- PHP Cookbook：http://commons.oreilly.com/wiki/index.php/PHP_Cookbook
- PHP 安全指南：http://phpsec.org/php-security-guide.pdf
- PHP 服务器设置：http://php.net/manual/en/ini.core.php
- 编程语言与胡须：
  - a) http://blogs.msdn.com/b/.../archive/2008/04/28/computer-languages-and-facial-hair-take-two.aspx
- words.txt 输入文件：http://www.webstepbook.com/words.txt
- Xdebug 主页：http://xdebug.org/
- PHP.net 类和对象：http://php.net/manual/en/language.oop5.php

