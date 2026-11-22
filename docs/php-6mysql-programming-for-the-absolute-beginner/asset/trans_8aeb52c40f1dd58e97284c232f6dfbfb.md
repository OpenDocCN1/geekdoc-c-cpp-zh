

## 响应查询

关联响应的代码很有趣，因为它花费大量精力来构建花哨的关联数组。一旦数组创建完成，使用起来就非常容易了。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Distance Calculator</title>
</head>
<body>
<h1>Distance Calculator</h1>
<?php
//create arrays
$indy = array (
"Indianapolis" => 0,
"New York" => 648,
"Tokyo" => 6476,
"London" => 4000
);
$ny = array (
"Indianapolis" =>648,
"New York" => 0,
"Tokyo" => 6760,
"London" => 3470
);
$tokyo = array (
"Indianapolis" => 6476,
"New York" => 6760,
"Tokyo" => 0,
"London" => 5956
);
$london = array (
"Indianapolis" => 4000,
"New York" => 3470,
"Tokyo" => 5956,
"London" => 0
);

//set up master array
$distance = array (
"Indianapolis" => $indy,
"New York" => $ny,
"Tokyo" => $tokyo,
"London" => $london
);
$cityA = filter_input(INPUT_POST, "cityA");
$cityB = filter_input(INPUT_POST, "cityB");
$result = $distance[$cityA][$cityB];
print "<h3>The distance between $cityA and $cityB is $result miles.</h3>";
?>
</body>
</html>
```

## 构建二维关联数组

构建二维数组的基本方法是相同的，无论它是普通数组还是使用关联索引。本质上，你将每一行作为一个数组，然后构建一个现有数组的数组。在传统数组中，索引是自动创建的。关联数组的开发稍微复杂一些，因为你需要为每个值指定键。例如，查看用于生成 $indy 数组的代码：

```php
$indy = array (
"Indianapolis" => 0,
"New York" => 648,
"Tokyo" => 6476,
"London" => 4000
);
```

在数组中，我使用城市名称作为索引。每个索引的值指的是从当前城市（印第安纳波利斯）到特定目的地的距离。从印第安纳波利斯到印第安纳波利斯的距离是 0，从印第安纳波利斯到纽约的距离是 648，以此类推。

我为每个城市创建了一个关联数组，并将这些关联数组放在一起，形成一种超级关联数组：

```php
//set up master array
$distance = array (
"Indianapolis" => $indy,
"New York" => $ny,
"Tokyo" => $tokyo,
"London" => $london
);
```

这个新数组也是一个关联数组，但它的每个索引都指向一个距离数组。

## 从二维关联数组获取数据

一旦二维数组构建完成，使用起来就非常容易。城市名称本身被用作索引，因此不需要单独的数组来保存城市名称。一旦从表单中提取城市名称，数据就可以用两行代码输出：

```php
$cityA = filter_input(INPUT_POST, "cityA");
$cityB = filter_input(INPUT_POST, "cityB");
```

```php
$result = $distance[$cityA][$cityB];
print "<h3>The distance between $cityA and $cityB is $result miles.</h3>";
```

![](img/0491b556bd59d854a92ff3f00714cc3a_194_0.png)

你可以将关联数组和普通数组结合使用。可以有一个关联数组列表并将它们放在一个普通数组中，或者反之亦然。PHP 的数组处理功能允许对数据结构进行惊人程度的控制。

## 操作字符串值

本章开头介绍的单词搜索程序使用数组来实现一些功能，但仅靠数组不足以处理该程序所需的任务。单词搜索程序利用许多特殊的字符串操作函数来广泛处理文本值。PHP 拥有大量的字符串函数，使你能够惊人地折叠、处理和操纵字符串值。

## 使用猪拉丁语翻译器演示字符串操作

作为描述字符串操作函数的背景，请考虑图 5.10 和 5.11 中展示的程序。该程序允许用户在文本框中输入短语，并将其转换为一种伪拉丁文。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_0.png)

图 5.10 piglify 程序允许用户在文本区域中输入一些文本。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_1.png)

图 5.11 该程序将不朽的散文翻译成更加荒谬的荒诞内容。

![](img/0491b556bd59d854a92ff3f00714cc3a_195_2.png)

如果你不熟悉猪拉丁语，那是一个愚蠢的儿童游戏。基本上，你取每个单词的第一个字母，将其移到单词末尾，并加上 ay。如果单词以元音开头，只需在单词末尾加上 way。

piglify 程序使用许多字符串函数来操纵文本：

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Pig Latin Generator</title>
</head>
<body>
<h1>Pig Latin Generator</h1>
<?php

if (!filter_has_var(INPUT_POST, "inputString")){
print <<<HERE
<form action = ""
method = "post">
<fieldset>
<textarea name = "inputString"
rows = "20"
cols = "40"></textarea>
<input type = "submit"
value = "piglify" />
</fieldset>
</form>

HERE;
} else {
//there is a value, so we'll deal with it

$inputString = filter_input(INPUT_POST, "inputString");
$newPhrase = "";
//break phrase into array
$words = split(" ", $inputString);
foreach ($words as $theWord){
$theWord = rtrim($theWord);
$firstletter = substr($theWord, 0, 1);
$restOfWord = substr($theWord, 1, strlen($theWord)-1);
//print "$firstletter) $restOfWord <br />\n";

if (strstr("aeiouAEIOU", $firstletter)){
//it's a vowel
$newWord = $theWord . "way";
} else {
//it's a consonant
$newWord = $restOfWord . $firstLetter . "ay";
} // end if
$newPhrase = $newPhrase . $newWord . " ";
} // end foreach
print "<p>$newPhrase</p>\n";
} // end if
?>
</body>
</html>
```

## 构建表单

该程序使用 PHP 页面来创建输入表单并直接响应输入。它首先查找 $inputString 变量是否存在。当用户第一次访问页面时，该变量不存在。在这种情况下，程序构建相应的 HTML 页面并等待用户输入。用户点击提交按钮后，程序会再次运行，但这次 $inputString 变量有一个值。程序的其余部分使用字符串操作函数来创建输入字符串的猪拉丁语版本。

## 使用 split() 函数将字符串拆分为数组

piglify 的首要任务之一是将来自用户的整个字符串拆分为单个单词。PHP 提供了一些用于此目的的有趣函数。split() 函数接受一个字符串，并根据某种分隔符或分隔字符将其拆分为数组。split() 函数接受两个参数。第一个参数是分隔符，第二个参数是要拆分的字符串。

我希望每个单词都是数组中的不同元素，因此我使用空格 (" ") 作为分隔符。以下行获取 $inputString 变量并将其拆分为名为 $words 的数组。每个单词都是一个新的数组元素。

```php
$words = split(" ", $inputString);
```

一旦 $words 数组构建完成，我就使用 foreach 循环遍历它。我将每个单词暂时存储在数组中的 $theWord 变量里。

## 使用 rtrim() 修剪字符串

有时当你将字符串拆分为数组时，每个数组元素末尾仍然带有分隔字符。在 piglify 游戏中，每个单词末尾都有一个空格，这可能会在以后造成一些问题。PHP 提供了一个名为 rtrim() 的函数，它会自动从字符串末尾删除空格、制表符、换行符和其他空白字符。我使用 rtrim() 函数清理 split() 操作留下的任何尾随空格，并将结果返回到 $theWord。

```php
$theWord = rtrim($theWord);
```

![](img/0491b556bd59d854a92ff3f00714cc3a_198_0.png)

除了 rtrim()，PHP 还有 ltrim()，它从字符串开头修剪多余的空白字符，以及 trim()，它清理字符串两端。此外，还有 trim 命令的变体，允许你指定确切要删除的字符。

## 使用 substr() 查找子字符串

算法的行为取决于每个单词的第一个字符。我需要知道除第一个字符外的单词其余部分。substr() 函数用于获取字符串的一部分。它需要三个参数。

- 你想从中获取片段的字符串
- 你想从哪个字符开始（通常从 0 开始）
- 你想提取多少个字符

我用这一行获取了单词的第一个字母：

```php
$firstLetter = substr($theWord, 0, 1);
```

它从 $theWord 的开头（位置 0）获取一个字母。我将该值存储在 $firstLetter 变量中。

获取单词的其余部分并不复杂得多：

```php
$restOfWord = substr($theWord, 1, strlen($theWord) - 1);
```

再次，我需要从 $theWord 中提取值。这次我从字符 1（人类会称之为第二个字符）开始。我不知道直接要获取多少个字符，但我可以计算出来。我应该获取比单词中字符总数少一个字符。strlen() 函数非常适合此操作，因为它返回
