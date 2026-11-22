

这里的关键思想是程序会运行多次。当用户首次链接到 hiUser.php 时，程序会创建一个表单。用户在表单上输入一个值，并按下提交按钮。这会导致服务器上再次运行完全相同的程序。不过，这一次，$userName 变量不为空，因此程序不会生成表单，而是使用该变量的值来生成问候语。

服务器端编程经常以这种方式工作。用户在解决特定问题时，多次连续调用同一个程序并不罕见。你通常会使用 if 和 switch 语句等分支结构，根据用户当前的活动状态来控制程序流程。

如果你使用的是非常旧版本的 PHP（早于 5.2），可能无法使用 filter_has_var()。在这种情况下，请使用 $_REQUEST 从表单中提取值，然后使用 empty() 函数来确定该变量是否有值。有关使用 $_REQUEST 技术的更多信息，请参见第 5 章。

## 响应复选框

现在你已经知道如何使用 if 结构和 filter_has_var() 函数，可以处理复选框了。请查看以下 HTML 代码：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Checkbox Demo</title>
<link rel = "stylesheet"
type = "text/css"
href = "checkDemo.css" />
</head>
<body>
<h1>Checkbox Demo</h1>
<h2>Demonstrates checkboxes</h2>
<form action = "checkDemo.php"
method = "post">
<fieldset>
<legend>What would you like with that?</legend>
<input type = "checkbox"
name = "chkFries"
value = "1.00" /><label>Fries</label>
<input type = "checkbox"
name = "chkSoda"
value = ".85" /><label>Soda</label>
<input type = "checkbox"
name = "chkShake"
value = "1.30" /><label>Shake</label>
<input type = "checkbox"
name = "chkKetchup"
value = ".05" /><label>Ketchup</label>

<button type = "submit">
place order
</button>
</fieldset>
</form>

</body>
</html>
```

此代码生成图 3.12 所示的输出。

![](img/0491b556bd59d854a92ff3f00714cc3a_100_0.png)

图 3.12
此页面包含一系列复选框。

当用户提交此表单时，它会调用 checkDemo.php，其外观如图 3.13 所示。

![](img/0491b556bd59d854a92ff3f00714cc3a_101_0.png)

复选框与其他表单元素略有不同，后者始终返回名称/值对。复选框也有名称和值，但仅在复选框被选中时，复选框变量才会发送到服务器。例如，比较图 3.12 和 3.13。你可以看到，只有两个复选框被选中。这些复选框会报告值。如果未选中复选框，则其名称和值不会报告给程序。

请查看 checkDemo.php 程序的代码，以了解其工作原理：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>checkDemo.php</title>
</head>
<body>
<?php
$total = 0;
if (filter_has_var(INPUT_POST, "chkFries")){
print "<p>You wanted fries</p> \n";
$total += filter_input(INPUT_POST, "chkFries");
}

if (filter_has_var(INPUT_POST, "chkSoda")){
print "<p>You wanted a soda</p> \n";
$total += filter_input(INPUT_POST, "chkSoda");
}

if (filter_has_var(INPUT_POST, "chkShake")){
print "<p>You wanted a shake</p> \n";
$total += filter_input(INPUT_POST, "chkShake");
}

if (filter_has_var(INPUT_POST, "chkKetchup")){
print "<p>You wanted ketchup</p> \n";
$total += filter_input(INPUT_POST, "chkKetchup");
}

print "<p>The total cost is: \${$total}</p> \n";
?>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_102_0.png)

复选框与其他表单元素略有不同。如果你尝试使用 filter_input() 读取复选框的值，而该复选框未被选中，你会得到一个错误。如果表单包含复选框，你必须先检查变量是否存在，如果存在，则对其进行处理。

程序的第一部分只是打印出预期的变量。如你所见，如果未选中复选框，则关联的变量永远不会被创建。你可以使用 filter_has_var() 函数来确定复选框是否已被选中。我汇总了所有选中复选框关联的值，以获得总计。

## 使用函数封装程序部分

你的程序很快就会变得复杂。一旦代码在编辑器中稍大于一屏，跟踪起来就会困难得多。程序员喜欢将代码分解为称为函数的较小段落，以帮助理清思路。函数就像一个微型程序，旨在把一项工作做好。请参看图 3.14 作为示例。

### 检查《这位老人》程序

歌词通常具有非常重复的特点。图 3.14 中展示的《这位老人》歌曲就是一个很好的例子。每节诗都不同，但副歌始终相同。在编写此类歌曲歌词时，你会写每一节诗，但副歌只写一次。之后，你只需写“副歌”。这与编程语言中的函数非常相似。This Old Man 程序的代码说明了这一点：

![](img/0491b556bd59d854a92ff3f00714cc3a_103_0.png)

图 3.14 这首歌具有简单的模式：诗节，副歌，诗节，副歌。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>This Old Man</title>
</head>
<body>
<h1>This Old Man</h1>
<h3>Demonstrates use of functions</h3>
<?php
verse1();
chorus();
verse2();
chorus();

function verse1(){
print <<<HERE
<p>
This old man, he played 1<br />
He played knick-knack on my thumb
</p>
HERE;
} // end verse1
}

function verse2(){
print <<<HERE
<p>
This old man, he played 2<br />
He played knick-knack on my shoe
</p>
HERE;
} // end verse2
}

function chorus(){
print <<<HERE
<p>
...with a knick-knack<br />
paddy-whack<br />
give a dog a bone<br />
this old man came rolling home<br />
</p>
HERE;
} // end chorus
}

?>
</body>
</html>
```

仔细检查此代码可以了解其工作原理。程序的主体部分非常简单：

```
verse1();
chorus();
verse2();
chorus();
```

## 创建新函数

This Old Man 代码似乎包含一些新的 PHP 函数。我先调用了 verse1() 函数，然后是 chorus() 函数，依此类推。这些新函数并非随 PHP 一起提供。相反，我将它们作为页面的一部分创建。你可以将一组指令存储为一个名称。这实际上在 PHP 中构建了一个新的临时命令，因此你可以组合简单命令来完成复杂任务。

构建函数很简单。使用关键字 function，后跟函数名和一组括号。暂时保持括号为空；你将在下一节中学习如何使用此功能。使用一对花括号 ({}) 将一系列代码行组合为一个函数。不要忘记右花括号 (}) 来结束函数定义。在函数的开始和结束之间缩进所有内容是个好习惯。

![](img/0491b556bd59d854a92ff3f00714cc3a_105_0.png)

当你查看我的代码时，你会注意到有一行我从不缩进：用于多行字符串的 HERE 标记。单词 HERE 就像一个结束引号，必须完全位于屏幕左侧，因此无法缩进。

![](img/0491b556bd59d854a92ff3f00714cc3a_105_1.png)

你可以使用任何喜欢的函数名（只要避免空格和标点符号）。不过要小心：如果你尝试定义一个已存在的函数，肯定会感到困惑。PHP 已内置大量函数。如果你在使用某个函数时遇到奇怪的问题，请查看在线帮助，了解该函数是否已存在。

chorus() 函数在此程序中特别有用，因为它可以重复使用。每次都不需要重写副歌的代码，只需调用函数即可。

## 使用参数和函数值

函数旨在独立封装。这很好，因为整个程序可能太复杂，难以理解。如果你将复杂程序分解为较小的函数，每个函数都可以设置为独立工作。当你在函数内部工作时，你不必

