

确实，在这些示例中，JSON 比 XML 简洁简单得多，以至于引发了这样一个问题：为什么还要使用 XML。需要牢记的一个因素是，目前有大量现有的 Web 服务已经以 XML 输出其数据，并且未来不太可能改变，因此了解如何处理 XML 以使用这些服务非常重要。此外，虽然 XML 是一种相当通用的数据格式，但 JSON 的格式有些以 JavaScript 为中心（尽管它可以被其他语言使用）。在 JavaScript 中使用 JSON 带来的便利，在使用其他语言环境的 JSON 时并不总是存在。JSON 还缺少 XML 中存在的一些更高级功能，例如使用架构和 DTD 轻松验证 XML 数据的能力。两种格式都有其用途，并且在当今的 Web 上被广泛使用。

## Self-Check

- 17. 什么是 JSON？JSON 和 XML 之间有哪些相似之处和不同之处？
- 18. JSON 以何种方式表示数据？为什么以这种方式表示？
- 19. 哪个 JavaScript 函数将 JSON 数据转换为等效的 JavaScript 对象？为什么这个函数比之前的 `eval` 函数更适合转换 JSON 数据？
- 20. 以下格式错误的 JSON 数据有什么问题？总共有 5 种错误。

```
messages: {
  {
    time = 1:57,
    sender = Jessica Miller,
    body = "So do we have a title for the book yet?",
  },
  {
    time = 1:58,
    sender = Marty Stepp,
    body = "I was hoping we'd use one that is a pun on my name?",
  },
}
```

对于接下来的两个问题，假设服务以以下格式返回 JSON 数据：

```
{
  "firstName": "Billy",
  "lastName": "Gates",
  "age" : 12,
  "address" : "1234 5th Street",
  "phoneNumbers": [ "888-555-1234", "888-555-5678" ]
}
```

- 21. 如果上述 JSON 数据存储在变量 `ajax.responseText` 中，请编写一行或多行 JavaScript 代码，在警告框中弹出该人的全名 Billy Gates。
- 22. 如果上述 JSON 数据存储在变量 `ajax.responseText` 中，请编写一行或多行 JavaScript 代码，在警告框中弹出该人两个电话号码的信息。

## 12.5 案例研究：动物游戏

“20 个问题”游戏是计算机科学中的一个经典问题。在这个游戏中，用户想一个物体，程序向用户提出一系列是/否问题，试图弄清楚这个物体是什么。最终计算机做出一个猜测（“你的物体是螺丝刀吗？”），用户输入猜测是否正确。在一些版本的游戏中，如果猜测错误，用户会向程序输入一个新的问题/答案对，使其在下一局游戏中更聪明。

本案例研究实现了这个游戏的一个版本，其中所有对象都是动物。用户想一种动物，计算机提出一系列是/否问题来尝试猜出该动物。你可以在 http://www.animalgame.com/ 上玩这个游戏的真实版本。（animalgame.com 的维护者 Guy Carpenter 友好地借给我们他的数据用于本项目。）图 12.7 显示了游戏的预期外观。

### 动物游戏

![](img/b9238616310716971170a44e5b96fc70_491_0.png)

图 12.7 动物游戏网页，预期外观

代表计算机要提出的问题和要做出的猜测的数据已经在我们的 Web 服务器上提供；我们只需逐个问题/猜测地获取它，并在用户玩游戏时将其显示在网页上。从概念上讲，你可以将问题和答案视为一棵树，如图 12.8 所示。

![](img/b9238616310716971170a44e5b96fc70_491_1.png)

图 12.8 动物游戏问题树

计算机要提出的每个问题都有一个 ID 号、一个问题文本字符串，以及对另外两个子节点 ID 号的引用。每个子节点分别表示如果用户说“是”和如果用户说“否”时要提出的下一个问题。最终你会到达树的底部，找到表示答案猜测的节点，例如“它是马吗？”。问题树中的这些节点没有任何子节点。

动物游戏数据可通过名为 animalgame.php 的 Web 服务访问，可用以下 URL。

```
http://webster.cs.washington.edu/animalgame.php
```

要从此服务获取数据，必须提供一个名为 nodeid 的查询参数，存储你想从数据集中检索的问题/答案的整数。树的根问题“它能飞吗？”具有特殊 ID 1。要检索此问题，你将获取以下 URL：

```
http://webster.cs.washington.edu/animalgame.php?nodeid=1
```

该服务以 XML 形式发回其数据，格式如示例 12.39 所示。整个文档具有 node 标记，在此标记内有三个相关元素：一个 question 元素，其内部文本内容是要提出的问题；一个 yes 元素，其 nodeid 属性是如果用户对当前问题回答“是”时要获取的下一个问题的 ID；以及一个 no 元素，其 nodeid 属性是如果用户对当前问题回答“否”时要获取的下一个问题的 ID。

```
<node id="1">
<question>Can it fly?</question>
<yes nodeid="13" />
<no nodeid="5" />
</node>
```

### 示例 12.39 动物游戏问题 XML

一旦用户到达树底部的最终终端节点，XML 将具有略有不同的格式，如示例 12.40 所示。整个 node 元素将仅包含一个 answer 元素，其内部文本内容是要猜测的项目。

```
<node id="23428">
<answer>God</answer>
</node>
```

### 示例 12.40 动物游戏答案 XML

以下任务集将帮助我们逐步解决这个问题：

- 1. 为页面创建初始 HTML/CSS。
- 2. 编写 JavaScript 代码以显示游戏的初始是/否问题。
- 3. 编写使用 Ajax 获取更多问题和答案的代码。
- 4. 添加润色并完成整体游戏流程。

### 12.5.1 初始 HTML/CSS 内容

重新审视图 12.7 中的预期外观截图，我们可以看到页面的主要元素包括一个显示问题的 fieldset，以及另一个带有两个“是”和“否”按钮的 fieldset，供用户对该问题作出响应。我们可以用带有标题边框 legend 的 fieldset 元素来表示每个区域。

由于我们将把各种问题的文本插入页面，我们在问题区域内创建了一个 id 为 question 的最初为空的段落。我们还分别给是/否按钮赋予了 id 值 yes 和 no，因为我们最终需要处理对这些按钮的点击。示例 12.41 显示了完整的代码及其在浏览器中的初始外观。

```
<!DOCTYPE html>
<html>
<head>
<title>The Animal Game</title>
<link href="animalgame.css" type="text/css" rel="stylesheet" />
<script src="prototype.js" type="text/javascript"></script>
<script src="animalgame.js" type="text/javascript"></script>
</head>
<body>
<h1>The Animal Game</h1>
<p>Think of an animal, then let me guess it!</p>
<div id="container">
<fieldset>
<legend>Question</legend>
<p id="question"></p>
</fieldset>
<fieldset id="answer">
<legend>Answer</legend>
<button id="yes">Yes</button>
<button id="no">No</button>
</fieldset>
</div>
</body>
</html>
```

![](img/b9238616310716971170a44e5b96fc70_493_0.png)

### 示例 12.41 动物游戏 HTML 代码

一点 CSS 将使页面外观更加悦目。我们将创建一个样式表文件 animalgame.css，将两个 fieldset 浮动为两列布局，设置一些字体和各种文本的对齐方式，等等。由于 CSS 不是本章的重点，并且这里的 CSS 内容没有我们以前没见过的东西，我们将只显示样式表代码并继续。示例 12.42 显示了 CSS 内容以及将此样式表链接到页面后页面的改进外观。

```
#answerarea {
    width: 100px;
}
body {
    font: 12pt "Century Gothic", "Helvetica", "Arial", sans-serif;
}
button {
    font-size: 20pt;
    font-weight: bold;
    margin: 15px auto;
}
#container {
    margin: auto;
    width: 520px;
}
fieldset {
    background-color: #F0F0F0;
    float: left;
    height: 150px;
    margin-right: 15px;
    text-align: center;
}
h1, p {
    text-align: center;
}
#question {
    font-size: 16pt;
    text-align: center;
    width: 300px;
}
```

### 动物游戏

想一种动物，然后让我来猜猜！

![](img/b9238616310716971170a44e5b96fc70_494_0.png)

### 示例 12.42 动物游戏 CSS 样式表

### 12.5.2 使用 Ajax 获取问题数据

到目前为止，我们的游戏实际上并没有从 XML 数据中显示任何是/否问题或答案。要做到这一点，我们需要开始处理 animalgame.js，即附加到页面的 JavaScript 代码。首先，让我们让游戏获取并显示游戏的初始问题“它能飞吗？”。

