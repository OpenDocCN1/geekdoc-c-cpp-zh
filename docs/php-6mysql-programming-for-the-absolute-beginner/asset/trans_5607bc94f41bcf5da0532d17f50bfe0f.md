

```
<head>
<title>$quizName</title>
<style type = "text/css">
ol ol {
border-bottom: 1px solid black;
}

ol ol li {
list-style-type: upperAlpha;
}
</style>
</head>
<body>

HERE;

//get the quiz data
$problems = split("\n", $quizData);
$htData .= <<<HERE

<h1>$quizName</h1>

<form action = "gradeQuiz.php"
method = "post">
<fieldset>
<label>Name</label>
<input type = "text"
name = "student" />

<ol>

HERE;
$questionNumber = 1;

foreach ($problems as $currentProblem){
list($question, $answerA, $answerB, $answerC, $answerD, $correct) =
explode("::", $currentProblem);
$htData .= <<<HERE
```

```
<li>
$question
<ol>
<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "A" />
$answerA
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "B" />
$answerB
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "C" />
$answerC
</li>

<li>
<input type = "radio"
       name = "quest[$questionNumber]"
       value = "D" />
$answerD
</li>
</ol>
</li>

HERE;
$questionNumber++;
```

```
} // end foreach
$htData .= <<<HERE
</ol>

<input type = "hidden"
       name = "quizName"
       value = "$quizName" />

<input type = "submit"
       value = "submit quiz" />

</fieldset>
</form>
</body>
</html>
```

```
HERE;

//print $htData;
return $htData;
} // end buildHTML
```

此函数所需的大部分关键信息都存储在 $quizData 中。$quizData 的每一行存储一个问题，因此我使用 split() 函数将 $quizData 分解为名为 $problems 的数组。foreach 循环逐个处理每个问题。每个问题包含一系列值，通过 split() 和 list() 的组合将其分解为一系列标量变量。

在 foreach 循环中，我还添加了打印当前问题信息所需的 HTML 代码。请仔细查看单选按钮的代码。根据你的 HTML 经验，作为一组工作的单选按钮应当都具有相同的名称。我通过将它们都命名为 quest[$questionNumber] 来实现这一点。$questionNumber 变量包含当前问题编号，该值在写入 HTML 代码之前被插入。问题编号 1 有四个名为 quest[1] 的不同单选按钮。gradeQuiz 程序将其视为名为 $quest 的数组。请记住，单选按钮的工作原理是仅发送当前选定的组中按钮关联的值，因此你会得到一个名为 $quest 的数组，每个问题一个值。每个值都是用户指示的响应。

在 HTML 末尾，我添加了测验名称（作为隐藏字段）和提交按钮。

## 参加测验

完成所有这些工作的目的是拥有一组用户可以参加的测验，因此有一个程序来展示测验是件好事。实际上，由于测验保存为 HTML 页面，你可以简单地提供一个测验链接就万事大吉了，但我想要更多的安全性。我想要能够将我的测验文件存储在正常的 public_html 文件空间之外，并具有基本的密码保护，以便在测验准备好之前人们不会参加测验。（在准备好让人们参加测验之前，我不会发布密码。）此外，我可以通过简单更改密码来轻松“关闭”测验。

takeQuiz 页面的唯一真正工作是检查用户密码与指定测试的密码是否匹配，并相应地允许访问测验。

```php
<?php
//takeQuiz.php
//given a quiz file, prints out that quiz
//no doctype, because that's embedded in HTML

//get password and filebase from form
$stakeFile = filter_input(INPUT_POST, "takeFile");
$password = filter_input(INPUT_POST, "password");

//get the password from the file
$masterFile = $stakeFile . ".mas";
$fp = fopen($masterFile, "r");
//the password is the third line, so get the first two lines, but ignore them
$dummy = fgets($fp);
$dummy = fgets($fp);
$magicWord = fgets($fp);
$magicWord = rtrim($magicWord);
fclose($fp);

if ($password == $magicWord){
    $htmlFile = $stakeFile . ".html";
    //print out the page if the user got the password right
    readFile($htmlFile);
} else {
    print <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

```
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Builder</title>
<link rel = "stylesheet"
      type = "text/css"
      href = "quiz.css" />
</head>
<body>
<p class = "error">
Incorrect Password.<br />
You must have a password in order to take this quiz.
</p>
</body>
</html>
```

```
HERE;
} // end if
?>
```

与测试关联的密码存储在测试文件中，因此一旦我知道用户想要参加哪个测试，我就可以打开该文件并提取密码。密码存储在文件的第三行。对于顺序访问文件，访问它的唯一方法是将前两行加载到一个名为 $dummy 的虚拟变量中，然后将密码加载到名为 $magicWord 的变量中。如果用户指示的密码与 $magicWord 匹配，我使用 readFile() 函数将测验 HTML 页面的内容发送到浏览器。否则，我发送一条指示密码不正确的消息。

![](img/0491b556bd59d854a92ff3f00714cc3a_266_0.png)

这是一个设置更多安全性的绝佳位置。在该系统的生产版本中，我会记录每次访问的日志文件，因此我知道是否有人在一秒钟内从同一台机器上尝试访问我的系统 1,000 次（这是某种自动化攻击的确切迹象）或其他恶意行为。我还可以检查，稍后提交页面时，它是否来自最初请求文件的同一台计算机。我还可以检查请求和提交时间，以拒绝超出我设定的时间限制的测验。

## 评分测验

这种系统的一个优势是能够为用户提供即时反馈。一旦用户单击提交按钮，gradeQuiz.php 程序就会自动评分测验，并为管理员存储结果日志。

### 打开文件

gradeQuiz 程序（与该系统中的所有程序一样）依赖文件来完成所有重要工作。在此情况下，该程序使用主文件获取测验的答案键，并写入日志文件。

```php
<?php
//retrieve data from form
$student = filter_input(INPUT_POST, "student");
$QuizName = filter_input(INPUT_POST, "quizName");
$quest = $_REQUEST["quest"];

print <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Grade for $quizName, $student</title>
<link rel = "stylesheet"
type = "text/css"
href = "quiz.css" />
</head>
<body>

<h1>Grade for $quizName, $student</h1>
HERE;
//open up the correct master file for reading
$fileBase = str_replace(" ", "_", $quizName);
$masFile = $fileBase . ".mas";
$msfp = fopen($masFile, "r");
```

```
$logFile = $fileBase . ".log";

//the first three lines are name, instructor's email, and password
$quizName = fgets($msfp);
$quizEmail = fgets($msfp);
$quizPwd = fgets($msfp);
```

主文件以只读方式打开。前三行不重要，但我必须读取它们才能访问测验数据。

### 创建答案键

我首先从主文件生成答案键，遍历文件中的每个问题并提取其中的所有普通变量（尽管我只关心 $correct 变量）。然后我将 $correct 值存储在名为 $key 的数组中。循环结束时，$key 数组包含每个测验问题的正确答案。

```
//step through the questions building an answer key
$numCorrect = 0;
$questionNumber = 1;
while (!feof($msfp)){
    $currentProblem = fgets($msfp);

list($question, $answerA, $answerB, $answerC, $answerD, $correct) =
    split(":", $currentProblem);
$key[$questionNumber] = $correct;
$questionNumber++;
} // end while
fclose($msfp);
```

### 检查用户的响应

用户的响应来自 HTML 表单，形式为名为 $quest 的数组。正确答案在名为 $key 的数组中。要评分测试，我同时遍历这两个数组，将用户的响应与正确答案进行比较。每当这些值相同时，用户就答对了一个问题。当值不同时，或者测试本身存在问题时，用户答错了；不要排除这种可能性。不幸的是，对此你无能为力，因为测试作者负责确保测试正确。不过，你可以通过提供一个更好的编辑器来改善这种情况，该编辑器可以确保测试格式正确，并且每个问题都有已注册的答案。

