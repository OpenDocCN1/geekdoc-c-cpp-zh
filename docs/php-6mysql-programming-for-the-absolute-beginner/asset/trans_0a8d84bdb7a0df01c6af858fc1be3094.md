
在没有轻微强制的情况下，无法处理此类问题。你可以使用一种称为类型转换的技术来解决这个问题。

```
if ((string)$xml->title == "main"){
```

此版本的代码将 $xml->title 的值强制转换为字符串表示，以便可以正确比较。

## 对节点使用 foreach 循环

大多数时候，你会通过各种循环结构来处理 XML。由于 XML 代码由名称-值结构组成，你不会惊讶于发现关联数组特别有用。以下代码遍历一个简单的 XML 文件，并提取顶层每个标签的名称和值。

```
print "<h3>Extract as an array</h3>\n";
foreach ($xml->children() as $name => $value){
print "<b>$name:</b> $value<br />\n";
}
// end foreach
```

$xml->children() 的引用是对 $xml simpleXML 对象的 children() 方法的调用。该方法返回属于 $xml 的所有节点的数组。数组中的每个元素都是一个新的 simpleXML 对象，具有与 $xml 相同的所有方法。由于 children() 方法返回一个值数组，我可以使用 foreach 循环方便地遍历数组的每个元素。使用 foreach 循环的关联变体（在第 5 章中描述）允许访问文档的名称/值对。

每次循环时，当前标签存储在 $name 中，其关联值存储在 $value 中。这使我能够按照想要的任何格式快速打印 XML 元素中的所有数据。

## 使用 simpleXML API 操作更复杂的 XML

XMLdemo 中演示的功能足以处理 XCMS 系统中使用的极其简单的 XML 变体，但你将希望处理带有多个标签的更复杂的 XML 文件。例如，请考虑以下代码，它可用于第 6 章“使用文件”中介绍的测验程序的 XML 启用形式。

```
<?xml version="1.0" encoding="utf-8"?>
<test>
<problem type="mc">
<question>What is your name?</question>
<answerA>Roger the Shrubber</answerA>
<answerB>Galahad the pure</answerB>
<answerC>Arthur, King of the Britons</answerC>
<answerD>Brave Sir Robin</answerD>
<correct>C</correct>
</problem>
<problem type="mc">
<question>What is your quest?</question>
<answerA>I seek the holy grail</answerA>
<answerB>I'm looking for a swallow</answerB>
<answerC>I'm pinning for the fjords</answerC>
<answerD>I want to be a lumberjack</answerD>
<correct>A</correct>
</problem>
<problem type="mc">
<question>What is your favorite color?</question>
<answerA>Red</answerA>
<answerB>Green</answerB>
<answerC>Orange</answerC>
<answerD>Yellow. No, Blue!</answerD>
<correct>D</correct>
</problem>
<problem type="mc">
<question>What is your command?</question>
<answerA>I'm not to leave the room until you come and get him</answerA>
<answerB>I'm going with you</answerB>
<answerC>I'm not to let him enter the room</answerC>
<answerD>It seems daft to be guarding a guard</answerD>
<correct>A</correct>
</problem>
</test>
```

这段代码更符合大多数 XML 数据的典型特征，因为它具有多级编码。整个文档可以看作是问题节点的数组，每个问题节点可以看作是一组答案和正确答案。simpleXML API 可以轻松处理这些更复杂的文档，如图 8.6 所示的 quizReader.php 程序所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_342_0.png)

当 XML 代码稍微复杂一些时，你可能需要仔细检查原始 XML 代码以最好地解释它。一旦我认识到该文档本质上是问题数组，XML 解释就变得相对容易了。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Reader</title>
<style type = "text/css">
li {
	list-style-type: upper-alpha;
}
</style>
</head>
<body>
<?php
//quiz reader
//demonstrates working with more complex XML files

//load up a quiz file
$xml = simplexml_load_file("python.xml");

//step through quiz as associative array
foreach ($xml->children() as $problem){
    //print each question as an ordered list.
    print <<<HERE
    <h3>$problem->question</h3>
    <ol>
    <li>$problem->answerA</li>
    <li>$problem->answerB</li>
    <li>$problem->answerC</li>
    <li>$problem->answerD</li>
    </ol>
    HERE;
} // end foreach

//directly accessing a node:
print "<p> \n";
print $xml->problem[0]->question;
print "</p> \n";
?>
</body>
</html>
```

此过程可以分为以下几个步骤：

- 1. 将测验加载为 XML 数据。
- 2. 使用 foreach 循环检查 xml 的 children() 数组中的每个元素，将其视为单独的问题。在此示例中，$problem 变量不包含简单的字符串数据，而是包含自身元素的另一个节点。
- 3. 在循环内部，使用标签引用指示要显示的问题的元素。（注意，我选择不显示每个问题的答案，但如果我想，也可以显示。）

如果要显示特定元素的值，请使用数组样式语法。此行引用问题编号 0：

```
print $xml->problem[0]->question;
```

然后它会查找名为 question 的问题子元素并显示该值。如果你正在处理极其复杂的 XML 文档，可以使用这样的结构直接映射到特定元素。本质上，simpleXML 系统允许你将 XML 文档视为一组嵌套数组。这样，你可以按想要的任何详细程度访问潜在复杂的文档。

## 现实世界中的应用

你可能在以下主要情况下希望使用 XML 数据：

- 你希望为自己的信息建立更好的组织方案，但又不想处理正式的数据库系统。在这种情况下，你可以创建自己的 XML 语言并构建处理数据的程序。这就是本章中描述的 XML 用法。
- 你拥有格式化为预定义 XML 结构的 XML 数据，并希望对其进行操作。已发布 XML 标准，用于描述从虚拟现实场景和分子模型到多媒体幻灯片的所有内容。你可以使用 simpleXML（或 PHP 的其他 XML 解析器之一）的功能来操作这些现有数据，并创建自己的程序来解释它们。当然，HTML 正在迅速成为 XML 的子集（事实上，XHTML 标准只是遵循更严格 XML 标准的 HTML），因此你可以使用 XML 技巧来加载和管理 XHTML 文件。这可能有助于提取网页链接或检查网页图像。
- 你需要关系数据的替代方案。大多数数据库管理系统允许你以 XML 格式导入和导出数据。XML 是发送复杂数据（例如数据库查询结果或完整数据表）到远程程序的绝佳方式。程序员通常使用 JavaScript 或 Flash 等语言编写客户端代码，并使用服务器端程序将查询结果作为 XML 数据发送到客户端。

## 回到 XCMS

有了这些 XML 知识，你就可以使用 XML 结构对本章前面介绍的 CMS 进行改造了。我对 XCMS 的基本计划是为每个页面允许更多参数。原始 CMS（不使用 XML）允许两个参数。参数通过 post 方法直接添加到 URL 中。这很快就会变得难以管理。通过切换到 XML 格式，我可以将显示页面所需的所有参数放入 XML 文档中，然后让我的 CMS 程序从文档中提取该数据。

## 从 XML 文件中提取数据

XCMS 程序依赖于反复调用同一程序来生成页面数据。XCMS 程序与 simpleCMS 非常相似，只是它不直接从 URL 中提取参数，而是将 XML 文件名作为其单个参数，并从该文件中提取所有必要信息。

```
<?php

//XCMS
//XML-Based Simple CMS system
//Andy Harris for PHP/MySQL Adv. Beg 2nd Ed.
//NOTE: Requires simpleXML extensions in PHP 5.0!

//get an XML file or load a default
if (filter_has_var(INPUT_GET, "theXML")){
    $theXML = filter_input(INPUT_GET, "theXML");
} else {
    $theXML = "main.xml";
} //end if

//Open up XML file
$xml = simplexml_load_file($theXML);

if ( !$xml){
    print ("there was a problem opening the XML");
} else {

//include ($xml->css);
include($xml->top);

print "<div class = \"menuPanel\">\n";
include ($xml->menu);
print "</div>\n";
```
