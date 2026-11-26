

## ajaxRequest 函数

ajaxRequest 函数处理创建和发送 XMLHttpRequest 所需的所有步骤。首先，它创建 XMLHttpRequest 对象。如前所述，这需要针对旧版浏览器使用不同的命令，如果执行了错误的命令会导致错误，因此使用 try 和 catch 来创建请求。首先使用标准方法，如果出错，则尝试 ActiveX 方法。如果这也导致错误，则将 ajaxreq 变量设置为 false，以指示不支持 AJAX。

## ajaxResponse 函数

ajaxResponse 函数用作 onreadystatechange 事件处理程序。该函数首先检查 readyState 属性的值是否为 4。如果值不同，则函数不执行任何操作直接返回。

接下来，它检查 status 属性的值是否为 200，这表示请求成功。如果是，则运行 ajaxCallBack 变量中存储的函数。如果不是，则在警告框中显示错误消息。

## 使用该库

要使用此库，请执行以下步骤：

- 1. 将库文件另存为 ajax.js，放在与 HTML 文档和脚本相同的文件夹中。
- 2. 使用 <script src> 标签在文档中包含该脚本。它应包含在任何使用其功能的其他脚本之前。
- 3. 在脚本中，创建一个在请求完成时调用的函数，并将 ajaxCallBack 变量设置为该函数。
- 4. 调用 ajaxRequest() 函数。其参数是服务器端程序或文件的文件名。（此库仅支持 GET 请求，因此无需指定方法。）
- 5. 当请求成功完成时，将调用在 ajaxCallBack 中指定的函数，全局变量 ajaxreq 将在其 responseXML 和 responseText 属性中存储数据。

本章剩下的两个示例将使用此库来创建 AJAX 应用程序。

## 使用该库创建 AJAX 测验

既然你有了可重用的 AJAX 库，就可以使用它来创建利用远程脚本的 JavaScript 应用程序。此示例在页面上显示测验问题并提示你输入答案。

此示例不是将问题包含在脚本中，而是从服务器上的 XML 文件读取测验问题和答案，以演示 AJAX。

### HTML 文件

此示例的 HTML 非常简单。它定义了一个带有 Answer 字段和 Submit 按钮的简单表单，以及一些供脚本使用的挂钩。此示例的 HTML 如清单 24.2 所示。

### 清单 24.2 测验示例的 HTML 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Ajax Quiz Test</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>Ajax Quiz Example</h1>
<form method="post" action="">
<p><input type="button" value="Start the Quiz" id="startq" /></p>
<p><strong>Question:</strong>
<span id="question"></span></p>
<p><strong>Answer:</strong>
<input type="text" name="answer" id="answer" /></p>
<p><input type="button" value="Submit Answer" id="submit" /></p>
</form>
<script type="text/javascript" src="quiz.js"></script>
</body>
</html>
```

此 HTML 文件包含以下元素：

- <head> 部分中的 <script> 标签包含你在上一节中从 ajax.js 文件创建的 AJAX 库。

> 注意
> 与本书中的大多数脚本不同，此示例需要 Web 服务器。由于浏览器对远程脚本的安全限制，它无法在本地计算机上运行。

- `<body>` 部分中的 `<script>` 标签包含 `quiz.js` 文件，该文件将包含测验脚本。
- `<span id="question">` 标签为脚本插入问题设置了位置。
- id 值为 "answer" 的文本字段是用户回答问题的位置。
- id 值为 "submit" 的按钮将提交答案。
- id 值为 "startq" 的按钮将开始测验。

此时，你可以将文件放在 Web 服务器上并通过 URL 访问来测试 HTML 文档，但按钮在添加 XML 和 JavaScript 文件之前将无法工作，如接下来两节中所述。

### XML 文件

测验的 XML 文件如清单 24.3 所示。我已在其中填入了一些 JavaScript 问题，但它可以轻松地调整为其他用途。

### 清单 24.3 包含测验问题和答案的 XML 文件

```
<?xml version="1.0" ?>
<questions>
<q>What DOM object contains URL information for the window?</q>
<a>Location</a>
<q>Which method of the document object finds the
object for an element?</q>
<a>getElementById</a>
<q>If you declare a variable outside a function,
is it global or local?</q>
<a>global</a>
<q>What is the formal standard for the JavaScript language
called?</q>
<a>ECMAScript</a>
</questions>
```

`<questions>` 标签包围整个文件，每个问题和答案都包围在 `<q>` 和 `<a>` 标签中。请记住，这是 XML 而不是 HTML——这些不是标准 HTML 标签，而是为此示例创建的标签。由于此文件仅由你的脚本使用，因此不需要遵循标准格式。

要使用此文件，请将其另存为 questions.xml，放在与 HTML 文档相同的文件夹中。它将由你在下一节中创建的脚本加载。

当然，对于这么小的测验，你可以将问题和答案存储在 JavaScript 数组中来简化事情。但想象一下一个包含数千个问题的大型测验，或者从数据库中提取问题的服务器端程序，甚至是包含不同测验供选择的上百个不同文件，你就能看出使用单独 XML 文件的好处了。

### JavaScript 文件

由于你有单独的库来处理发出 AJAX 请求和接收响应的复杂性，此示例的脚本只需处理测验本身的操作。清单 24.4 显示了此示例的 JavaScript 文件。

### 清单 24.4 测验示例的 JavaScript 文件

```
// global variable qn is the current question number
var qn=0;
// load the questions from the XML file
function getQuestions() {
    obj=ajaxGetElementsById("question");
    obj.firstChild.nodeValue=("Please wait");
    ajaxCallback = nextQuestion;
    ajaxRequest("questions.xml");
}
// display the next question
function nextQuestion() {
    questions = ajaxreq.responseXML.getElementsByTagName("q");
    obj=document.getElementById("question");
    if (qn < questions.length) {
        q = questions[qn].firstChild.nodeValue;
        obj.firstChild.nodeValue=q;
    } else {
        obj.firstChild.nodeValue="no more questions";
    }
}
// check the user's answer
function checkAnswer() {
    answers = ajaxreq.responseXML.getElementsByTagName("a");
    a = answers[qn].firstChild.nodeValue;
    answerfield = document.getElementById("answer");
    if (a == answerfield.value) {
        alert("Correct!");
    } else {
        alert("Incorrect. The correct answer is: " + a);
LISTING 24.4 Continued
}
qn = qn + 1;
answerfield.value="";
nextQuestion();
}
// Set up the event handlers for the buttons
obj=document.getElementsById('start');
obj.onclick=getQuestions;
ans=document.getElementById('submit');
ans.onclick=checkAnswer;
```

此脚本包含以下内容：

- 第一个 var 语句定义一个全局变量 qn，用于跟踪当前显示的问题。它最初设置为零，用于第一个问题。
- 当用户单击 Start Quiz 按钮时，将调用 getQuestions() 函数。该函数使用 AJAX 库请求 questions.xml 文件的内容。它将 ajaxCallback 变量设置为 nextQuestion() 函数。
- 当 AJAX 请求完成时，将调用 nextQuestion() 函数。该函数在 responseXML 属性上使用 getElementsByTagName() 方法来查找所有问题（<q> 标签）并将其存储在 questions 数组中。
- 当用户提交答案时，将调用 checkAnswer() 函数。它使用 getElementsByTagName() 将答案（<a> 标签）存储在 answers 数组中，然后将当前问题的答案与用户的答案进行比较，并显示警告指示是否正确。
- 此函数之后的脚本命令设置两个事件处理程序。一个将 getQuestions() 函数附加到 Start Quiz 按钮以设置测验；另一个将 checkAnswer() 函数附加到 Submit 按钮。

### 测试测验

要尝试此示例，你需要将所有四个文件放在同一文件夹中：ajax.js（AJAX 库）、quiz.js（测验函数）、questions.xml（问题）和 HTML 文档。除了 HTML 文档外，所有文件都需要具有正确的文件名才能正常工作。另外，请记住，由于使用了 AJAX，此示例需要 Web 服务器。

