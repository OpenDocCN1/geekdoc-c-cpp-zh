

return 语句停止函数的执行。如果其后跟一个值，则该值返回给调用者。如果 return 语句后未指定值，或者函数没有 return 语句，则函数退出，返回的值为 undefined。

## 8.4.4 输入对话框

我们可以使用已经见过的表单控件来实现精美的用户界面。但有时你希望弹出一个对话框来询问用户信息或通知重要事件。在这些情况下，你可能希望使用 JavaScript 内置的对话框函数。我们已经见过 alert 函数，它会弹出一个消息对话框。

为了在上述示例中获取用户输入，我们必须使用第二种弹出框：提示框。prompt 函数接受两个参数：一个字符串消息和一个默认初始值。第二个参数是可选的；事实上，我们经常省略它，以便框的初始文本为空。与警告框不同，提示框有两个按钮：OK 和 Cancel。如果用户按 OK 或按 Enter，prompt 函数返回对话框文本框中的字符串。（如果未输入文本，则返回空字符串。）如果按 Cancel 或用户按 Escape 键，则无论文本框中的文本如何，prompt 函数都返回 null。

| 函数 | prompt("message") prompt("message", "default value") |
| 描述 | 在弹出框中提示用户输入一个值 |
| 返回 | 用户输入的字符串，如果用户取消则为 null |

```
var year = prompt("Please enter your birth year.");
```

![](img/b9238616310716971170a44e5b96fc70_337_0.png)

### 示例 8.53 提示框

Web 程序员通常希望做的一件事是确认用户操作，例如确认用户确实打算提交刚刚输入的信息。这可以使用第三种输入对话框来完成：确认框。confirm 函数用于与用户验证某事。该框有两个按钮：OK 和 Cancel。如果用户按 OK，confirm 返回 true。如果用户按 Cancel，函数返回 false。

| 函数 | confirm("message") |
| 描述 | 确认用户的决定 |
| 返回 | 如果用户单击 OK 则为 true，如果用户单击 Cancel 则为 false |

在示例 8.54 中，如果用户单击 OK 按钮，则假设的函数 closeAccount 执行。否则，不会进入 if 语句的语句块，函数不会被调用。

### 示例 8.54 确认框

```
if (confirm("Are you sure?")) {
    closeAccount();
}
```

![](img/b9238616310716971170a44e5b96fc70_338_0.png)

## 自我检查

- 18. 在以下代码的标记点处，变量 a、b、c、d 和 e 的值是什么？

```
var a = 1;
b = 2;
var c = 3;
function f() {
    a = 4;
    var c = 5;
    var d = 6;
    e = 6;
}
f(); // call the f function
// marked point, here
```

- 19. 编写代码构建一个包含 3 个元素的新数组：你的名、中间名和姓。

- 20. slice 和 splice 方法对数组做什么？它们有何不同？

- 21. 以下代码执行后数组中包含哪些元素？

```
var a = ["Stef", "Amit"];
a.push("Brian");
a.unshift("Morgan");
a.pop();
a.shift();
a.sort();
a.splice(1, 0, "Victoria");
```

- 22. 编写一个函数，接受一个字符串作为参数，如果该字符串是回文（正反读一样），则弹出一条消息。

- 23. 编写一个函数，接受一个华氏温度并将其转换为（返回）摄氏温度。

## 8.5 案例研究：猜单词游戏

在本节中，我们将构建一个由 JavaScript 驱动的网页来玩猜单词游戏。在这个游戏中，计算机随机选择一个单词，玩家通过猜测字母来尝试猜出单词。最初，玩家看到一系列代表单词字母的空格。每次玩家猜测一个确实出现在单词中的字母时，该字母的每个出现位置都会被揭示。如果玩家猜测一个不出现在单词中的字母，则屏幕上会画出一个绞刑人的身体部位。先画头，然后是身体、左臂、右臂、左腿和右腿。如果玩家猜错了六个字母，则会画出完整的绞刑人，玩家输掉游戏。如果玩家在不犯 6 次错误的情况下猜出单词的所有字母，则玩家赢得游戏。图 8.14 显示了我们页面在游戏中期的预期外观。

![](img/b9238616310716971170a44e5b96fc70_339_0.png)

### 图 8.14 猜单词页面预期外观

页面本身将使用 HTML/CSS 编写，但所有各种行为和用户交互都必须使用 JavaScript 完成。这个页面很复杂，不容易编码，因此我们应该遵循逐步过程来实现它。以下是我们解决这个问题的建议步骤：

- 1. 设置初始 HTML 和 CSS 代码。
- 2. 在 JavaScript 中实现新游戏行为，以便我们可以按下新游戏按钮，并在页面上看到一个充满空格 \_ 字符的单词出现。
- 3. 实现行为，以便用户可以猜测字母并在页面上显示猜测。
- 4. 确定给定字母是否在单词中找到；编写代码处理每种情况。
- 5. 为游戏添加润色，例如能够玩多局游戏、防止用户重复猜测同一个字母等等。

## 8.5.1 初始化 HTML/CSS 代码

页面主体中有几个主要元素。有一个绞刑人的图像，随着游戏进行会变化以显示不同的图像。我们有 7 个 GIF 图像，代表绞刑人的各种状态。图 8.15 显示了其中几张图像。初始空绞刑人是 hangman6.gif，意味着玩家还剩 6 次猜测。完全形成的“死亡”绞刑人是 hangman0.gif，意味着玩家还剩 0 次猜测。

![](img/b9238616310716971170a44e5b96fc70_340_0.png)

![](img/b9238616310716971170a44e5b96fc70_340_1.png)

![](img/b9238616310716971170a44e5b96fc70_340_2.png)

### 图 8.15 猜单词图像

页面上有一个区域显示隐藏单词的当前状态以及哪些字母可见；我们将此称为“提示”区域。由于我们需要 JavaScript 来显示正确的单词提示，目前我们只需在此处放置初始文本“Press New Game to play!”。我们需要一个文本框和一个按钮来输入和提交猜测。文本框的 size 和 maxlength 将为 1，因为用户只能输入单个字母。示例 8.55 显示了完整的初始 HTML 代码及其在浏览器中的外观。

```
<!DOCTYPE HTML>
<html>
<head>
<title>Hangman</title>
</head>
<body>
<div><img src="hangman6.gif" alt="hangman" /></div>
<div id="clue">Press New Game to play!</div>
<div>
<input type="text" size="1" maxlength="1" />
<button>Guess</button>
</div>
<div id="newgamearea"><button>New Game</button></div>
</body>
</html>
```

![](img/b9238616310716971170a44e5b96fc70_340_3.png)

### 示例 8.55 猜单词初始 HTML 代码

我们还将添加一些 CSS 来让页面看起来不那么单调。我们将页面内容居中，并为单词提示设置较大的 Courier 字体和一些内边距。示例 8.56 显示了完整的 CSS 代码和更新后的页面外观。

```
<link href="hangman.css" type="text/css" rel="stylesheet" />
```

```
body {
 text-align: center;
}
#clue {
 font-family: monospace;
 font-size: 2em;
 padding: 1em;
}
#newgamearea {
 margin-top: 2em;
}
```

![](img/b9238616310716971170a44e5b96fc70_341_0.png)

### 示例 8.56 猜单词初始 CSS 代码

到目前为止，页面毫无生气，玩家无法玩游戏。我们将在下一部分实现。

## 8.5.2 使用 JavaScript 选择单词

现在让我们编写一些初始代码来随机选择一个单词并在页面上显示该单词。我们将使用 JavaScript 来完成此操作。首先，我们将在 HTML 页面的头部添加一行，将页面链接到 JavaScript 文件：

```
<script src="hangman.js" type="text/javascript"></script>
```

当用户单击新游戏按钮时应选择随机单词；让我们决定此代码将位于名为 newgame 的函数中。我们在新游戏按钮上指定一个 onclick 处理程序来调用此（尚未编写）函数。

