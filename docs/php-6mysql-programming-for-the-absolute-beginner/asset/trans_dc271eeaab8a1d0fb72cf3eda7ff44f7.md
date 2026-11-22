

QuizMachine.php 程序的主要部分只是设置打开的 HTML 并调用一系列函数，这些函数完成所有实际工作：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>
<h1>Quiz Machine</h1>
<?php
getFiles();
showTest();
showEdit();
showLog();
```

程序首先调用 getFiles()。该函数检查一个目录并获取该目录中的文件列表。这个文件名列表在其他函数中使用。接下来的三个函数生成 HTML 表单。每个表单都包含一个从文件列表动态生成的选择列表。每个表单对应的按钮将表单提交到相应的 PHP 页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_249_0.png)

为参加测试的人制作此主页面的另一个版本。在新页面上，你甚至不显示管理选项。制作这样的页面非常简单。只需将 QuizMachine.php 程序复制到另一个文件，并删除对 showEdit() 和 showLog() 函数的调用。

## 获取文件列表

由于 QuizMachine 程序中的大部分代码都使用文件列表，因此下面所示的 getFiles() 函数负责这项重要任务。

```
function getFiles(){
//get list of all files for use in other routines

global $dirPtr, $theFiles;

chdir(".");
$dirPtr = opendir(".");
$currentFile = readdir($dirPtr);
while ($currentFile !== false){
$theFiles[] = $currentFile;
$currentFile = readdir($dirPtr);
} // end while

} // end getFiles
```

该函数首先更改文件系统，使其指向当前目录；然后程序为该目录设置一个指针变量。

![](img/0491b556bd59d854a92ff3f00714cc3a_250_0.png)

存放 PHP 程序的目录对任何人都是可见的。你可能不希望你的测试文件如此显眼。为了简化此示例，我将所有测试文件都放在与程序相同的目录中，但你可以（并且可能应该）将数据文件放在不同的目录中。你可以将所有数据文件存储在目录中网页无法访问的部分（例如，远离 public_html 结构），这样人们就无法通过浏览查看答案密钥。如果这样做，请更改系统中每个目录引用。

我创建了一个名为 theFiles 的数组，用于保存目录中的每个文件名。theFiles 变量是全局的，因此它与程序以及声明对其引用的其他函数共享。

## 显示“参加测试”列表

大多数用户不创建或编辑测验。相反，他们参加测验。要参加测试，用户必须选择一个测试并输入与之关联的密码。为了简化选择测试，showTest() 函数会获取测验目录中的所有 HTML 文件，并将它们放入选择列表中。密码放在普通密码字段中。showTest() 中的代码创建一个表单，在提交时调用 takeQuiz.php 程序：

```php
function showTest(){
//print a list of tests for user to take

global $theFiles;

//select only quiz html files
$testFiles = preg_grep("/mas/", $theFiles);

//generate the select box first
$selQuiz = " <select name = \"takeFile\">\n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selQuiz .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
}
// end foreach
$selQuiz .= " </select>\n";

print <<<HERE
<form action = "takeQuiz.php"
method = "post">

<fieldset>
<h3>Take a quiz</h3>
<label>quiz password</label>
<input type = "password"
name = "password" />

<label>quiz</label>
$selQuiz

<button type = "submit">
Take quiz
</button>
</fieldset>
</form>
HERE;
} // end showTest
```

虽然代码很长，但几乎全部是纯 HTML。PHP 部分选择 HTML 文件并将它们放入选择组中。此代码片段使用 preg_grep() 选择以 .mas 结尾的文件名，并为该文件创建一个 option 标记。

请注意，我删除了文件名中的 .mas 部分，因为我不需要它。这会使即将出现在 takeQuiz 程序中的一些代码变得复杂。

## 显示编辑列表

showEdit() 函数的工作方式与 showTest() 非常相似，列出系统的主文件。它通常会返回与 editFiles() 列表相同的列表，但我单独完成了工作，因为我希望能够独立使用这三个函数。

```php
function showEdit(){
// let user select a master file to edit

global $theFiles;
//get only quiz master files
$testFiles = preg_grep("/mas$/", $theFiles);

//generate the select box first
$selEdit = " <select name = \"editFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$selEdit .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
// add a 'new quiz' option
$selEdit .= <<<HERE
<option value = "new">
new quiz
</option>

HERE;

$selEdit .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "editQuiz.php"
    method = "post">

<fieldset>
<h3>Edit a quiz</h3>
<label>admin password</label>
<input type = "password"
    name = "password"
    value = "absolute"/>

<label>quiz</label>
$selEdit

<button type = "submit">
Edit quiz
</button>
</fieldset>
</form>
HERE;

} // end showEdit
```

showEdit() 函数与 showTest() 类似，但表单指向 editQuiz.php 程序，文件列表基于以 .mas 结尾的文件。

还有一个微妙但重要的区别：查看 select 元素的代码，你会看到一个新测验选项。如果用户选择此选项，editQuiz() 函数不会尝试将测验文件加载到内存中，而是设置一个新测验。

我出于测试目的，将密码预加载到各个密码字段中。这使得测试程序变得很容易，因为你不需要每次想要测试代码时都输入密码。当然，在将代码发布给公众之前，你会想要删除密码，否则每个运行你程序的人都将拥有管理员访问权限。

## 显示日志列表

最后一部分是为测验管理员准备的。它允许具有管理员访问权限的用户查看任何系统测验的日志。此日志显示谁参加了测试、在哪里和何时参加的，以及她的得分。当用户单击与此页面部分关联的提交按钮时，showLog.php 程序将接管。

```php
function showLog(){
//Let user choose from a list of log files
global $theFiles;
$testFiles = preg_grep("/^log\$/", $theFiles);

//generate the select box first
$sellog = " <select name = \"logFile\"> \n";
foreach ($testFiles as $myFile){
$fileBase = substr($myFile, 0, strlen($myFile) - 4);
$sellog .= <<<HERE
<option value = "$fileBase">
$fileBase
</option>
HERE;
} // end foreach
$sellog .= " </select> \n";

//edit a quiz
print <<<HERE
<form action = "showLog.php"
method = "post">

<fieldset>
<h3>View a quiz log</h3>
<label>admin password</label>
<input type = "password"
name = "password"
value = "absolute" />
<label>quiz</label>
$sellog
<button type = "submit">
View log
</button>
</fieldset>
</form>
HERE;
} // end showLog
```

我决定所有 .log 文件都以 .log 结尾，这样程序可以轻松获取日志文件列表并将其放入选择组中。请注意，日志文件列表与主文件列表不完全相同，因为只有当有人参加过测试时才会有日志文件。

## 编辑测试

为了简单起见，我决定采用一种非常简单的测试格式。测试文件的前三行包含测试名称、讲师的电子邮件地址和测试密码。测试数据本身紧随其后。每个问题占一行（尽管可以自由换行——一行由回车字符定义。问题（一个问题，后跟四个可能的答案和正确答案。冒号分隔每个元素。

> **现实世界中**
> 
> 你觉得问题格式规则太多了吗？我同意。这是存储数据的顺序文件访问格式化技术的局限性。在第 8-12 章中，你将学习不那么挑剔的方法。然而，这是一种相对容易的数据存储方式，因此我编写了程序，尽可能实际地辅助该过程。你通常希望编写程序，让用户永远不需要知道底层数据结构。更好的解决方案是创建一个表单，自动将数据存储在正确的结构中，但这可以留作章末练习。

