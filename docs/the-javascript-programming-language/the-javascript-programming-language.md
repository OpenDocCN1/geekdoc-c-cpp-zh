# JavaScript 编程语言

本简短指南介绍 JavaScript™ 编程语言。它面向选修通识计算机科学课程（CS0）的学生，这些学生需要有关特定编程语言的材料，以补充语言中立的主教材。因此，我们将覆盖范围限制在 JavaScript 语言的“良好部分”[Cro08a] 子集。虽然不要求具备先前的编程经验，但本指南节奏较快，有时包含传统上不在入门阶段呈现的材料。因此，它也适合那些对该语言不熟悉但希望获得实用入门介绍的经验丰富的程序员。包含可安全跳过的进阶材料的章节用星号（*）标出。

虽然本书力求教授基本编程实践，但它归根结底是关于 JavaScript 语言的，这包括对象、函数、构造函数和原型的细节。理解一种语言的结构基础，是在该语言中有效表达所必需的。当然，我们并未忽视 JavaScript 是使 Web 浏览器更具交互性的主要语言这一事实。然而，鉴于 Web 编程只是 JavaScript 的一个应用领域，我们有意将这一主题的介绍推迟到详细涵盖大部分语言内容之后。

由于本书简洁，最好从头到尾阅读。我们首先阐述 JavaScript 语言的理由，并快速介绍几个简短的示例程序。中间章节以相当技术性的方式介绍语言的主要元素，并配以可直接运行的示例代码。最后一章探讨 JavaScript 在万维网上的使用，简要介绍 DHTML 和 Ajax。我们鼓励读者输入并运行示例代码，并完成每章末尾的许多习题。

我们确实希望，那些仅仅为了满足 JavaScript 必修课而拿起本书的读者，仍能获得继续学习计算机科学和软件工程这些有趣且有益学科所需的知识和技能。

## 图书网站

访问 http://www.jbpub.com/catalog/9780763766580 获取勘误、额外习题、解答和更多示例代码。

## 致谢

我们感谢 Loren Abrams、Hervé Franceschi 和 B. J. Johnson 的见解和评论；他们都花费了大量时间和精力，帮助我们极大地改进了本书。也感谢 Mike Megally 和 Matt Werner 向我们提供总体印象。

感谢 Mei Lyn、Aidan、Anton 和 Aila 的支持与视角。—JND

最后，Tim Anderson（组稿编辑）、Melissa Potter（编辑助理）、Amy Rose（制作总监）、Ashlee Hazeltine（制作助理）以及他们在 Jones and Bartlett 的同事，对鼓励本书并使其完成整个制作流程起到了关键作用。

## 第 1 章

## 引言

本章不是向你介绍 JavaScript，而是采用让你入门的做法。在简要讨论为什么值得学习 JavaScript 之后，我们立即开始编写和运行各种真实的 JavaScript 程序。

### 1.1 为什么选择 JavaScript？

JavaScript 是当今使用的众多编程语言之一，主要作为使网页变得“动态”或“交互”的技术而闻名。每种编程语言都有其自身的优点、特色、拥护者和批评者，所有这些都构成了学习该语言值得的理由。就 JavaScript 而言，值得学习的原因如下：

- 由于 Web 浏览器无处不在，如今几乎任何计算设备都能“开箱即用”地运行 JavaScript。无需安装、下载或设置。
- 与其他任何当前编程语言编写的程序相比，JavaScript 程序能更好地与网页内容集成，可在“纯”网页中实现可拖动对象、可滚动地图、动画和实时效果、3D 渲染等，而无需插件或扩展。

尽管人们对这种语言存在误解 [Cro01]，JavaScript 是一种极其强大 [Cro08a] 且极其流行的编程语言（有人认为它是*最*流行的语言，在

使用今天的 [Cro08b]）。在编程语言领域，流行往往会带来重要性 [Sco05]。

### 1.2 编写和运行 JavaScript

要编写和运行 JavaScript 程序，你需要以下资源：

- 一个 Web 浏览器

就这些。虽然从技术上讲，这个单一要求可能附带各种限定条件（例如，它必须是一个“现代”Web 浏览器；必须启用 JavaScript；你必须有一个“良好的”JavaScript 实现），但在本书中，我们采取乐观（但很可能）的立场：你今天使用的 Web 浏览器已经准备好并且愿意运行 JavaScript，不会遇到任何阻碍。所以，启动那个浏览器，从编写和运行 JavaScript 最简单的方式开始：浏览器自己的地址栏。

### 1.2.1 JavaScript URL

在 Web 浏览器中输入这个“地址”：

```javascript
javascript:alert("Hello world!");
```

让你的浏览器访问此地址（通常通过按 Enter 或 Return 键），你的浏览器应该会弹出一个窗口，令人惊讶的是，上面写着“Hello world!”

图 1.1 展示了这个程序在运行于不同操作系统上的两个浏览器中的样子（其他浏览器和平台看起来会非常相似）。底层网站不会影响显示——你已经要求浏览器执行一个 JavaScript 程序（alert("Hello world!");），浏览器也照做了。为了强调 Web 浏览器的普及，以及由此延伸的 JavaScript 的普及，本书中的截图会故意混合使用不同浏览器和平台。除非另有说明，本书中的一切内容都应该能在你现有的环境中正常运行。最终显示可能看起来不同，但底层行为保持一致。

### 1.2.2 JavaScript 草稿页

在单行文本框中编写 JavaScript 很快就会变得令人厌烦，因此我们开发了一个“草稿页”，让你可以更轻松地输入较长的脚本。网站 http://javascript.cs.lmu.edu/scratch 托管了这样一个草稿页的基础版本（图 1.2）。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_12_0.png)

图 1.1 Linux 上的 Firefox 和 Windows XP 上的 Chrome 中的 JavaScript “Hello world!”

![](img/8b2f777e78c0b5f77130ace12a52e3b1_12_1.png)

图 1.2 一个基础的 JavaScript 草稿页

要使用此页面，请在文本区域中输入脚本，然后点击 *运行* 按钮。对于第 1.2.1 节中的简单示例，你需要输入：

```javascript
alert("Hello world!");
```

这与你在浏览器地址栏中输入的内容完全相同，*除了* *javascript:* 前缀。该前缀不属于语言本身；它是一个标记，告诉浏览器如何解释地址文本。由于草稿页只期望并且只能正确处理 JavaScript，因此这个前缀现在不再需要。

不出所料，点击 *运行* 的结果与之前完全相同。这是因为浏览器运行的完全是同一个程序——唯一的区别在于你*如何*将该程序输入到 Web 浏览器中。

你可能想通过*输入*并运行后面这些简短示例，来稍微适应一下这个环境；我们使用的是一个基础的 JavaScript 草稿页。我们暂时不会对它们做太多解释；它们的目的不是现在教你语言，而是让你习惯输入和运行 JavaScript 代码的过程。如果你已经有一些编程经验，这些示例被选来预览 JavaScript 一些有趣而独特的方面，因此快速浏览一下它们仍然会很有用。

请记住，要完全按照所示内容输入。如果程序没有按描述运行，请重新阅读你输入的内容，确保它与这里给出的程序一致。此外，你可以随意对这些脚本进行小改动并观察结果，进行实验。

- 这个程序模拟一次掷骰子——每次运行它，你都会得到一个 1 到 6 之间的随机数：

```
alert("You rolled a " +
 (Math.floor(Math.random() * 6) + 1) + "!");
```

- 这个程序玩一个基于 1940 年代流行节目曲调的儿童版“mad libs”游戏：

```
alert("I like " +
 prompt("Please enter a city:") + " in " +
 prompt("Please enter a month:") + ", how about you?");
```

- 如果你懒得处理大小写，这个两行程序很棒：

```
alert(prompt("Enter something to shout:").toUpperCase());
alert(prompt("Shout something (all caps):").toLowerCase());
```

- 这里有一个脚本，它会运行用户输入的另一个脚本。你觉得哪一个更耐人寻味——是 JavaScript 中可以实现这一点，还是这样一个脚本竟然能这么短？

```
(new Function(prompt("Type in a script:"))());
```

请特别注意那些括号——它们必须*完全*按照所示输入。当你输入到这个程序提示框中的脚本就是程序本身时，你认为会发生什么？

### 1.2.3 JavaScript 文件

JavaScript URL 和草稿页使快速、方便地编写和试验 JavaScript 代码变得容易。然而，一旦代码被认为已经成熟可用，它们并不能处理 JavaScript 程序的*分发*和*共享*。

为了让其他用户也能使用你最新、最棒的脚本，你必须将 JavaScript 程序保存在它们自己的*文件*中。然后，Web 浏览器就可以下载这些文件并运行它们，其方式类似于运行 JavaScript URL 或 JavaScript 草稿页的内容。区别在于，Web 浏览器可以自己获取代码，而不需要直接输入（就像你在 URL 和草稿页中所做的那样）。

由于本书力求专门聚焦于作为*编程语言*的 JavaScript，而不是作为*Web 技术*的 JavaScript，我们会故意将 JavaScript 代码的分发和共享（尤其是用于 Web 浏览器应用程序）的进一步介绍推迟到第 5.2.4 节。

### 1.2.4 注释

看看下面的脚本。你注意到有什么不寻常的地方吗？（不用说，也试着输入并运行它。）

```javascript
/*
 * We'll be echoing some text more than once.
 */
var echo = function(s) {
    return s + " " + s;
};

alert(echo("pizza"));
alert(echo("money"));

// We can also echo something given by the user.
alert(echo(prompt("Type something to echo:")));
```

示例开头的 `/*` 和 `*/` 之间的块，以及靠近末尾以 `//` 开头的行，看起来不像代码——它们似乎是*通俗英语*。这是因为它们就是*通俗英语*；放在 `/*` 和 `*/` 之间的文本，以及从两个斜杠（`//`）开始到行末的任何文本，都称为*注释*。注释允许人类语言成为脚本的一部分，帮助读者更好地理解程序员的意图。当 JavaScript 看到 `/*` 时，它会跳过之后的所有内容，直到看到 `*/`。当 JavaScript 看到 `//` 时，它会忽略从那里到行末的所有内容。

在实践中，我们高度鼓励在代码中充分加入注释；无论一个人编程技术多么高超，用通俗英语（或任何你能说、读、写的语言）阅读某些内容，通常都比阅读代码更容易。当你是一个程序员团队的一员，阅读不是你编写的代码时，或者甚至当你修改自己编写但已经有一段时间没看的代码时，这一点尤其令人信服。

## 1.3 你的第一个非平凡脚本

既然我们已经建立了一些编写和运行 JavaScript 的直接机制，让我们来看一个稍微复杂一些的脚本。这里的目的是展示一个非平凡脚本是什么样子；此时你不需要理解每一行的含义。将以下内容输入到 http://javascript.cs.lmu.edu/scratch：

```javascript
// Ask the user for a phone number phrase.
var phrase = prompt("Please enter a phone number phrase:");

// Association of each letter with the number of the phone key.
var conversion = { A: 2, B: 2, C: 2, D: 3, E: 3, F: 3, G: 4,
    H: 4, I: 4, J: 5, K: 5, L: 5, M: 6, N: 6, O: 6, P: 7, Q: 7,
    R: 7, S: 7, T: 8, U: 8, V: 8, W: 9, X: 9, Y: 9, Z: 9 };

// Build up the phone number one digit at a time.
var phonenumber = "";
for (var index = 0; index < phrase.length; index++) {
    var symbol = phrase[index].toUpperCase();
    phonenumber += conversion[symbol] || symbol;
}

alert("You want to dial " + phonenumber + ".");
```

如前所述，请以绝对的精确度输入代码——完全按照所示复制。如果你不相信自己的打字，可以访问 http://javascript.cs.lmu.edu/script/phrase-to-phone，那里有一个已经“预加载”了此脚本的草稿页版本。

假设你正确输入了这个脚本，点击草稿页上的运行应该显示一个请求“Please enter a phone number phrase:”的对话框。输入一个有效的电话号码短语，例如 (800) DENTIST 或 (310) GROCERY，然后应该会出现第二个对话框，给出该短语对应的电话号码。图 1.3 展示了基于电话号码 (212) GET-CRTR 的截图序列。

逐行浏览这个脚本，即使没有先前的编程经验，也可以看出它的许多内容与其运行时的行为相对应。首先，请记住 JavaScript 会忽略注释，因为这些内容是为阅读脚本的人准备的。




![](img/8b2f777e78c0b5f77130ace12a52e3b1_16_0.png)

图 1.3 你的第一个非平凡脚本的截图，其中 (212) GET-CRTR 是要拨打的电话号码短语

那么，实际执行的第一行是以 `var phrase = prompt ...` 开头的那一行。

在 Web 浏览器中运行时，JavaScript 可以执行 `prompt`，在这种情况下，它会让 Web 浏览器显示一个对话框，要求输入要拨打的“电话号码短语”。从技术上讲，`prompt` 被称为“函数”——你将在第 3 章中了解更多关于函数的内容。

为了将电话号码短语中的字母转换为数字 0–9，会使用一个名为 `conversion` 的 JavaScript 对象。JavaScript 对象将在第 4 章中更详细地介绍；现在，只需说明 `conversion` 定义了一个可能的字母到数字“转换”列表即可。每个转换（例如，“A”对应 2，“Q”对应 7）都用逗号 (,) 分隔，字母部分和数字部分用冒号 (:) 分隔。字母出现在冒号之前，每个字母对应的数字出现在冒号之后。例如，字母“D”、“E”和“F”都对应数字 3；“T”、“U”和“V”对应数字 8；依此类推。

通过执行以 `for` 开头的代码块，脚本会遍历电话号码短语中的每个符号，确定与该符号的大写形式相对应的数字。未在 `conversion` 中列出的符号保持不转换。

`for` 代码块被称为循环，因为它会根据某些条件重复执行某些活动。在这种情况下，转换序列（花括号 `{ }` 之间的部分）会对用户输入的电话号码短语中的每个字母或符号重复执行。循环将在 2.4.4 节中更详细地讨论。

一旦短语中的每个符号都处理完毕，`alert` 就会将结果显示给用户——我们就完成了！然后脚本会将你返回到原本要查看的网页。

### 1.4 再一个非平凡脚本*

在我们继续详细了解 JavaScript 之前，这里还有另一个（可选的）脚本可以尝试。与上一个脚本一样，这个示例的目的仅仅是让你熟悉较长 JavaScript 程序的外观和感觉，而不是教授该语言的任何方面。如果你厌恶打字，该脚本可在线获取，地址为 `http://javascript.cs.lmu.edu/scratch/phone-to-phone`。

```javascript
/*
 * This function converts a digit into a random phone keypad letter
 * corresponding to that digit. No digits are not converted.
 */
var getRandomLetterFromDigit = function(digit) {
  var conversion = ["ABC", "DEF", "GHI", "JKL", "MNO", "PQRS",
                    "TUV", "WXYZ"];

  // 0 and 1 don't convert into letters.
  var possibleLetters = conversion[digit - 2];
  return possibleLetters ?
    possibleLetters[Math.floor(possibleLetters.length * Math.random())] :
    digit;
};

// Ask the user for a phone number.
var phoneNumber = prompt("Please enter a phone number:");

/*
 * A "phone number" is any sequence of digits, spaces, parentheses,
 * and dashes. The code right after "match" may look scary, but
 * is common in advanced scripts. For now, just make sure to type
 * it in exactly.
 */
if (phoneNumber.match(/[^0-9\(\)]*/g)) {
  // Build the converted phone number, one character at a time.
  var message = "";
  for (var index = 0; index < phoneNumber.length; index += 1) {
    message += getRandomLetterFromDigit(phoneNumber[index]);
  }

  alert(message + " is a possible letter equivalent of " +
        phoneNumber + ".");
} else {
  // There was at least one character that was not a digit, space,
  // parenthesis, or dash.
  alert(phoneNumber + " cannot be interpreted as a phone number.");
}
```

运行脚本时，首先会有一个请求要求你输入电话号码。输入一个有效的电话号码（脚本实际上对何为“电话号码”相当宽容）会弹出一个警告框，给出一个随机选择的、与该号码等价的字母。图 1.4 展示了基于电话号码 555-1212 的截图。

如果图中的输出与你自己屏幕上的不一样，也不用担心——请记住，电话上数字 2–9 中的每一个都对应若干可能的字母，而这个字母是由脚本随机选择的。重要的是，如果你“拨打”随机选择的电话号码短语，最终拨打的将是你输入的电话号码（图 1.4 中为 555-1212）。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_18_0.png)

**图 1.4** 你的第二个非平凡脚本的截图，其中 555-1212 是要转换的电话号码

这个脚本涉及函数（第 3 章）、对象（第 4 章）和循环（2.4.4 节），以及 JavaScript 语言的另外一些特性——有些基础，有些高级。现在，我们就先讲到这里。在继续之前，请随意尝试或修改这个脚本。

这个示例完成了我们对 JavaScript 语言的初步了解；为了让你尽快动手尝试并看到一些结果，我们采用了从示例开始但跳过一些细节的方法。其余章节将更深入地探讨语言本身，本书最后将概述如何使用 JavaScript 及其特性来创建基于 Web 的交互式应用程序。

## 本章小结

- JavaScript 是世界上最流行的编程语言。几乎每台带有 Web 浏览器（包括一些手机和嵌入式设备）的计算机都能“开箱即用”地运行它。
- 开始使用 JavaScript 编程，你只需要一个 Web 浏览器。
- 可以通过在浏览器中输入单行 javascript: URL 来执行 JavaScript，也可以使用基于浏览器的临时页面。代码一旦完成，就可以使用文件进行存储、分发和共享。
- 脚本既包含代码（表示计算机要做的事情），也包含注释（表示供这些脚本的人类读者参考的信息）。
- prompt 和 alert 函数内置于运行 JavaScript 的 Web 浏览器中，分别是向脚本用户请求信息（*输入*）和向脚本用户显示信息（*输出*）的最简单方式。

## 练习

- 1. 将以下程序 (1) 作为单行 JavaScript URL 运行，并 (2) 作为输入到临时页面或控制台中的文本运行。

```javascript
alert("Hello, " + prompt("What's your name?"));
```

- 2. 尝试使用 JavaScript URL 方法而不是临时页面来运行 1.2.2 节中给出的每个示例程序。
  - (a) 这样做可能吗？
  - (b) 第 (a) 部分的答案告诉你 JavaScript 如何处理空格以及新行或空行？

- 3. 运行以下单行脚本（记住要*完全一样*地输入它们！）并注意显示的内容。解释 alert 括号内的内容与显示内容之间的关系。
  - (a) `alert("Good night and good" + "luck.");`
  - (b) `alert(2 + 10);`
  - (c) `alert(5 > 9);`
  - (d) `alert(/* Do the right thing. */);`
  - (e) `alert(Math.sqrt(-1));`

- 4. 以下单行脚本（记住要*完全一样*地输入它！）会要求你提供一些输入，并显示一些内容：

```javascript
alert(prompt("Type something:"));
```

  - (a) 运行脚本并输入 2 + 10。显示什么？
  - (b) 运行脚本并输入 5 > 9。显示什么？
  - (c) 运行脚本并输入 Math.sqrt(-1)。显示什么？
  - (d) 运行脚本并单击*取消*按钮。显示什么？
  - (e) 简要地，用你自己的话描述脚本做了什么。

- 5. 查找 JavaScript 的 Math.random 函数返回结果的值范围。还要查找 Math.floor 的作用。你能写出一个通用的“公式”来生成大于或等于 *a* 但小于 *b* 的随机数吗？如果你想要随机整数呢？

- 6. 输入并运行此脚本，它在另一个块注释中包含一个块注释：

```javascript
/* A comment /* inside */ a comment. */
alert("Done!");
```

会发生什么（或不会发生什么）？大胆猜测一下为什么 JavaScript 会有这样的行为。

- 7. 输入并运行此脚本，它使用 + 运算符组合两个表达式：

```javascript
alert(1 + 1);
alert("1" + "1");
```

显示什么？大胆猜测一下为什么 JavaScript 会有这样的行为。

- 8. 以下脚本是练习 7 中脚本的变体；这次，用户可以选择将什么用 + 连接在一起：

```javascript
alert(prompt("First thing to add: ") + prompt("Second thing to add: "));
```

输入并运行此脚本。输入 1 和 1，以及其他组合。显示什么？这证实还是反驳了你对 + 作用的猜测？

- 9. 较老的电话，尤其是那些带有旋转拨号盘的电话，分别没有将字母 Q 和 Z 作为数字 7 和 9 的可能转换。修改第 6 页上的脚本，使其与这些较老的电话“向后兼容”。





![](img/8b2f777e78c0b5f77130ace12a52e3b1_22_0.png)

## 基础 JavaScript

既然你已经有机会运行了一些简单的 *JavaScript* 程序，我们接下来准备从技术角度审视这门语言本身的基本要素。

### 2.1 表达式

我们从表达式开始概览这门语言。*表达式* 就是会被 *求值* 的代码。让我们来求一些表达式的值：

```
2                 => 2
2 + 8.1 * 5       => 42.5
(2 + 8.1) * 5     => 50.5
9 > 4             => true
"dog" + "house"   => "doghouse"
```

表达式由 *值*（例如 `8.1`、`true` 和 `"dog"`）和 *运算符*（例如 `+`（加法）和 `*`（乘法））构成。在 *JavaScript* 中，每个值要么是

- 一个 *布尔值*（**true** 或 **false**）、
- 一个数字、
- 一个字符串、
- 特殊值 **undefined**、
- 特殊值 **null**，或者
- 一个对象。

我们会先讨论布尔值、数字和字符串。我们将在 2.3 节讨论 *undefined*，在第 4 章讨论对象和 **null**。

### 2.1.1 布尔值

布尔值 *true* 和 *false* 最常见的出现场合是 *比较* 的结果——即计算两个值是否相等（`==`）、不相等（`!=`），或以某种方式排序（`<`、`<=`、`>` 或 `>=`）的表达式。

```
7 == 5   ⇒ false  (equal to)
8 != 3   ⇒ true   (not equal to)
12 <= 12 ⇒ true   (less than or equal to)
```

JavaScript 提供了作用于布尔值的运算符，包括：

- `&&`（“与”）：当且仅当 `x` 和 `y` 都为 true 时，`x && y` 为 true。
- `||`（“或”）：当且仅当 `x` 或 `y` 中至少有一个（或两者都）为 true 时，`x || y` 为 true。
- `^`（“异或”）：当且仅当 `x` 和 `y` 中恰好有一个为 true（而非两者都）时，`x ^ y` 为 true。
- `!`（“非”）：当且仅当 `x` 为 false 时，`!x` 为 true。

下表总结了这些关系：

| x | y | x && y | x \|\| y | x ^ y | !x |
|---|---|---|---|---|---|
| true | true | true | true | false | false |
| true | false | false | true | true | false |
| false | true | false | true | true | true |
| false | false | false | false | false | true |

不要把运算符 `&&` 和 `||` 与 `&` 和 `|` 混淆；后两者在 JavaScript 应用中很少使用。同样，不要把 `===` 和 `!==` 运算符与它们的“表亲” `==` 和 `!=` 混淆 [Cro08a, p. 109]。例如，`==` 运算符会把一些你可能意想不到的东西视为相等；不过，有经验的程序员有时会觉得它们很有用。

### 2.1.2 数字

你写数字的方式基本和你想的一样：1729、3.141592 和 299792458。夹在两个数字之间的字母 E（或 e）表示“E 前面的数字乘以 10 的 E 后面数字次方”（也称为科学记数法）：

```
3.6288E6  ⇒ 3.6288 × 10^6  ⇒ 3628800
5.390E-44 ⇒ 5.390 × 10^-44
4.63e170  ⇒ 4.63 × 10^170
```

作用于数字的运算符包括 +（加法）、-（减法）、*（乘法）、/（除法）和 %（取模）。取模运算符计算除法之后的余数：

```
18 % 5        ⇒ 3
31.5 % 2.125  ⇒ 1.75
```

其他运算包括 Math.floor(x)，它产生小于或等于 x 的最大整数；Math.ceil(x)，它产生大于或等于 x 的最小整数；Math.sqrt(x)，它产生 √x；Math.pow(x, y)，它产生 x^y；以及 Math.random()，它产生 0 到 1 之间的随机数。

```
Math.floor(2.8)  ⇒ 2
Math.floor(-2.8) ⇒ -3
Math.ceil(2.8)   ⇒ 3
Math.ceil(-5)    ⇒ -5
Math.sqrt(100)   ⇒ 10
Math.pow(2.5, 4) ⇒ 39.0625
```

在 JavaScript 中（与大多数编程语言一样），数字被假定存储在计算机内存中有限的存储位置里，因此可表示的数字集合存在上限。存在一个最大的有限数字（JavaScript 中约为 1.79 × 10^308)¹，以及一个最小的有限数字（约为 -1.79 × 10^308）。任何产生大于最大有限数字（或小于最小有限数字）的值的计算，都会得到特殊值 Infinity（或 -Infinity）。

```
2E200 * 73.987E150 ⇒ Infinity
-1e309             ⇒ -Infinity
```

以数字方式表示数值不仅限制了数字的大小，也限制了它们的精度。这可能会导致一些意外：

```
12157692622039623539        ⇒ 12157692622039624000
12157692622039623539 + 1    ⇒ 12157692622039624000
1e200 === 1e200 + 1         ⇒ true
4.18e-1000                  ⇒ 0
0.1 + 0.2                   ⇒ 0.30000000000000004
0.3 === 0.1 + 0.2           ⇒ false
```

1. 准确地说，是 2^1024 - 2^972。

在实践中，你通常不会遇到这些情况，但了解它们的存在很重要！以下是一些帮助你应对的小贴士：

- 可表示的数字在零附近排列得最紧密；事实上，其中一半以上位于 -1 和 1 之间。你离 0 越远，它们就越稀疏。
- 介于 -9007199254740992 和 9007199254740992 之间的所有整数（“整数”是“whole number”的技术术语）都能被精确表示。除非你在使用极度贬值的货币进行财务计算，否则你可以放心地计数。
- 涉及（或产生）大整数或非整数的计算往往会产生不精确的结果。

特殊值 NaN 意为“Not a Number”（非数字），只要某个计算产生的结果——嗯——不是数字，它就会冒出来。

```
0 / 0               => NaN
"dog" - "cat"       => NaN
Infinity - Infinity => NaN
NaN + 16            => NaN
NaN === NaN         => false
```

最后一个例子有些出人意料：NaN 不与任何东西相等，甚至不与 NaN 相等！要判断某个东西是否为非数字，请使用 isNaN：

```
isNaN(2.718281828) => false
isNaN(NaN)         => true
isNaN("water")     => true
isNaN(Infinity)    => false
```

### 2.1.3 字符串

字符串是来自 Unicode [Uni06] 字符集的字符序列。每个字符都有一个唯一的编号，称为它的码位（codepoint）。按照惯例，码位以十六进制书写。² 以下是一些例子：

```
F1    LATIN SMALL LETTER N WITH TILDE
03B8  GREEK SMALL LETTER THETA
095A  DEVANAGARI LETTER GHA
```

| 码位 | 字符名称 |
| --- | --- |
| 11F4 | HANGUL JONGSEONG KAPYEOUNPHIEUPH |
| 13C9 | CHEROKEE LETTER QUO |
| 265B | BLACK CHESS QUEEN |
| 2678 | RECYCLING SYMBOL FOR TYPE-6 PLASTICS |
| FE7C | ARABIC SHADDA ISOLATED FORM |
| 1D122 | MUSICAL SYMBOL F CLEF |

码位到字符映射的在线版本可以在资料 [Uni08] 中找到。

字符串值写在双引号（例如 "hello"）或单引号（例如 'hello'）之内，并且必须写在一行上。反斜杠字符 "\" 是特殊的；它与其后的字符组合起来，用来表示我们可能无法输入的字符等等。反斜杠组合称为转义序列，表 2.1 中给出了其中几个。

以下是两个字符串的例子：

- `'I\x66ies said, "It\'s me."'` 这个 20 个字符的字符串（意思是“flies”）说明了转义引号字符的必要性。
- `"\u0386\u03b8\u03b7\u03bd\u03b1"` 这个字符串表示希腊的首都，Αθήνα。

表 2.1 中提到的“控制字符”会影响字符串的显示方式。其中最常见的是换行符 \n，它使字符串的其余部分写在下一行；以及制表符 \t，它

| 转义 | 含义 |
| --- | --- |
| \' | 单引号字符（用于在被单引号包围的字符串中得到单引号字符） |
| \" | 双引号字符（用于在被双引号包围的字符串中得到双引号字符） |
| \xhh | 其中 hh 是两位十六进制值，表示码位为该值的字符 |
| \uhhhh | 其中 hhhh 是四位十六进制值，表示码位为该值的字符 |
| \n, \t, \b, \f, \r, \v | 控制字符：换行、制表、退格、换页、回车、垂直制表 |
| \\ | 反斜杠字符本身 |

**表 2.1** JavaScript 转义序列





![](img/8b2f777e78c0b5f77130ace12a52e3b1_27_0.png)

图 2.1 一个包含制表符和换行符的字符串可用于按列对齐文本。下面是一个有趣的一行脚本，它会弹出一个包含制表符和换行符的字符串；图 2.1 显示了输出。

```javascript
alert("1\tf3\te5\n2\tg4\t\u265a4++");
```

JavaScript 提供了数十种字符串操作，例如查找字符串的长度（字符数）、转换为大写和小写，以及替换字符串的部分内容。

```javascript
"Hello, there".length ⇒ 12
"Hello, there".toLowerCase() ⇒ "hello, there"
"Hello, there".toUpperCase() ⇒ "HELLO, THERE"
"Hello, there".replace("ello", "i") ⇒ "Hi, there"
```

有时你想知道某个字符在字符串中的位置，或者想知道给定位置上是哪个字符。在 JavaScript 中，字符串的第一个字符位于索引 0，第二个位于索引 1，第三个位于索引 2，依此类推。字符串 s 中位置 p 处的字符可通过表达式 `s.charAt(p)` 找到。字符串中的文本可以用 `indexOf` 和 `lastIndexOf` 定位。表达式 `s.substring(x,y)` 会生成一个字符串，其中包含字符串 s 从索引 x 开始、直到但不*包括*索引 y 处字符的所有字符。

```javascript
"Some text".charAt(7) ⇒ "x"
"Some text".indexOf("me") ⇒ 2
"Some text".lastIndexOf("e") ⇒ 6
"Some text".substring(3, 7) ⇒ "e te"
```

### 2.1.4 类型转换

JavaScript 运算符期望操作数具有特定类型；例如，`*` 用于乘以数字，`toUpperCase()` 用于将字符串大写，等等。然而，当运算符应用于意外类型的值时，JavaScript 会为你的值找到合适的处理方式。当期望一个布尔值时，0、false、空字符串（"" 或 ''）、undefined、null 和 NaN 会被当作 false，其他所有值都会被当作 true。当期望一个字符串时，非字符串会按你预期的方式处理——例如，true 会变成 "true"，100 会变成 "100"。^3 当期望一个数字时，undefined 会被当作 NaN，null 和 false 会被当作 0，true 会被当作 1。看起来像数字的字符串会被当作数字；看起来不像数字的字符串会被当作 NaN。字符串到数字的转换会在大多数算术运算中生效，但在加法中不会，因为那个讨厌的加号（+）反而会进行字符串拼接！

```javascript
"dog" + 256   ⇒ "dog256"
"dog" * 256   ⇒ NaN
"100" + 256   ⇒ "100256"
"100" * 256   ⇒ 25600
"100" * "256" ⇒ 25600
```

## 2.2 变量

值可以存储在*变量*中供以后使用。你必须先*声明*一个变量，才能让它存在。你可以在声明中指定初始值；如果不指定，变量中存储的值将是特殊值 undefined。

声明之后，你就可以自由使用该变量。你还可以通过称为*赋值*的过程在变量中存储新值，该过程会*替换（覆盖）*变量中存储的现有值。

```javascript
var x = 2;            // Declares x, initializing it to 2.
alert(x);             // Alerts 2.
alert(10 * x);        // Alerts 20.
var y;                // Declares y, without an explicit initial value.
alert(y);             // Alerts undefined.
y = x * 5;            // Assigns 10 to y, because x is still 2.
var z = y;            // Declares z, initializes it to 10.
y = "dog";            // Assigns "dog" to y, overwriting the old value 10.
alert(y + z);         // Alerts "dog10", because z is still 10.
```

有趣的是，= 并不是唯一的赋值运算符：

```javascript
var x = 5;
x += 30;       // Same as x = x + 30; x now 35.
x -= 2;        // Same as x = x - 2; x now 33.
x *= -4;       // Same as x = x * -4; x now -132.
x = false;
x ||= true;    // Same as x = x || true; x now true.
```

变量还可以用 ++（自增）和 --（自减）运算符更新。这些运算符可能很棘手。（它们也并非必需，而且有充分理由完全避免使用它们。详情参见 [Cro08a, p. 112]。）当运算符放在变量前面时，它会在表达式求值之前更新变量。如果运算符跟在变量后面，则变量会在求值之后更新。

```javascript
var x = 5;
x++;            // Now x is 6.
var y = x++;    // y gets 6, THEN x becomes 7.
var z = ++x;    // First x is bumped to 8, THEN z gets 8.
```

尝试在未先声明变量的情况下使用变量会产生错误，如下面的脚本所示：

```javascript
alert(next_song);
```

你实际收到的错误通知取决于你用来运行 JavaScript 的环境；也许会弹出一个窗口，显示“next_song is not defined.”。有些系统有控制台、错误或调试窗口，会维护一个持续更新的问题列表。

也许有些奇怪，这个脚本不会报错：

```javascript
next_song = "Purple Haze";
```

我们说“奇怪”，是因为这一行看起来不像声明；它看起来像赋值。不过，如果变量尚未声明，JavaScript 会把它当作声明。如今许多专家认为这种自动声明是语言设计缺陷，其技术原因超出本书范围。它的存在意味着在声明变量时始终使用 var 很重要。

变量名受两条规则约束。首先，名称必须以字母、$ 字符或 _ 字符开头，之后只能包含字母、数字、_ 和 $。

其次，你不能使用任何 JavaScript 保留字：abstract, boolean, break, byte, case, catch, char, class, const, continue, debugger, default, delete, do, double, else, enum, export, extends, final, finally, float, for, function, goto, if, implements, import, in, instanceof, int, interface, long, native, new, package, private, protected, public, return, short, static, super, switch, synchronized, this, throw, throws, transient, try, typeof, var, void, volatile, while。JavaScript 保留这些词以用于可能的特殊含义；例如，我们已经看到 var 如何引入变量声明。

## 2.3 数组

数组由一系列值组成。你将数组 a 中的第一个值标识为 a[0]，第二个标识为 a[1]，依此类推。数组用方括号书写（例如 [2, 3, 7]）。你可以用 push 向数组末尾添加项，用 unshift 向数组开头添加项。你可以用 pop 从末尾移除项，用 shift 从前面移除项。你还可以对数组排序。

```javascript
var a = [];            // a is an array of length 0.
var b = [3, 6];        // b has length 2.
b.push(2);             // Now b is [3, 6, 2].
b.unshift(7);          // Now b is [7, 3, 6, 2].
a.push(3, 10, 5);      // Now a is [3, 10, 5].
alert(a.pop());        // Alerts 5 and changes a to [3, 10].
alert(a.shift());      // Alerts 3 and changes a to [10].
b.push(a[0], 1);       // b is now [7, 3, 6, 2, 10, 1].
b.sort();              // b is now [1, 10, 2, 3, 6, 7].
```

什么？10 怎么会跑到 1 和 2 之间？答案是，由于数组可以包含任何类型的值——而不仅仅是数字——JavaScript 在排序时将所有值都当作字符串处理。另外，字符串 "1" 小于 "10"，而 "10" 又小于 "2"。那么如何按数值排序呢？你需要等到下一章才能得到这个问题的答案。

给定数组 a，表达式 a.length 返回 a 中元素的数量。给 a.length 赋值可能会扩展或收缩数组；新值会被设为 undefined。你也可以通过给超出数组末尾的索引位置赋值来扩展数组。

```javascript
var a = [9, 3, 2, 1, 8, 7, 3];
a[20] = 6;              // a[7] through a[19] now undefined.
alert(a.length);        // Alerts 21.
a.length = 50;          // a[21] through a[49] all undefined.
a.length = 3;           // a is now [9, 3, 2].
```

## 2.4 语句

我们通过考察*语句*来完成对基础 JavaScript 的概述。表达式计算值，而语句产生动作。事实上，脚本是一个*语句序列*，其中的每条语句都会在脚本运行时*执行*。

在本节中，我们介绍最常见的 JavaScript 语句，并提供包含这些语句的示例脚本。你会注意到，我们用分号（;）结束每条语句，除非它已经以右花括号（}）结尾。虽然这不是严格要求，但这是*强烈推荐*的做法。省略分号可能会带来很大问题（参见 [ECM99, Sec. 7.9]）。

### 2.4.1 声明语句

一个*声明语句*只是声明一个变量。

```javascript
var count = 0;
var dogs = ["Sparky", "Spot", "Spike"];
var response;
```

### 2.4.2 表达式语句

一个*表达式语句*会对表达式求值并忽略其值。因此，唯一有用的表达式语句是那些会对后续计算产生影响的语句，比如赋值。

```javascript
2 + 2;              // A legal statement, but completely useless.
x = 1 + (y = 4);    // Assigns 4 to y and then 5 to x.
count++;            // Incrementing is actually quite common.
alert("hi");        // This one definitely has a visible effect.
```

### 2.4.3 条件执行

程序常常需要在某些条件下做一件事，而在其他条件下做另一件事。*if* 语句会根据各种条件，从多个备选执行路径中恰好执行一个。该语句的一般形式是有一个 *if* 部分、零个或多个 *else if* 部分，以及一个可选的 *else* 部分。条件按从上到下的顺序求值。

```javascript
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
```



```javascript
} else if (score >= 70) {
    grade = "C";
} else {
    grade = "F";
}
alert(score + " is a " + grade);
```

有时你可能更喜欢用*条件表达式*代替 `if` 语句：`x ? y : z` 在 `x` 求值为 `true` 时求值为 `y`，否则求值为 `z`。

例如，不要使用

```javascript
if (latitude >= 0) {
    hemisphere = "north";
} else {
    hemisphere = "south";
}
```

你可以写

```javascript
hemisphere = (latitude >= 0) ? "north" : "south";
```

另一种条件语句是 `switch` 语句，它将某个值与一系列*分支*进行比较，直到找到与（`===`）该值相等的分支，然后开始执行该处的语句。一个可选的*默认*分支可以匹配任何值。

```javascript
switch (direction.toLowerCase()) {
    case "north": row -= 1; break;
    case "south": row += 1; break;
    case "east": column += 1; break;
    case "west": column -= 1; break;
    default: alert("Illegal direction");
}
```

`break` 语句会终止整个 `switch` 语句。通常认为，在每个 case 末尾使用 `break` 是良好实践；<sup>5</sup>否则，执行会“贯穿”到下一个 case。

### 2.4.4 循环

*循环*一词指的是反复执行的代码。JavaScript 的 `while` 语句会在条件求值为 true 时重复执行代码。下面的示例生成一个随机字母，并要求用户猜这个字母。如果用户的猜测不正确，脚本会记录猜测次数并重复提示。只有当猜测正确时，`while` 语句才结束，脚本会通知用户猜测次数。

```javascript
// Get a random number between 0 and 25, inclusive.
var index = Math.floor(Math.random() * 26);

// Get a random letter.
var letter = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".charAt(index);

var number_of_tries = 1;
while (prompt("Guess my letter") !== letter) {
    number_of_tries++;
}
alert("Guessed it in " + number_of_tries + " tries");
```

第二种循环是 `for` 语句，它同样在条件为真时循环，但允许程序员把一些额外代码紧凑地写在一小块空间里。该语句的一般形式是

```javascript
for (init ; test ; each) { body }
```

*init* 代码首先运行，然后只要 *test* 为真，就运行 *body*，随后运行 *each*。例如：

```javascript
// Alerts even numbers from 4 through 20.
for (var number = 4; number <= 20; number += 2) {
    alert(number + " is even");
}
```

这里 number 被初始化为 4。由于该值小于或等于 20，脚本会弹出“4 is even”，然后将 number 增加到 6。由于 6 现在小于或等于 20，我们接下来会看到“6 is even”，number 变为 8。最后弹出的值是 20，因为随后 number 会被增加到 22，测试条件将变为假，循环结束。

在编写处理数组的代码时，使用 `for` 语句非常常见。在下面的示例中，我们每次通过循环时都递增变量 i，从而处理字符串 words[0]、words[1]、words[2] 等等。

```javascript
// Alerts a string made up of the initial characters of each array item.
var words = ["Rats", "are", "very", "intelligent"];
var result = "";
for (var i = 0; i < words.length; i++) {
    result += words[i].charAt(0);
}
alert(result);
```

JavaScript 还有另一种 `for` 循环，我们将在第 4 章中遇到。

`break` 语句会立即终止整个循环（可以说它“跳出”了循环）。当你需要在数组中查找某个内容时，这种行为尤其有用。

```javascript
// Find the index position of the first even number in array.
for (var i = 0; i < array.length; i++) {
    if (array[i] % 2 == 0) {
        alert("Even number found at position " + i);
        break;
    }
}
```

`continue` 语句会立即开始循环的下一次迭代，而不完成当前迭代。当循环中有些迭代（但并非所有迭代）会产生有用信息时，它很有用。

```javascript
// Computes the sum of all positive values in array.
var sum = 0;
for (var i = 0; i < array.length; i++) {
    if (array[i] <= 0) {        // Skip nonpositives.
        continue;
    }
    sum += array[i];            // Accumulate positives.
}
alert("Sum of positives is " + sum);
```

至此，我们完成了对 JavaScript 最基本元素的概述。我们只看了这门语言的一小部分，但你现在应该能够自己编写简单的脚本了。本章的一些练习会鼓励你这样做。

## 本章小结

- 脚本由语句组成，其中许多语句会对表达式求值。
- 每个 JavaScript 值要么是 undefined、null、数字、布尔值、字符串，要么是对象。
- JavaScript 数字有大小和精度限制，因此许多计算会返回近似结果。
- 我们可以将表达式求值的结果存储在变量中，并在之后取回。变量必须在使用前声明。如果声明时没有给出初始值，变量的值就是 undefined。
- 表达式 x === y 计算 x 和 y 是否相等，而 x = y 将 y 的值赋给 x。表达式 x == y 是另一种相等性测试，但通常应避免使用，因为尽管官方语言定义中完全规定了其行为，它却常常出人意料。
- 数组是一组值，索引从 0 开始。
- JavaScript 语句包括声明、表达式语句、条件语句、循环，以及 break 和 continue 语句。

## 练习

- 1. 设 x = 10，y = 4，b = false。计算下列表达式：
  - (a) `x * y > 25 && !b ? y % -3 : 22`
  - (b) `--y * 4 === 2 || (b ^ true)`
- 2. 了解以下数值运算符：<<、>>、>>>、~、&、| 和 ^。用你自己的话描述每一个。在控制台或草稿页中试验它们。
- 3. 查阅 JavaScript 参考手册（纸质版或在线版），并列出该语言中所有 Math 操作。
- 4. 下列表达式表示什么？

```
Math.random() < 0.75 ? "Heads" : "Tails"
```

- 5. 计算下列表达式：
  - (a) 5 / 0
  - (b) 0 / 0
  - (c) Infinity + Infinity
  - (d) Infinity - Infinity
  - (e) Infinity * Infinity
  - (f) Infinity / Infinity
- 6. 用你自己的话解释，变量具有值 undefined 与变量尚未定义时发生的错误之间的区别。
- 7. 编写一个（单行）脚本，弹出用亚美尼亚语、阿拉伯语、希伯来语、印地语、中文或任何其他非拉丁文字语言书写的问候消息。
- 8. 在网上或 JavaScript 参考书中查找数组操作 slice 和 splice 的详细信息。在草稿页中试验这些操作，直到你能用自己的话解释它们。
- 9. 表达式 x < y ? x : y 有什么用途？
- 10. 在第 24 页的“Rats are very intelligent”示例中，当数组项之一是空字符串时会发生什么？当数组项是一个数字时会发生什么？当值是 undefined 时呢？你会想要修改并运行脚本以找出答案。
- 11. 查找有关字符串 split 操作的信息。计算下列表达式：
  - (a) "one two three".split(" ");
  - (b) "abracadabra".split("a");
- 12. 编写一个脚本，提示用户输入一个包含以空格分隔的数字的字符串，然后弹出最小值、最大值和总和。例如，如果输入是 2 -9 3 4 1，那么脚本应弹出“最小值是 -9，最大值是 4，总和是 1”。
- 13. 编写一个脚本，反复提示用户输入一个单词或短语，直到输入空字符串为止。在输入过程中将所有输入收集到一个数组中。将每个字符串转换为大写，然后对数组排序。最后，弹出该数组，每个数组条目各占一行。
- 14. 编写一个脚本，提示用户输入一个字符串，然后弹出该输入字符串是否为回文。回文是指正读和反读拼写都相同的字符串——例如 "I"、"bob"、"racecar"。试验该脚本的变体，使其对字母大小写不敏感（例如允许 "Abba" 通过），并忽略非字母字符（例如允许 "Madam, I'm Adam"）。
- 15. 用你自己的话解释下列每个脚本的行为：

```
var i = 0;
while (i < 10) {
    continue;
    i++;
}
alert("All done");
```



```javascript
for (var i = 0; i < 10; i++) {
    continue;
}
alert("All done");
```

## 第 3 章

## 函数

函数是一种执行特定计算的对象；它只需编写一次，但可反复运行。本章将说明如何定义和使用函数，并重点介绍 JavaScript 中最有用且功能强大的特性之一：将函数作为参数传递给其他函数的能力。

### 3.1 函数定义与函数调用

从概念上讲，函数将输入转换为输出。图 3.1 展示了给定初始余额 p、年利率 r 以及每年复利次数 n 后，t 年后的账户余额“计算”过程。

在 JavaScript 中，函数由一段可执行代码（称为*函数体*）和零个或多个“输入”（称为*参数*）组成。以下三个示例展示了在 JavaScript 中如何编写函数值。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_38_0.png)

**图 3.1** 函数输入与输出

```javascript
// A function that computes the cube of a number.
function(x) { return x * x * x; }

// A function that computes an account balance.
function(p, n, r, t) { return p * Math.pow(1 + (r / n), n * t); }

// A function that alerts a message twice, without returning anything.
function(message) { alert(message); alert("I said: " + message + "!"); }
```

由于函数旨在被重复使用，通常会将函数值赋值给变量。

```javascript
// Returns the area of a circle with radius r.
var circle_area = function(r) { return Math.PI * r * r; };

// Returns the sum of all elements in an array.
var sum = function(a) {
	var result = 0;
	for (var i = 0; i < a.length; i++) {
		result += a[i];
	}
	return result;
};

// Reverses all strings in an array.
var reverse_all = function(a) {
	for (var i = 0; i < a.length; i++) {
		a[i] = a[i].reverse();
	}
};

// Uppercases all strings in an array.
var uppercase_all = function(a) {
	for (var i = 0; i < a.length; i++) {
		a[i] = a[i].toUpperCase();
	}
};

// Returns whether x evenly divides y.
var divides = function(x, y) { return y % x === 0; };
```

要使用或“调用”函数，需向其传递一个用括号括起来的*实参*列表。函数体将以这些实参替换参数后运行。*return 语句*（如果存在）用于将计算结果返回给“调用者”。未执行 return 语句而结束的函数返回*undefined*。

```javascript
// Assign a function value to a variable.
var cubed = function(x) { return x * x * x; };

// Call the function, using the return value.
var numberOfRubiksCubeBlocks = cubed(3) - 1;

// Function calls can be nested.
alert(cubed(5));              // Alerts 125.
```

如果传递的实参不足，多余的参数将被初始化为 undefined。

```javascript
var show = function(x, y) { alert(x + " + " + y); }
show(1);                       // Alerts "1 undefined".
```

没有参数的函数并不罕见。例如：

```javascript
var dieRoll = function() { return 1 + Math.floor(6 * Math.random()); }
```

要运行此函数，必须写 `dieRoll()`，而不能仅写 `dieRoll`。前者表达式调用函数；后者仅是函数本身。图 3.2 展示了这种区别。

```javascript
alert(dieRoll() + "\n"   + dieRoll() + "\n"   + dieRoll() + "\n"   + dieRoll());
```

![](img/8b2f777e78c0b5f77130ace12a52e3b1_40_0.png)

**图 3.2** 函数值与函数调用

### 3.2 变量作用域

每次调用函数时，JavaScript 会立即创建一个称为激活对象（activation object）的结构，其中包含所有参数以及函数体内定义的任何变量。它还会创建并初始化一个名为 arguments 的特殊变量，不过这超出了本书的范围。这些变量与函数外部的变量不同——即使名称相同，我们很快会看到。

我们将使用以下脚本来说明 JavaScript 如何处理变量和参数：

```javascript
/* 1 */ var remove_spaces = true;
/* 2 */ var message = prompt("Enter a message");
/* 3 */ var codepoints = function(text) {
/* 4 */     var message = [];
/* 5 */     for (var i = 0; i < text.length; i++) {
/* 6 */         if (remove_spaces && text[i] == " ") {
/* 7 */             continue;
/* 8 */         }
/* 9 */         message.push(text.charCodeAt(i));
/* 10 */    }
/* 11 */    return message;
/* 12 */ };
/* 13 */ alert(codepoints(message));
```

此脚本提示用户输入一条消息，然后弹出该消息中每个字符的码点（code-points），但空格字符除外。如果用户输入 Mbôlô，脚本将弹出 77, 98, 244, 108, 244。

脚本定义了三个顶级变量（remove_spaces、message 和 codepoints），其中“顶级”是“定义在任何函数之外”的另一种说法。顶级变量 codepoints 所引用的函数有一个参数（text）和两个局部变量（message 和 i）。局部变量是指在某些函数内部定义的变量。

脚本从第 1 行开始执行，声明一个新变量 remove_spaces 并将其初始化为 true。这个新变量被添加到现有顶级变量集合中，包括 prompt、alert、Infinity 等数十个变量。接下来，在第 2 行，声明一个新变量并将其初始化为用户在提示框中输入的内容。为便于讨论，假设用户输入了 Bunā dzaa。在第 3 行，我们声明了另一个顶级变量 codepoints，其初始值是一个函数。注意，执行第 3 行仅声明变量 codepoints，并不会调用该函数。这使局势达到图 3.3 所示状态。

接着执行第 13 行，其第一部分是实际调用函数 codepoints。JavaScript 为该函数构建激活对象，并填入参数和局部变量。参数会立即与其对应的实参初始化，而局部变量则立即初始化为 undefined。¹ 见图 3.4。

在第 4 行，我们将空数组值 [ ] 赋给局部变量 message。注意，这里有两个名为 message 的变量：一个顶级变量，以及 codepoints 函数内的一个局部变量。更新局部变量绝不会影响顶级变量，即使它们名称相同。

1. 请注意顶级变量与局部变量之间这一非常重要区别。顶级变量在首次遇到时声明并初始化，但局部变量在声明它们的函数被调用时立即进入存在状态。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_42_0.png)

**图 3.5** 函数调用前

在第 5-11 行中，数组 message 随着变量 text 中每个字符的码点不断增长，但如果变量 remove_spaces 为 true，则空格字符会被跳过。这里有趣的是，remove_spaces 定义在函数外部；然而，函数体内的代码可以引用它。这是许多编程语言中的常见场景：“外部”变量对脚本的“内部”区域可见。这也非常有用：alert 和 prompt 及其相关函数存在于顶级，我们不想让它们在函数体内被隐藏。图 3.5 说明了函数体结束时的局势。

更技术地说，函数激活对象由内向外链接在一起，形成一个称为作用域链（scope chain）的结构。当从 codepoints 函数内部的代码使用某个名称时，JavaScript 首先在该函数的激活对象中查找该名称。如果未找到，它沿作用域链向下查找下一个对象中的名称。包含所有顶级变量的对象位于链的末端。因此：

![](img/8b2f777e78c0b5f77130ace12a52e3b1_42_1.png)

**图 3.4** 函数入口处

![](img/8b2f777e78c0b5f77130ace12a52e3b1_43_0.png)

- 在函数内部，名称 message 始终指向该名称的内部变量，绝不会指向外部变量。
- 由于链仅“向外”运行，函数外部的代码无法看到函数内部的任何变量。

第二点虽然直接源于定义作用域链的语言规则，但仍值得举例说明：

```javascript
var say_hello = function() {
    var message = "Hello";
    alert(message + "!!!");
}

message = "Goodbye";    // This isn't the inner variable.
say_hello();            // Alerts "Hello!!!"
```

局部变量受到保护免受外部干扰的事实意味着函数是封装和共享代码的优秀方式。此外，每次调用函数时，函数都会获得其局部变量和参数的独立副本，因此你无需担心在一个函数中定义的名为 x 的变量与在另一个函数中定义的名为 x 的变量发生冲突。² 它们是两个不同的变量。

2. 每次调用获得独立副本这一事实支持了一种极其强大的编程技术——递归，其底层理论在任何计算机科学教科书中都有解释。





### 3.3 函数语句

JavaScript 的*函数语句*提供了一种声明变量并为其赋函数值的替代方式。下面的语句声明并初始化一个名为 `cubed` 的变量：

```javascript
function cubed(x) {
    return x * x * x;
}
```

我们更倾向于使用较长的形式，因为它清楚地表明函数是值。

### 3.4 函数作为函数的参数

所有程序员在某个时刻都会意识到，一遍又一遍地编写相同的代码是件坏事。如果你必须，比如说，加密一大批信用卡号码，你肯定不会为每个信用卡号码重复那 50 行左右的加密代码。相反，你会编写一个加密函数，将信用卡号码作为参数。³ 现在你的代码遵循 DRY（Don't Repeat Yourself，不要重复自己）原则——这是件好事。

有时代码重复更为隐蔽。考虑下面两个函数，它们都返回数组，这些数组是通过以特定方式处理输入数组的每个元素而生成的：

```javascript
var square_all = function(a) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = a[i] * a[i];
    }
    return result;
};

var capitalize_all = function(a) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = a[i].toUpperCase();
    }
    return result;
};
```

这两个函数*仅在一个小方面有所不同*。第一个函数对元素求平方；后者将其转换为大写。我们能否将公共结构编写一次，并通过这个小差异将其参数化？JavaScript 使这变得*非常*容易：

```javascript
var do_all = function(a, f) {
    var result = [];
    for (var i = 0; i < a.length; i++) {
        result[i] = f(a[i]);
    }
    return result;
};
```

你对每个数组元素执行的实际操作（例如，求平方、转换为大写）现在作为参数传递：

```javascript
var square_all = function(a) {
    return do_all(a, function(x) { return x * x; });
};

var capitalize_all = function(a) {
    return do_all(a, function(x) { return x.toUpperCase(); });
};
```

如果在整个 return 语句中间放置一个完整的函数值看起来晦涩难懂，你可以分别定义这些参数：

```javascript
var square = function(x) { return x * x; };
var capitalize = function(x) { return x.toUpperCase(); };
var square_all = function(a) { return do_all(a, square); };
var capitalize_all = function(a) { return do_all(a, capitalize); };
```

还记得上一章中调用 `a.sort()` 如何按字母顺序对数组 `a` 排序吗？如果需要，你可以向 `sort` 传递一个*比较函数*，使其以不同方式排序。比较函数是一个双参数函数，如果第一个参数小于第二个参数则返回负值，如果两个参数相等则返回 0，如果第一个参数较大则返回正值。

```javascript
var a = [3, 6, 10, 1, 40, 25, 8, 73];
a.sort(); // Alphabetically.
a.sort(function(x, y) { return x - y; }); // Numeric ascending.
a.sort(function(x, y) { return y - x; }); // Numeric descending.
```

我们刚刚展示了函数*可以*传递给其他函数，但我们还没有真正说明*为什么*这很重要。我们将在第 5 章中看到，传递函数是 JavaScript 处理网页中用户交互的方式。它恰好也是人工智能编程中最主流的编程范式之一。而且，正如 [Spo06] 中所述，它有助于构建超大规模的分布式应用程序。

3. 当这个概念对你来说变得习以为常时，你就已经超越了编程白带阶段。

### 3.5 从函数返回的函数

函数不仅可以传递给其他函数，还可以作为返回值返回。假设你需要一个将其参数加 10 的函数，还需要另一个加 17 的函数。我们可以将这些函数的相似部分集中在一处：

```javascript
var incrementer = function(n) {
    return function(x) { return x + n; }
}

var add_ten = incrementer(10);
var add_seventeen = incrementer(17);
alert(add_ten(236));                 // Alerts 246.
```

函数 `add_ten` 和 `add_seventeen`，以及调用 `incrementer` 返回的任何值，都称为*闭包*。闭包在一些非常复杂的 JavaScript 结构中起着不可或缺的作用，例如序列生成器和模块。这些主题远远超出了本书的范围，但详细信息可以在 [Fla06] 和 [Cro08a] 中找到。

## 本章小结

- 函数值是一个参数化的代码块，只要你愿意，就可以运行（或“调用”）任意多次。
- 调用函数时，我们将实参传递给它的形参。多余的参数会被初始化为 `undefined`。函数可以通过 `return` 语句将结果返回给调用者。
- JavaScript 函数是值，因此可以赋值给变量、作为参数传递给其他函数，以及从函数中返回。

## 练习

1. 编写一个函数，返回其两个参数的平均值。例如，调用 `average(-2, 10)` 应返回 4。
2. 编写一个函数，返回数组中所有项的平均值。例如，`average([4, 5, 7, 2])` 应返回 4.5。
3. 编写一个函数，返回给定字符在字符串中出现的次数。例如，给定字符串“Rat-a-tat-tat”和字符 t，你的函数应返回 5。
4. 详细解释此脚本会弹出什么内容：

```javascript
var x = 5;
var f = function() { alert(x); var x = 10; alert(x); };
f();
alert(x);
```

5. 详细解释运行此脚本时会发生什么：

```javascript
alert("Hello");
var alert = 2;
alert("World");
```

6. 编写一个名为 `twice` 的函数，它接受一个函数 `f` 和一个值 `x`，并返回 `f(f(x))`。
7. 定义一个名为 `toTheEighthPower` 的函数，它接受一个值 `x` 并返回 x^8。使用本章定义的 `square` 函数以及你在练习 6 中定义的 `twice` 函数。
8. 假设你尝试使用不正确的表达式 `doAll(a, square())` 来实现我们在第 3.4 节中编写的 `squareAll` 函数。解释为什么这是错误的。
9. 假设雇主、老师或朋友要求你编写一个函数，用于判断给定函数是否最终会结束，还是会永远运行下去。换句话说，你需要补全这个函数的函数体：

```javascript
// Returns true if the call f() finishes; false if it runs forever.
var finishes = function(f) {
    // Fill this in...
}
```

在尝试实现这个函数之前，请考虑以下函数：

```javascript
var paradox = function() {
    if (finishes(paradox)) {
        while (true) { }
    }
};
```

假设函数 `paradox` 会结束：第 2 行上的表达式 `finishes(paradox)` 将返回 true，但随后它会在第 3 行永远运行下去。现在假设它不会结束：第 2 行对 `finishes` 的调用将返回 false，此时它会到达函数体末尾并……结束。为什么这意味着从逻辑上、数学上、科学上来说，编写函数 `finishes` 是*不可能*的？

# 对象

**J**avaScript 值分为两种类型：*简单值*（数字、布尔值、字符串、null 和 undefined）和对象。本章展示如何定义和使用对象。

## 4.1 对象表示法

在 JavaScript 中，对象具有属性，属性具有值。属性值也可以是对象，从而可以定义复杂结构。*对象字面量*是定义新对象的表达式；下面给出几个示例。

```javascript
var dress =
    { size: 4, color: "green", brand: "DKNY", price: 834.95 };
var location = {
    latitude: 31.131013,
    longitude: 29.976977
};
var song = {
    title: "This Town",
    track_number: 6,
    album: "Beauty and the Beat",
    artist: "The Go-Go's",
    authors: ["Charlotte Caffey", "Jane Wiedlin"],
    duration: 200
};
```




## 4.2 对象值

定义对象后，你可以使用点号或方括号访问其属性。

```js
var p = {
    name: { first: "Ciarán", last: "O'Brien" },
    country: "Ireland",
    birth: { year: 1952, month: 2, day: 17 },
    kids: [ "Ciara", "Seán", "Bearch", "Máiréad", "Aisling" ]
};

p.country          ⇒ "Ireland"
p["country"]       ⇒ "Ireland"
p.birth.year       ⇒ 1952
p.birth["year"]    ⇒ 1952
p["birth"].year    ⇒ 1952
p["birth"]["year"] ⇒ 1952
p.kids[1]          ⇒ "Seán"
p["kids"][1]       ⇒ "Seán"
```

属性名可以是字符串（带或不带引号）或非负整数（0, 1, 2, ...）。数组，我们之前已经见过，是具有整数属性和一个名为 length 的对象。函数也是对象。

属性的点号表示法稍微简洁一些，但不能用于整数属性（即你不能写 a.1），也不能在属性是 JavaScript 保留字时使用（我们在第 21 页见过这些保留字）。在这些情况下，必须使用方括号表示法（例如 a[10], a["var"]）。

在定义对象时，没有必要指定对象的所有属性。相反，你可以稍后添加（甚至删除）属性：

```js
var dog = {};                // 一个没有属性的对象。
dog.name = "Karl";           // 现在对象有一个属性。
alert(dog);                  // 现在对象有两个属性。
dog.breed = "Rottweiler";    // 现在对象有两个属性。
delete dog.name;             // 现在又只有一个属性了。
```

对象属性可以是，也常常是函数值。在这样的函数中，this 表达式指代包含该函数的对象。

```js
var vector = {
    i: 4,
    j: -3,
    magnitude: function() { return Math.sqrt(this.i*this.i + this.j*this.j); }
};
alert(vector.magnitude());    // 提示 5
vector.i = 0;
alert(vector.magnitude());    // 提示 3
```

关于对象的以下两个事实对于理解如何正确且高效地使用对象至关重要，应当牢记：

- 1. 每次对对象字面量求值都会创建一个全新的对象。
- 2. 对象字面量表达式的*值*实际上并不是对象本身，而是指向它的*引用*或*指针*。

我们需要用图表来讲述这个故事。图 4.1 展示了一个声明了三个变量并创建了两个对象的脚本的执行结果。注意图中是如何体现上述两个对象事实的：

- 1. 因为求值了两个独立的对象字面量，所以创建了两个*不同的*对象，即使每个对象都包含相同的属性且值也相同。
- 2. 尽管代码看起来暗示对象本身存储在变量内部，但变量中只存储了引用。

使用引用意味着一个对象可以同时被多个变量引用。任一变量都可以用来更新对象的属性，任一变量也可以用来查看这些更新。见图 4.2。

你可以通过给变量赋不同的值来解除对象与变量的关联。特殊值 *null* 在这方面特别有用。它通常用来表示“指向无”的概念，如图 4.3 所示。

你创建的每个对象都会占用存储空间。当对象不再被任何变量引用时，它就被称为*垃圾*。JavaScript 垃圾最终会被回收，为你释放它所占用的存储空间，以便创建新对象。产生垃圾是一件好事；紧紧抓住那些你再也用不到的对象则是一件坏事，因为那些空间永远无法被释放。如果一个程序因为未使用的对象没有被回收而丢失内存，就被认为存在*内存泄漏*。

```js
var a = {x:1, y:2};

var b = a;

var c = {x:1, y:2};
```

![](img/8b2f777e78c0b5f77130ace12a52e3b1_52_0.png)

**图 4.1** 三个变量和两个对象

![](img/8b2f777e78c0b5f77130ace12a52e3b1_53_0.png)

图 4.2 更新共享对象的属性

![](img/8b2f777e78c0b5f77130ace12a52e3b1_53_1.png)

图 4.3 将 null 赋值给变量

## 4.3 原型

考虑一个处理地球表面数千个点位的脚本。一个创建点的函数可以让我们免于为每个点编写对象字面量，而每个字面量都需要重复“latitude”和“longitude”这两个词。我们可能会尝试编写如下脚本：

```javascript
// 每次调用此函数都会创建一个新的点。
var make_point = function(lat, lon) {
    return {
        latitude: lat,
        longitude: lon,
        is_valid: function() {
            return Math.abs(this.latitude) <= 90 &&
                   Math.abs(this.longitude) <= 180;
        },
        antipode: function() {
            return make_point(-this.latitude, -this.longitude);
        },
        is_in_arctic_circle: function() { return this.latitude > 66.5608; }
    };
};

// 示例调用
var mauna_kea = make_point(19.8210, -155.4683);
```

```javascript
alert(mauna_kea.is_in_arctic_circle());    // 提示 false。
alert(mauna_kea.is_valid());               // 提示 true。
var north_pole = make_point(90, 0);
alert(north_pole.is_in_arctic_circle());   // 提示 true。
alert(north_pole.antipode().latitude);     // 提示 -90。
```

当然，这段代码非常浪费。我们创建的每个点对象都需要空间来存储所有五个字段（即使这些函数本应被共享），并且每个对象都会获得这三个函数的独立副本（见图 4.4）。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_54_0.png)

幸运的是，JavaScript 的设计者意识到类似对象需要共享属性。为此，他们为每个对象添加了一个特殊的隐藏属性，该属性是（或者是 null 或）指向另一个称为其原型的对象的引用。每当你尝试读取一个不存在的对象属性时，JavaScript 会在原型对象中查找该属性。如果原型中也没有，则会在原型的原型中查找，依此类推。图 4.5 展示了一个持有我们点位共享属性的单个原型。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_54_1.png)

JavaScript 在对象创建时将原型附加到对象上。让我们看看这是如何实现的。

## 4.4 构造函数

如前所述，JavaScript 函数是对象。每个函数都有（至少）两个属性：length（其声明中的参数数量）和 prototype（当该函数使用 new 操作符调用时，将附加到所有由此函数创建的对象上的那个对象）。当函数以这种方式调用时（例如 new Point(...)），JavaScript 会进行一些魔术般的操作：

- 1. 它创建一个全新的对象。
- 2. 它将此新对象的原型设置为该函数 prototype 属性的值。
- 3. 它执行该函数，此时 this 的值为这个新对象。
- 4. 除非你显式返回其他内容，否则它从函数返回这个新对象。

旨在与 new 一起使用的函数被称为构造函数。创建新事物（如点）的惯例是编写一个构造函数，该构造函数填充每个对象实例特有的属性，同时将共享的属性放入原型中。对于点，我们可以定义并使用以下构造函数：

```javascript
var Point = function(lat, lon) {
    this.latitude = lat;
    this.longitude = lon;
};

Point.prototype.is_in_arctic_circle = function() {
    return this.latitude > 66.5608;
};
Point.prototype.antipode = function() {
    return make_point(-this.latitude, -this.longitude);
};
Point.prototype.is_valid = function() {
    return Math.abs(this.latitude) <= 90 &&
        Math.abs(this.longitude) <= 180;
};
```

请注意不要混淆函数的 prototype 属性和函数本身的原型。记住——Point.prototype 的值是将在调用 new Point(...) 时附加为所有创建对象的原型的那个对象。




![](img/8b2f777e78c0b5f77130ace12a52e3b1_56_0.png)

**图 4.6** 对象、函数和数组原型

让我们看看这个新类型在实际中的表现：

```javascript
var p = new Point(40.185486, 44.515069);
alert(p.is_in_arctic_circle()); // Alerts false.
```

使用花括号（{...}）创建的对象，内部会调用 new Object()，因此这些对象的原型是 Object.prototype。创建数组对象（使用 [...]）会调用 new Array()，因此数组的原型是 Array.prototype。类似地，所有函数对象都会获得 Function.prototype。这些“内置”原型分别用于存储所有对象、数组和函数共有的属性。此外，由于原型本身也是对象，它们也有原型属性。Object.prototype 除外——它被设计为最终原型。见图 4.6。

因为 Object.prototype 位于每条原型链的末端，所以它的函数可供每个对象使用。¹ hasOwnProperty 和 toString 属性是最常用的。前者返回一个布尔值，指示对象本身（而非原型）中是否存在具有给定名称的属性；后者返回对象的字符串表示。

1. 除非某个聪明（或恶意）的程序员篡改了原型链。

```javascript
var p = new Point(40.185486, 44.515069);
alert(p.hasOwnProperty("latitude"));    // Alerts true.
alert(p.hasOwnProperty("antipode"));    // Alerts false.
alert(p.toString());                    // Alerts [object Object].
```

哎呀！最后一个警告框确实很难看。但我们可以通过给 Point.prototype 赋予它自己的 toString 属性来修复这个问题。这将使点能够漂亮地显示，而不会影响其他对象的显示方式（见本章末尾的练习 9）：

```javascript
Point.prototype.toString = function() {
  return "(" + Math.abs(this.latitude) +
         (this.latitude > 0 ? "N" : "S") + ", " +
         Math.abs(this.longitude) +
         (this.longitude > 0 ? "E" : "W") + ")";
};
var p = new Point(40.185486, 44.515069);
alert(p.toString());                    // Alerts (40.185486N,44.515069E)
```

toString 属性实际上相当特殊。试试这个函数调用：

```javascript
alert(p);
```

这里 p 是一个点，而 alert 期望一个字符串。在 JavaScript 中，当期望字符串但提供了对象时，会调用该对象的 toString 属性。

hasOwnProperty 函数通常与 for 语句的变体（有时称为 for-in 语句）结合使用，该变体遍历对象的所有属性，通常还包括对象原型中的属性。

```javascript
var point = new Point(0, 0);
// Alerts latitude, longitude, antipode, is_in_arctic_circle, etc.
for (var p in point) {
  alert(p);
}
```

许多脚本会希望排除原型中的属性，因此以下惯用法是最常见的选择：

```javascript
var point = new Point(0, 0);
// Alerts latitude and longitude only.
for (var p in point) {
  if (point.hasOwnProperty(p)) {
    alert(p);
  }
}
```

## 4.5 原生对象、内置对象和宿主对象

JavaScript 程序被设计为在某个*宿主环境*中运行，例如手机、Web 浏览器、Adobe Acrobat 或 Adobe Photoshop。你在 JavaScript 程序中创建的对象，以及少数*内置*对象，称为*原生对象*。由宿主环境提供的对象称为*宿主对象*。例如，Web 浏览器提供窗口、文档、按钮、cookie、框架、浏览历史、菜单、文本字段等宿主对象，还有更多。你将在下一章中看到其中一些。

在几十个内置 JavaScript 对象中，有 Object、Function、Math、Number、Boolean、String、Date、Array、RegExp 和 Error。² 这些对象中比较有用的是构造函数 Date。表达式 new Date() 会为当前时间创建一个日期对象。如有必要，你随后可以通过调用 setMonth 和 setYear 等函数来修改日期的属性（例如月份或年份）。

```javascript
var d = new Date();
d.setFullYear("2286");
d.setMonth(5);
d.setDate(20);
d.setHours(18);
d.setMinutes(29);
alert(d);
```

对于这段代码，我们得到了以下警告（你的输出可能不同）：

Sat Jun 20 2286 18:29:54 GMT-0700 (PDT)

注意月份值。JavaScript 使用 0 到 11——当心！

## 4.6 正则表达式*

*正则表达式*，或*正则*，是表示一组字符串的模式。JavaScript 正则表达式通常用斜杠（/ ... /）界定。我们通常说正则表达式*匹配字符串*。例如：

- /dog|rat|cat/ 匹配任何包含“dog”或“rat”或“cat”的字符串，因为“|”字符表示*或*。
- /colou?r/ 匹配任何包含“color”或“colour”的字符串，因为问号表示*可选*。

2. *内置*对象的完整列表及其属性和行为，可参见 [ECM99]。

- /go*gle/ 匹配任何包含“ggle”、“gogle”、“google”、“gooogle”、“goooogle”等等的字符串，因为星号表示零个或多个。加号与之相关；它表示一个或多个：例如 /go+gle/ 不会匹配“ggle”。
- /b[aieou]b/ 匹配任何包含“bab”、“beb”、“bib”、“bob”或“bub”的字符串，因为方括号表示其中之一。
- /^once/ 匹配任何以“once”开头的字符串（由插入符号指示）。
- /ss$/ 匹配任何以“ss”结尾的字符串（由美元符号指示）。
- /^dog$/ 匹配任何以“dog”开头并以“dog”结尾的字符串——换句话说，它只匹配字符串“dog”。
- /^[A-PR-Y0-9]{10}$/ 只匹配一个由 10 个字符组成的字符串，其中每个字符都是大写字母 A 到 P 或 R 到 Y，或者十进制数字。
- /z{3,5}$/ 匹配“zzz”、“zzzz”和“zzzzz”。
- /\s\d+\s/ 匹配一个包含空白字符、后跟一个或多个十进制数字 0–9、再后跟一个空白字符的字符串。

正则表达式上的 test 函数会告诉你正则表达式是否匹配某个字符串，而字符串上的 search 函数会返回字符串中第一次匹配的位置。你也可以在拆分字符串或替换字符串片段时使用正则表达式。

```
/ab\s+cd?/.test("tab  characters") ⇒ true
/[0-9]+/.test("U2 - War") ⇒ false
"JavaScript".search(/[N-Z]/) ⇒ 4
"Brendan".search(/x+/) ⇒ -1
"ladedada".split(/ad/) ⇒ ["l","ed","a"]
"Hello".replace(/[ei]/, "u") ⇒ "Hullo"
```

当模式依赖于脚本运行时才知道的数据时，就需要使用 Regex 构造函数：

```
var name = prompt("What's your name?");
var pattern = new RegExp("^" + name + "$");
```

你能看出为什么写 /^name$/ 是错的吗？

完整讲解正则表达式所需的空间远远超过这本简短指南所能提供的。例如，你可以使用 match 和 exec 函数捕获正则表达式匹配的字符串片段。特殊模式字符如 ?= 和 ?! 允许当且仅当匹配的字符串后面（或后面不是）某个给定模式时进行匹配。花时间掌握正则表达式会带来许多回报。精心选择的正则表达式可以把 100 行代码变成不到 10 行。

## 4.7 全局对象

每个 JavaScript 环境都有一个单一的、唯一的全局对象。对于对语言技术细节感兴趣的人：

- 1. 顶层变量实际上是全局对象的属性。
- 2. 全局对象出现在每个作用域链的末端，这意味着在查找变量时它最后被搜索。

事实上，图 3.3 到图 3.5 中的作用域链现在可以理解为本身就是对象，全局对象位于链的末端。函数的变量和参数是函数激活对象的属性。

全局对象在 JavaScript 启动时实际上包含相当多的属性。其中包括 NaN、Infinity、isNaN、isFinite、undefined、escape、unescape、parseInt、parseFloat、Object、Array、Function、Date、Boolean，以及我们一直称为内置构造函数的其余所有内容。

那么，内置对象只是内置全局对象的属性。你通常不会想到这个事实，因为在引用其属性时你从不提及全局对象。然而——这里是真正有趣的地方——JavaScript 环境允许用它们喜欢的任何东西来增强全局对象。在大多数 Web 环境中，全局对象包含几十个属性。例如，document 是对包含它的网页内部内容的引用；screen 是对描述屏幕尺寸和可用颜色的屏幕对象的引用；alert 是一个弹出消息框的函数；等等。全局对象甚至有一个名为 window 的属性，其值是——你猜怎么着——对全局对象本身的引用！这意味着你可以写

```javascript
window.window.window.window.window.window.alert("Hi");
```

……但这并不意味着你应该这样做。

关于 window 对象和宿主对象还有更多内容将在第 5 章中介绍，在那里我们将编写在 Web 浏览器中生存和运行的脚本。




## 本章小结

对象由属性组成，属性中包含值。属性值可以是、而且往往就是其他对象。

对象值实际上是引用，因此同一个对象可以同时被多个变量引用。

每个对象都包含一个指向另一个对象的隐藏引用，该对象称为它的原型（prototype）。当对一个对象请求某个属性而该对象并不具有这个属性时，该请求会被发送到它的原型。

构造函数会创建一个新对象，并为其指定原型。

一个 JavaScript 环境由原生对象（native objects）和宿主对象（host objects）组成。内置对象是原生对象的一个子集。

## 习题

- 1. 设 p = { x: 1, y: [ 4, {z: 2} ] }。那么 p.y[1] 是什么？
- 2. { x: 1, y: 2 }.y 的值是多少？你会写出这样的东西吗？
- 3. p["dog"] 和 p[dog] 有什么区别？
- 4. 编写一个函数，它接收一个歌曲对象（如 4.1 节中的示例），并返回该歌曲以*分钟*为单位的时长。对象中存储的时长是以秒为单位的。
- 5. 编写一个函数，它接收一个由歌曲对象组成的数组，并返回所有歌曲的累计时长（以秒为单位）。
- 6. 下面的*for*语句创建了多少个对象？

```
for (var i = 0; i < 100; i++) {
    alert({ x: 1, y: 2 });
}
```

- 7. 给定 4.3 节中的 point 构造函数，编写代码创建一个 point 对象，然后为其*toString*属性赋一个整数值。当你用*alert*调用这个对象时会发生什么？（你需要实际运行这段代码；答案不在正文中。）
- 8. 编写一个构造函数，适合用来构造像 4.1 节示例中那样的歌曲对象。
- 9. 解释为什么把*toString*添加到*Point.prototype*上不会影响除 point 之外的其他对象转换为字符串的方式。
- 10. 假设你的朋友抱怨每次在数学函数前面都要输入 Math 这个词，于是决定声明一些顶层变量，像这样：var sin = Math.sin; var cos = Math.cos; var log = Math.log; 等等。你会对朋友说什么？
- 11. 列出你最喜爱的浏览器和操作系统所对应的 JavaScript 环境中全局对象的属性清单。
- 12. 用你自己的话解释为什么 window.window.window.window.window.alert("Hi") 能够正常工作。

## 第 5 章

## 交互

到目前为止，你的脚本与用户的交流仅限于：请求输入时使用 prompt，显示输出时使用 alert。与任何语言一样，用户与 JavaScript 的交互可以通过其他方式实现；其中迄今为止最流行的是 Web。既然你已经更熟悉这门语言了，我们就可以更有效地讨论网页交互了。

因为在大多数人的心目中 JavaScript 与 Web 是紧密耦合的，所以你或许原本期望本书中像本章这样的内容会更早出现。我们有意把对 Web 技术的讨论推迟到现在，因为我们相信，要最大化 JavaScript 与 Web 结合的潜力，首先要把 JavaScript 理解为一门编程语言。因此本章还有第二个目的：它也旨在把前面各章的内容汇聚到一起，就像一块块拼图，如今可以拼成一幅有意义的图画。

### 5.1 重新审视电话号码

孤立地看，第 1 章介绍的电话号码脚本还不足以正式投入使用：调用它们的唯一方式是把代码复制/粘贴或输入到某个临时页面中，然后让该页面运行脚本。对你的潜在用户群体提出这样的要求当然是不公平的；他们期望脚本是某个网页的一部分，并配有方便的用户界面，其简化的版本如图 5.1 所示。左侧的截图显示的是页面首次加载时的样子。右侧的视图显示的是在文本框中输入了一些内容并在虚拟键盘上进行了一些“拨号”之后的页面。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_65_0.png)

(a) 初次加载时    (b) 经过一些用户交互之后

**图 5.1** 一个用于电话号码转换的简单 Web 界面

访问 http://javascript.cs.lmu.edu/phone-form 亲自与该页面交互。该应用程序由两个文件组成：phone-form.html 和 phoneConversion.js。当你查看该页面的源代码时，你看到的就是 phone-form.html。要查看 phoneConversion.js 文件，请访问 http://javascript.cs.lmu.edu/js/phoneConversion.js。

花点时间读一读 phoneConversion.js 中的代码。注意它的整体结构；它本质上就是一个函数定义的列表。作为良好的编程实践的一部分，其中还有大量的注释。函数代码本身包含了前面各章中的构造：变量、不同类型的语句和运算符、对象、数组，甚至还有正则表达式这样的高级特性。

本章其余部分将描述这类动态网页背后的技术，并充分利用到目前为止讨论过的语言元素。我们将以介绍 Ajax 作为结束，它是 JavaScript 与动态网页的结合，通过在幕后进行数据交换，从而生成高度交互而又高效的 Web 应用程序。

### 5.2 动态 HTML

网页是用*超文本标记语言（HTML）*编写的。它们通过互联网由 Web 服务器传送给 Web 浏览器，然后由这些浏览器*渲染*成我们非常熟悉的视觉呈现形式。没有 JavaScript 时，这些页面是*静态的*——也就是说，一旦加载完成，其内容就不会改变。改变显示的唯一方式是点击某个链接，这实际上会为一个新的网页重新开始“连接并渲染”的循环。有了 JavaScript，网页就获得了触发自身变化的能力，从而根据用户与该页面内容的交互而变得动态。

（虽然此时并非绝对需要预先了解 HTML，但了解一些仍然会有所帮助。你或许想手边备着一份或多份 HTML 教程或参考手册，纸质版或屏幕上的都行。快速搜索一下网络应该能找到大量这类资源。）

JavaScript 促成动态 HTML 的关键在于，它能够以与访问和操作任何其他对象或函数完全相同的方式来访问和操作网页的内容。Web 浏览器、它的窗口以及它的 HTML 文档，都以定义良好的内置对象的形式暴露给 JavaScript。脚本可以访问这些对象中的信息，就像访问前面各章描述的任何其他 JavaScript 对象一样。对这些对象的更改会立即产生效果，有时还是可见的效果。为了快速演示这样一种效果，请把下面的代码输入到临时页面中并运行：

```
document.getElementById("introduction").style.background = "red";
```

尽管你还没有看到对这段代码的解释，你仍然能看出所发生的事情与你输入并运行的内容之间的关联吗？从语言的角度来看，你可以判断出这么多：一个名为 getElementById 的函数，为某个名为 document 的对象所定义，返回另一个对象，该对象有一个名为 style 的属性，而 style 又有一个名为 background 的属性。然后把值 "red" 赋给这个 background 属性。当然，关键在于：这个函数是什么？这些属性是什么？它们与网页有什么关系？

前一行代码中使用到的那些对象、函数和属性，以及更多其他的，被统称为文档对象模型（DOM）。DOM 是使动态 HTML 成为可能的中央技术。^1

### 5.2.1 文档“仅仅”是一个内置对象

从语言的角度来看，DOM 是一组内置对象和函数，与 Math、Date、prompt 和 alert 之类的东西并无不同。使 DOM 显得有趣的是它与可见元素之间的直接联系，比如 Web 浏览器、它的窗口以及这些窗口中的内容。因此，虽然文档正如本节标题所述，“仅仅”

1. 对 HTML 的完整讨论超出了本书的范围；我们假定你至少能识别 HTML 是如何由一组带有关联属性的嵌套标签构成的。





这是另一个内置对象，它大概是其中最复杂的对象。此外，由于DOM充当网页用户与*JavaScript*功能之间的纽带，它包含*事件*的概念，事件代表那些在你的*JavaScript*代码明确活动之外“发生”的事情。事件包括用户在当前网页上采取的操作，甚至包括由Web浏览器执行的后台活动，例如你可能预先计划或定期执行的*某项任务*，甚至是通过网络接收的数据。

位于*http://javascript.cs.lmu.edu/scratch*上的基础练习页面本身是一个网页，因此作为一个*JavaScript*对象是可见的。在练习页面中输入以下内容并运行：

```
alert(document);
```

你会看到什么？你当然会看到一个**alert**对话框，但它包含什么？它肯定不是**null**或**undefined**。因此，至少*document*是一个真正的、预定义的物体。**alert**消息明确地告诉你这一点。

因为*document*是一个内置对象，它必须具有属性。要查看其中的一些属性，请输入并运行此脚本：

```
var i = 0;
for (var property in document) {
    alert(property);
    i = i + 1;
    if (i > 4) {
        break;
    }
}
```

你应该看到五个**alert**对话框的序列，每个对话框都包含诸如**bgcolor**、**width**或**getElementById**之类的名称。我们无法在这里提供一个确定的列表，因为不同的浏览器可能会以不同的顺序列出*document*的属性（它们甚至可能包含其他浏览器没有的属性）。但请注意，从代码角度来看，这正是你迭代任何*JavaScript*对象的属性的*完全*相同的方式。

上述脚本中的i计数器将显示的属性数量限制为五个；如果没有它，你将不得不按*Enter*或*Return*键很多次。然而，有一种更令人愉快的方式来查看*document*的所有属性。尝试这个脚本：

```
var footer = document.getElementById("footer");
footer.innerHTML = "<b>document properties:</b><br/>";
for (var property in document) {
    footer.innerHTML += property + "<br/>";
}
```

![](img/8b2f777e78c0b5f77130ace12a52e3b1_68_0.png)

**图5.2** JavaScript练习页面，该脚本已将其属性附加到其内容中

现在会发生什么？你应该看到类似于图5.2的东西。你的脚本已经改变了*练习页面的实际内容*。这是动态HTML的精髓——对document的更改立即表现为浏览器窗口的变化。这种能力代表了古老alert功能的一个潜在替代品。

DOM“对象动物园”不仅仅限于document或其立即属性。下面还有一整棵对象树，document位于顶端。如果你熟悉HTML，情况会更好：这棵树的结构与网页HTML源结构平行。图5.3说明了我们现在熟悉的JavaScript练习页面的这种结构。树的各个元素（例如，document, p, form）被称为节点；当一个DOM节点包含其他节点时（例如，head包含meta和title），包含节点是*父节点*，而被包含的节点是父节点的*子节点*。一个子节点只能有一个父节点；document，唯一没有父节点的节点，被称为树的*根*。

那prompt的替代品呢？如果向网页添加内容相当于显示输出，那么*读取*页面的用户可编辑部分（如文本区域、复选框、单选按钮、列表等）就相当于接收输入。事实正是如此。尝试这个脚本：

```
var scriptArea = document.getElementById("scriptArea");
var footer = document.getElementById("footer");
footer.innerHTML = "<pre>" + scriptArea.value + "</pre>";
```

![](img/8b2f777e78c0b5f77130ace12a52e3b1_69_0.png)

**图5.3** JavaScript练习页面的HTML和document表示，为简洁起见省略了段落文本；请注意HTML标签和document属性（及其*属性*等）之间的平行关系。

当你运行这个脚本时，你会发现该网页被附加了看起来几乎与练习页面文本区域内容完全一样的东西。这是因为*它*就是练习页面文本区域的内容——你只是要求JavaScript访问该文本并将其复制到页面的底部（也被称为页面的“页脚”）！

该脚本使用另一种接收用户信息的机制来替代*prompt*；具体来说，它读取练习页面文本区域的内容。这个基础练习页面还有另一个这样的机制：*Run*按钮。点击按钮的能力算作用户输入。

在我们继续之前最后一件事：当我们说DOM将网页上的一切都暴露给JavaScript操作时，我们的意思是*一切*。以下脚本展示了这种灵活性——即使在大多数其他环境中通常神圣不可侵犯（或无法随时更改）的内容，如按钮，在DOM中也是可以操作的：

```
var runButton = document.getElementById("runButton");
runButton.value = "Please Execute This Script as Soon as Possible";
```

但为何止步于此呢？你不可能有太多的按钮：

```javascript
var form = document.getElementById("scratch");
var newButton = document.createElement("input");
newButton.type = "button";
newButton.value = "I'm New! But I Do Nothing...";
form.appendChild(newButton);
```

（不用说，你真的应该输入并运行这些内容，以最大程度地从你所阅读的内容中受益——这里没有截图可以让你轻松过关。）

### 5.2.2 为了乐趣和收益的元素和ID

HTML定义了除了我们在基础练习页面中说明的那些之外的许多对象。为了让你在不要求从头开始编写整个网页的情况下熟悉更多的DOM元素，我们移动到一个包含更多可操作对象的新练习页面。你可以在图5.4中看到此页面，并可以在http://javascript.cs.lmu.edu/playground在线访问。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_70_0.png)

**图5.4** 一个包含更多你可以操作的DOM元素的JavaScript练习页面

在我们深入这个新页面之前，让我们解开我们迄今为止使用的一些属性的神秘面纱。顶级document对象（图5.3）具有以下功能：

- **`getElementById(name)`**：此功能定位并作为JavaScript对象返回其HTML id属性被设置为*name*的页面元素。

- **`createElement(type)`**：此功能创建一个新的HTML元素，就好像在*type*中指定的标签被写入原始HTML文件中一样。新元素尚未被添加到页面（`appendChild`功能会做到这一点），因此你可以将该元素视为存在于“暂存区”，以便你进一步自定义其属性。

所有动态HTML活动通常都是从调用`document.getElementById`开始的，以便“到达”你想要操作的DOM节点。然后，这种操作涉及读取或写入诸如以下属性：

- **`innerHTML`**：此属性，可用于对应于HTML块（如`<p> ... </p>`或`<div> ... </div>`）的节点，表示出现在该块的开始和结束标记之间的确切HTML代码。将此属性分配给一个新值会导致网页对应部分立即发生更改。

- **`value`**：此属性，可用于大多数请求用户输入的节点，表示该元素的当前内容，如文本字段中的文本、单选按钮的状态或列表中的当前选择。与`innerHTML`一样，将此属性分配给某个内容会立即修改网页中对应的元素。

document内的DOM节点也有它们自己的功能；其中，我们只使用了`appendChild(newElement)`。此功能将*newElement*添加到调用的DOM节点的子节点列表中。这相当于在页面的HTML源中插入一个新的HTML标签，位于对应于调用的DOM节点的标签内部。

到目前为止，我们描述了三项功能和两个属性。虽然这些很可能是你最常用的功能和属性，但DOM中提供了更多。要获取更全面的列表，诸如“JavaScript DOM属性”或“JavaScript DOM参考”的网络搜索应该会提供包含这些信息的网站。流行网站包括托管在http://www.w3schools.com/js/js_obj_htmldom.asp的网站。



http://www.mozilla.org/docs/dom，最后是万维网联盟（W3C）在 http://www.w3.org/DOM 定义的权威标准。这些网站中大多数都提供基于 DOM 中实际的**对象**、**函数**和**属性**名称的搜索功能或大纲，例如刚刚列出的那几项。

我们准备好开始使用新的练习页面了。访问你想要操作的元素（标签）的关键是使用 `getElementById`。但正如人们所说，能力越大，责任越大。HTML 源代码必须确保你将要操作的元素最初就被分配了 ID。这是 HTML-JavaScript 共生关系的一个关键方面：为了让 JavaScript 轻松获取（并操纵）网页，网页必须为脚本关心的标签加上标识符。

在网页中识别 ID 很容易。当在浏览器中查看我们新页面时，选择该浏览器的“查看源代码”、“页面源代码”或类似名称的命令。这会打开一个新窗口，显示该网页的 HTML 代码。每个带有 `id` 属性的标签（例如，`<p id="description">`）都是你可以通过 `getElementById` 访问的元素。

花点时间了解一下页面中带有 ID 的标签，然后输入以下脚本：

```javascript
// 获取我们所需的元素。
var input1 = document.getElementById("input1");
var input2 = document.getElementById("input2");
var status = document.getElementById("status");

// 读取所需的值。
var number1 = parseFloat(input1.value);
var number2 = parseFloat(input2.value);

// 写入结果。
status.innerHTML = number1 + " + " + number2 + " = " + (number1 + number2);
```

你刚刚写了一个简单的加法器！该脚本从页面中获取 `input1` 和 `input2` 文本字段，通过内置的 `parseFloat` 函数将这些字段中的文本（即它们的 `value` 属性）转换为数字，并将得到的数字相加。虽然加法本身可能很简单，但这个脚本旨在向你展示，通过对 HTML 元素审慎地分配 ID，借助 `getElementById`，访问和修改网页内容变得极其容易——包括那些需要用户输入的内容，例如输入字段。

- 2. 当然，这个加法器的正确性取决于 JavaScript 算术本身的正确性，正如第 2 章中所讨论的那样。

当然，页面上的标签和信息并没有真正显示“加法器”，因此让我们用下面的脚本相应地调整网页：

```javascript
document.getElementById("header").innerHTML =
    "一个简单的动态 HTML 加法器";
document.getElementById("introduction").innerHTML =
    "此页面用于相加两个数字。";
document.getElementById("instructions").innerHTML =
    "在下方每个字段中输入一个数字。 " +
    "将加法脚本粘贴到文本区域中， " +
    "然后点击<|Add|>按钮。";
document.getElementById("inputLabel1").innerHTML = "加数 1";
document.getElementById("inputLabel2").innerHTML = "加数 2";
document.getElementById("status").innerHTML = " = ";
document.getElementById("runButton").value = "相加";
// 让其他所有内容不可见。
var idsToHide = [ "checkBox", "checkLabel", "rock2", "rock3" ];
for (var index = 0; index < idsToHide.length; index++) {
    document.getElementById(idsToHide[index]).style.display = "none";
}
// 最后提醒我们需要单独的加法脚本
alert("别忘了粘贴/输入加法脚本！");
```

一旦运行此脚本，请将其替换为纯加法脚本。注意这些更改是如何“粘住”的，只要你不刷新页面，它们就会一直保留。你操纵的 JavaScript 对象会一直保留在页面上，直到新的页面被读取到浏览器窗口中。网页标志着 JavaScript“生命周期”的终点。当网页关闭、刷新或被替换时，对象、变量、函数以及其他所有内容都会被丢弃，以便被下一个页面中出现的任何 DOM/脚本/变量所取代。

下面这一系列单行代码展示了你并不局限于文本值或 `innerHTML` 属性；请随意运行最让你感兴趣的那几行。有时，一个单行操作可能会影响多个元素。例如，选择一个单选按钮会自动取消选择另一个单选按钮。此外，其中一行代码没有立即的可见效果，但会影响其后某些行的行为——你能找出这一行吗？

```javascript
document.getElementById("input1").disabled = true;
document.getElementById("check1").disabled = true;
document.getElementById("check2").checked = true;
document.getElementById("Radio2").checked = true;
// 单选按钮是互斥的
document.getElementById("Radio4").checked = true;
document.getElementById("password").value = "swordfish";
document.getElementById("password").readOnly = true;
document.getElementById("category").selectedIndex = 2;
document.getElementById("category").style["vertical-align"] = "bottom";
document.getElementById("wonder").multiple = true;
document.getElementById("wonder").style.float = "right";
document.getElementById("wonder").options[1].selected = true;
document.getElementById("wonder").options[3].selected = true;
document.getElementById("status").style.border = "medium outset #0f0";
document.getElementById("status").style["text-align"] = "right";
```

你可能已经注意到，那些纯粹是视觉性质的属性——那些仅影响 HTML 元素*外观*（例如，颜色、字体、边框、边距、可见性）的属性，而不是其数据或行为（例如，已选/未选、启用/禁用）——是通过一个名为 `style` 的中间属性来访问的。这些属性属于一个称为*层叠样式表 (CSS)* 的独立标准。不幸的是，CSS 本身又是一大堆额外的内容，因此超出了本书的范围。目前，在学习 CSS 时，你只需确保在查找与仅涉及外观的网页内容属性相关的信息时，将“CSS”作为搜索关键词即可。权威的 CSS 主页是 http://www.w3.org/Style/CSS。

在继续之前，花点时间欣赏一下，DOM 中确实有看似无穷无尽的对象和属性。熟练掌握这些东西的一种方法是找到可用的资源（通过书籍和在线参考），并在具有已知内容和 ID 的页面上（例如我们的练习页面）通过操纵这些属性进行实验。你可以随心所欲地更改、添加和删除事物，因为这很安全，因为你在动态模式下所做的一切都会在关闭窗口或访问其他网站时悄然消失。

### 5.2.3 事件

既然你已经看到脚本可以读取、写入并以其他方式完全控制网页内容，你脑海中可能会出现一个先有鸡还是先有蛋的问题：谁在运行脚本？对于之前的练习页面，你是先编写代码，然后点击*运行*。但在实际应用中，当然不是这样的。脚本只是“发生”了。本节专门讨论这些脚本是如何发生的，使用 HTML/JavaScript 的事件机制。

*事件*是程序生命周期内可能发生的、位于当前正在执行的代码之外的事物。如果程序关心某个特定事件——例如，它可能需要响应鼠标点击——那么就会为该事件设置一个*事件处理程序*。处理程序没有什么花哨的；它只是一个函数。事件处理程序与其他函数的区别在于，一旦设置好，它们会在事件发生时被“*自动*”调用^3。

- 3. 是的，你猜对了——这个话题的内容超出了本书的范围，还有很多可以说。

大多数时候，事件指的是用户执行的操作。例如，鼠标活动触发“鼠标事件”，键盘操作触发“按键事件”，等等。如果你仔细想想，这类用户活动确实很适合事件：用户可以随时移动或点击鼠标，随时按键，或随时做任何其他事情。因此，你的程序响应该类活动的唯一方式是通过事件处理程序。虽然*确实*存在非用户触发的事件；你将在 5.3 节中阅读到一个特别有用的例子。但就目前而言，让我们关注用户可能会做的事情。

页面 `http://javascript.cs.lmu.edu/playground` 默认不会以任何自定义方式处理事件。让我们添加一个简单的事件处理程序以开始：

```javascript
document.getElementById("header").onclick = function() { alert(this.innerHTML); };
```

当你运行这个脚本时，似乎什么也不会发生。但是，确实*有*事情发生：页面已被指示处理 ID 为 *header* 的页面元素上的*点击*事件。这个元素恰好是页面的大标题——现在点击它，看看会发生什么。

很简单，也许也不是很有用。这里有一个你在“真实世界”中更可能看到的东西：再次将其输入到 `http://javascript.cs.lmu.edu/playground` 中，然后运行脚本。

```javascript
// 启用或禁用类别下拉菜单。
var setCategoryEnabled = function(enabled) {
    // 回想一下，JavaScript 中的 ! 意味着“非”。
    document.getElementById("category").disabled = !enabled;
};

// 根据“Check me”复选框是否被选中来启用或禁用类别下拉菜单。
var handleCheckClick = function() {
    setCategoryEnabled(this.checked);
};

// 同步下拉菜单和复选框。
setCategoryEnabled(document.getElementById("check").checked);

// 设置事件处理程序。
document.getElementById("check").onclick = handleCheckClick;
```




运行此脚本后，点击复选框（这对应于切换其 `checked` 属性）将通过其 `disabled` 属性相应地启用或禁用 `Category` 下拉菜单。`handleCheckClick` 是复选框 `mouse click` 事件的事件处理程序。这个特定的事件处理程序说明了这些函数的另一个独特属性：当由事件调用时，某些属性会被重新赋值。`this` 被设置为指向触发该事件的 DOM 元素，因此我们可以使用 `this.checked`，而无需先调用 `getElementById`。此外，尽管本示例中未使用，`event` 被设置为一个表示事件本身的对象。这些事件对象保存有关刚刚发生的事件的补充信息。可用的信息取决于事件类型。例如，对于鼠标事件，你可能想知道事件的鼠标坐标。对于按键事件，你可能想知道当时是否按住了 Shift 键。你可以查阅动态 HTML/DOM/JavaScript 参考网站，以获取可用事件的完整列表，以及它们在相应事件对象中提供的信息。

下面是另一个脚本，它展示了一些更多的标准事件，包括在事件处理程序调用中访问前面提到的事件对象：

```javascript
/* Eliminates all nondigits from the given string. */
var restrictToDigits = function(string) {
    return string.replace(/[^\d]/g, "");
};

/* Checks if the given value is all digits. */
var isAllDigits = function(string) {
    return string.match(/^[\d]+$/);
};

/* Rejects nondigit keypresses. */
var handleInputKeyPress = function() {
    // Yes, this is slightly overkill because we are sure to have
    // a one-character string, but it still works.
    if (!isAllDigits(String.fromCharCode(event.charCode))) {
        event.preventDefault();
    }
};

/* Rejects nondigits in this.value, and reselects the text field. */
var handleInputBlur = function() {
    if (!isAllDigits(this.value)) {
        alert("Sorry, only 0-9 are allowed here.");
        this.value = restrictToDigits(this.value);
        this.select();
    }
};

document.getElementById("input1").onkeypress = handleInputKeyPress;
document.getElementById("input2").onblur = handleInputBlur;
```

运行此脚本后，尝试在页面的 *输入 1* 和 *输入 2* 字段中输入值。如果一切顺利，*输入 1* 现在应只接受数字 0 到 9，所有其他字符都会被拒绝。完成此任务的方式揭示了事件机制的一个新方面：*事件传播*。“正常”的按钮点击、文本字段编辑和其他活动实际上也是由事件处理程序完成的——它们是自动“安装”在 DOM 节点中的*默认处理程序*。此外，元素可以位于元素内部——父元素可能具有某个事件的事件处理程序，但其子元素没有。这就是*传播*发挥作用的地方：触发时，事件首先传递给自定义处理程序（如果有）。自定义处理程序之后是该“最近”元素的默认处理程序；当没有默认处理程序时（例如对于通常“惰性”的元素，包括段落或标题），事件然后传递给元素的父元素，依此类推，直到*某个东西*处理它或到达 DOM 树的根节点。

关于事件传播还有更多细节和注意事项（特别是在浏览器之间的差异方面），但与其他领域一样，本书不是讨论它们的地方。归根结底，无论是由脚本分配还是默认安装，多个处理程序都有机会响应事件。

对于文本输入字段，按键的默认处理程序会将所按键表示的字符插入字段中。在我们的数字限制器的情况下，我们并不总是希望发生这种情况；我们希望只有*数字*被输入到文本字段中。这就是 preventDefault 函数发挥作用的地方。调用此函数会告诉 JavaScript“就在这里停止”——换句话说，不要将事件*传播*到默认事件处理程序。因此，当我们的自定义处理程序捕获到非数字时，preventDefault() 会将它们视为从未发生过（从*输入 1* 的默认按键事件处理程序的角度来看）。

*输入 2* 也将只接受数字 0 到 9，但仅在你按 Tab 键离开该字段或单击另一个控件后才检查是否符合此标准。如果*输入 2* 中的值包含 0–9 以外的任何内容，当该字段失去*焦点*（即，它不再是按键的目标）时，你会收到相应的警报消息。焦点的变化（即，成为或不再是按键的接收者）与鼠标点击或按键一样是一种事件。当元素获得焦点（例如，通过 Tab 键进入或单击它）时，会发生 onfocus 事件。当元素*失去*焦点（例如，通过 Tab 键离开或单击另一个元素）时，动态 HTML 通过调用 onblur 来玩一点文字游戏（即，“focus”的反义词是“blur”——明白了吗？）。

当然，你（几乎）从未见过由用户输入并运行的代码所分配的事件处理。相反，我们使用的动态网页“就是知道”如何处理事件。实质上，这些页面所做的事情与你刚才所做的没有什么不同。相反，这些小型事件脚本已经作为网页文件的一部分包含在内，包括将它们编码为 HTML 标签属性的选项。

要查看直接在页面的 HTML 源代码中设置的事件处理，请访问 http://javascript.cs.lmu.edu/boxes。此页面显示了一些 HTML 框，你可以拖动它们。当鼠标滚过它们时，它们也会“亮起”。如果你查看 boxes.html 的 HTML 源代码，你会看到这样的标签：

```
<div id="box"
     class="box"
     style="left: 100px; top: 100px; width: 200px; height: 150px;"
     onmouseover="highlight(this);"
     onmouseout="unhighlight(this);"
     onclick="startHere(this, event);"
     onmouseup="endHere(this, event);">Hello world!</div>
```

这些标签展示了如何将事件处理程序脚本写入 HTML 源代码。每个已知的用户界面事件都有一个对应的 HTML 属性，例如 onclick、onmouseout、onmouseover、onkeydown 等等，其内容或值应为 JavaScript 代码。当用户对 HTML 元素执行某些操作（例如，在其上按住鼠标按钮）时，Web 浏览器会检查该操作是否已通过相应的 on-whatever 属性与脚本关联。如果存在这样的脚本，则会调用它，之后事件会被传播以进行默认处理（例如，填充文本字段、高亮显示选择），除非另有要求（回想一下前面提到的 preventDefault）。

有了事件，动态 HTML 就完善成了一个完整、自包含的包。当你访问动态 HTML 网站时，Web 浏览器会加载 HTML 源代码。此源代码会作为网页显示给用户，同时作为 document 对象暴露给 JavaScript。当用户阅读网页时，他或她可能会移动鼠标、单击某处、按下某个键或做其他事情。如果这些事件中的任何一个已与脚本关联，那么浏览器就会运行该脚本。十有八九，脚本会访问 DOM 并以某种方式操作它，通过更改某个值或添加/删除元素。脚本完成后，用户又回到查看网页，而该网页现在与浏览器最初读取的网页不同。循环继续，直到用户请求新的网页。然后循环重新开始。这些事件循环无限进行，直到用户退出 Web 浏览器。

### 5.2.4 打包动态 HTML 网站

虽然本书所呈现的内容之外肯定还有更多内容，但（1）用于直接读取和/或写入网页内容的 DOM，加上（2）用于响应网页中用户活动的事件，这些核心思想构成了动态 HTML 的基础。在我们超越这一基础之前，让我们稍作休息，快速检查一下这种 HTML/JavaScript 组合是如何交付给 Web 浏览器的。

在上一节中，事件处理程序被指定为直接设置在 HTML 标签内的 JavaScript 片段。这是将 JavaScript“引入”网页的一种方式。另外两种机制也常用于此目的：

-   将 JavaScript 直接包含在 HTML 内容中
-   链接到单独下载的 JavaScript 文件

这两种机制实际上都使用同一个 HTML 标签：*script*。根据你使用该标签的方式，浏览器要么调用网页中直接找到的 JavaScript，要么加载单独的文件然后运行它。

以下是 *script* 的“直接包含”版本：

```
<script type="text/javascript">
    var displayMessage = function(message) {
        document.getElementById("message").innerHTML = message;
    };
</script>
```

当 Web 浏览器到达网页的这一部分时，它会执行包含的代码。在这个特定示例中，结果应该是 *displayMessage* 函数的定义。后续的 *script* 标签以及事件处理程序现在将能够根据需要调用此函数。

要引用单独的文件，需要向 *script* 标签添加一个 *src* 属性：

```
<script type="text/javascript" src="messageUtilities.js"></script>
```

遇到此标签后，Web 浏览器将从与原始 HTML 相同的位置下载 *messageUtilities.js* 中的 JavaScript 代码，然后执行该文件的内容。例如，如果 *messageUtilities.js* 定义了一个 *emailMessage* 函数，那么加载 *messageUtilities.js* 文件后，该函数将被定义。如果 *messageUtilities.js* 定义了一个顶级 *timestamp* 变量，那么该变量将可被该网页中的任何其他 JavaScript 代码访问。




### 5.2.5 在 HTML 中包含 JavaScript 代码

当提供了单独的脚本文件时，script 标签的主体部分将被忽略。不要麻烦去做这样的事情：

```html
<script type="text/javascript" src="messageUtilities.js">
    var displayHelp = function() {
        alert("Please visit our support website.");
    };
</script>
```

在这种情况下，messageUtilities.js 中的代码会被下载并执行，但定义 displayHelp 函数的代码会被忽略，因此 displayHelp 永远不会被定义。只需将此拆分为单独的 script 标签——你可以在 HTML 文件中包含任意数量的 script 标签，无论哪种类型。浏览器会将所有这些标签视为一个大的脚本，其中的代码按照标签出现的顺序执行。

这些 JavaScript 包含机制共同构建了一个整体的 JavaScript 环境，后续的所有脚本都在此环境中运行。因此，动态 HTML 站点典型的 JavaScript 内容（无论是直接包含在 HTML 中还是从单独的文件加载），主要由函数和变量定义组成。当页面被浏览器加载和渲染时，这些函数和变量会累积地变得可访问。当页面加载完成时，用户在该页面上的活动会触发事件，从而调用这些已定义的函数或访问这些变量（按需）。

构建起来的 JavaScript 环境保持有效，直到加载下一个网页，无论是通过用户点击链接还是重新加载同一个网页。因此，早期示例中定义的 displayMessage 函数将在 Web 浏览器停留在定义它的页面上时一直存在。如果浏览器加载一个新页面，该函数就会消失。如果浏览器重新加载页面，displayMessage 仍然可用，但幕后实际发生的是，“旧的” displayMessage 函数被丢弃，页面的 script 标签再次定义了一次该函数。

### 5.2.6 其他相关的内置对象

除了 `document`（它是网页内容和结构的 JavaScript 对象表示）之外，还有其他与 Web 浏览器相关的 JavaScript 对象可用。我们在此仅列出它们，并将完整细节留给本书以外的资料：

- `window` 显示网页的窗口。
- `navigator` Web 浏览器应用程序本身。
- `screen` 用户的显示屏幕。

使用这些对象与使用 document 非常相似——它们始终可用，你可以通过访问其属性来读写它们，你可以通过访问它们定义的函数来让它们执行操作。区别在于，毕竟它们是不同的对象，所以它们具有的具体属性和函数将与 document 中的不同。一如既往，请查阅有关这些对象的更多详细信息，以了解所有精彩的细节。

### 5.2.7 定时或持续活动

对于动态 HTML 的最后一个章节，我们介绍两个与 Web 环境没有严格关系的函数，但它们对于赋予网页一种活跃的、“实时”的感觉非常有用。这些函数 setTimeout 和 setInterval 促进了*延迟*或*持续*的活动。换句话说，它们允许代码不在脚本中的确切位置运行，而是在未来的某个时间点甚至以预定义的间隔运行。

将此脚本输入 http://javascript.cs.lmu.edu/playground——但不要立即点击*运行*：

```javascript
var timeoutStr = document.getElementById("input1").value;
var timeout = parseFloat(timeoutStr) * 1000;
document.getElementById("status").innerHTML = "Wait for it...";
setTimeout(function() document.getElementById("status").innerHTML =
"Liftoff!", timeout);
```

在运行程序之前，在*输入 1*文本框中输入一个以秒为单位的数字。绿色状态区域应更改为*等待...*，并保持该状态达你输入的秒数。然后消息将更改为*发射！*

你刚刚使用 setTimeout 函数*延迟*调用 JavaScript 函数达特定的毫秒数（这解释了本节示例中大量出现的 1000）。setTimeout 立即返回，允许你的代码在延迟的函数在背景中“等待”指定时间量过的同时执行其他事情。在此期间，你的代码可能已经做了许多其他事情，包括额外的计算和处理事件。要看到这种行为的效果，在带有 setTimeout 的行后立即添加一个 alert 调用，然后再次运行脚本。注意 alert 框在你点击*运行*后立即出现，而*发射！*稍后出现（记得在*输入 1*中输入几秒，以便事情不会发生得太快）。

现在尝试这个程序：

```javascript
setInterval(function() document.getElementById("status").innerHTML =
new Date(); , 1000);
```

这次，你使用的是 setInterval。与 setTimeout 一样，setInterval 将函数调用延迟若干毫秒。与 setTimeout 不同，setInterval 在给定时间量（间隔）的暂停之间重复调用该函数。在前面的示例中，playground 页面的绿色状态区域获得当前日期和时间的逐秒更新。该函数被反复调用，几乎*永远*。如果不编写额外的代码，你需要重新加载页面、关闭浏览器窗口或访问一个新站点才能结束重复调用。

通过额外的代码，你可以更好地控制 setTimeout 和 setInterval。当被调用时，这些函数实际上会返回一些东西——一个值，用作代表超时或间隔函数所代表的特定“延迟调用”的标识符。这个标识符随后可以分别在 clearTimeout 和 clearInterval 中使用，以停止或取消待处理的函数调用。要使用这些函数，请按照此处所示的结构化你的代码：

```javascript
// 当开始超时或间隔时，保存返回的 ID。
var timeoutID = setTimeout(someFunction, someDuration);
var intervalID = setInterval(anotherFunction, anotherDuration);

/* ...任何其他代码都在这里运行... */

// 每当必须取消超时或间隔时，调用：
clearTimeout(timeoutID);
clearInterval(intervalID);
```

访问 http://javascript.cs.lmu.edu/deferred 可以具体演示这一系列函数。你也可以使用该网页回顾 HTML 和 JavaScript 文件是如何打包的，如 5.2.5 节所述。

此时，你应该已经具备充分理解 5.1 节中介绍电话转换页面所需的信息。现在是重温 http://javascript.cs.lmu.edu/phone-form 的好时机，看看迄今为止描述的 JavaScript 交互概念如何结合在一起，产生一个相对有用且（我们希望）相当易懂的基于浏览器的应用程序。

当你准备好的时候，我们可以继续并用 Ajax 的介绍来结束这本书，它将 JavaScript 和动态 HTML 与 Web 的其余部分结合起来，以实现这些技术中的每一个的完全交互潜力。

## 5.3 Ajax 简介

恭喜你——你几乎完成了。通过这本书走到这一步，你应该现在知道，除了其他事情之外：

- JavaScript 脚本/编程语言的整体外观（语法）和含义（语义）（第 1 至 4 章）
- Web 浏览器如何从以 document 开始的 JavaScript 对象树中“暴露”网页的 HTML 内容（5.2.1 节）
- 用户与网页的交互如何触发 JavaScript 代码以更改网页的当前内容或以其他方式响应用户的活动（5.2.3 节）

这些知识构成了开发浏览器应用程序（如 5.1 节中所示）的基础。此类网页本质上是可下载的应用程序，可以在 Web 浏览器内运行，无需额外的插件或（操作系统的）“本机”代码。

通过所有这一切，Web 的最后一个方面仍未使用——那就是 Web 本身。没有网页是一个孤岛；任何特定网站的用途和力量至少部分源于其对互联网上其他站点的访问/连接。到目前为止，你见过的唯一连接机制是链接或锚点——一个显式的 HTML 标签，当点击时，使 Web 浏览器丢弃其当前网页的内容并整体重新加载另一个页面——以及 script 标签的 src 变体，它使浏览器从 Web 下载并运行 .js 文件。然而，它是可能的在单个网页内部与 Web 进行通信，而不导致完整的 HTML 下载和渲染序列重新开始。这种能力，与 JavaScript 和动态 HTML 相结合，构成了 Ajax（异步 JavaScript 和 XML）的基础。与本书的其余部分一样，我们无法完全详细地涵盖 Ajax，但本节确实向你介绍了其主要概念和机制。

## 5.3.1 Ajax 在行动

要看到 Ajax 在行动，通常你只需要查看任何声称使用“Web 2.0”技术的网站。滚动地图或列表、实时更新以及不更改地址或不加载整个新页面的动态过滤器，很可能使用 Ajax 来实现这些效果。对于一个简单的示例，其代码短到易于消化，我们编写了一个小的 Ajax 风格应用程序，你可以在 http://javascript.cs1mu.edu/ajax-example 访问。

你可以使用 Web 浏览器的查看源代码功能来查看该示例应用程序的 HTML（从而查看 DOM）。要看到驱动此示例的 JavaScript 代码，在 HTML 源代码中找到 script 标签，识别页面引用的 JavaScript 文件（src 属性），并将该文件加载到浏览器中（如果你不记得这个过程是如何工作的，请回顾 5.2.4 节）。




浏览一下源代码，注意哪些看起来熟悉、哪些不熟悉。在本 Ajax 介绍结束时，你应该会对整个机制有一个总体认识。

## 5.3.2 秘密成分：XMLHttpRequest

Ajax 风格网页（呃，*应用程序*）的核心特征是，它可以在*不*从一个网页位置跳转到另一个网页位置的情况下发送和接收新信息。动态 HTML 处理用户活动，并将其解释为要发送回互联网上服务器的新信息。这些信息一旦发送，通常会引发该服务器的响应，响应通常包含新的或更新的信息，现在必须将其显示回给用户。此时，动态 HTML 再次接管，因为来自服务器的信息被反馈到 DOM 中，从而导致网页内容更新。

这种连接有一个限制：出于安全目的，Ajax 应用程序*只能*从托管原始 Ajax 网页的同一台服务器检索信息。例如，本文中的 Ajax 代码，你是通过 http://javascript.cs.lmu.edu 访问到的，只能与 http://javascript.cs.lmu.edu 建立网络连接。这种限制称为*沙箱安全模型*——它旨在保护你，使你免于获取那些会与互联网上任意机器建立各种连接的网页……这种行为往往可能是相当恶意的，却把责任完全推到你的计算机上！

记住这一注意事项后，我们继续看一些实际代码。为动态 HTML 添加 Ajax 的新成分是什么？毫不意外，它只是“另一个”内置 JavaScript 对象：XMLHttpRequest。如果某个网页浏览器的 JavaScript 环境包含 XMLHttpRequest，那么它就具备 Ajax 能力。快速搜索网络应该能让你获得这些浏览器的最新列表，不过到目前为止，除非你运行的是非常老旧的软件（按计算机年份算，而不是按人类年份算），否则你可以相当确信，你的浏览器——以及你的目标用户的浏览器——都会具备 XMLHttpRequest。

使用 XMLHttpRequest 很容易；更棘手的是弄清楚*何时*使用它（稍后我们会更详细地讨论这个问题）。事实上，你可以在通常的地方——一个 JavaScript 草稿页——创建并调用 XMLHttpRequest。将这段脚本输入到 http://javascript.cs.lmu.edu/playground 的“增强”版本中，或者直接访问 http://javascript.cs.lmu.edu/playground/ajax 来跳过输入：

```javascript
// Set up some objects that everyone will want to see.
var xmlHttp;
var status = document.getElementById("status");

/*
 * This function handles changes to a request's state.
 */
var stateChanged = function() {
    var state = xmlHttp.readyState;
    switch (state) {
        case 0: status.innerHTML += "Not initialized."; break;
        case 1: status.innerHTML += "Setup"; break;
        case 2: status.innerHTML += "...Sent"; break;
        case 3: status.innerHTML += "...In Process"; break;
        case 4: status.innerHTML += "...Complete";
            // Deal with the data here.
            break;
    }
};

// This is the main script sequence.
status.innerHTML = "";
if (XMLHttpRequest) {
    xmlHttp = new XMLHttpRequest();
    xmlHttp.onreadystatechange = stateChanged;

    // We expect a URL in Input 1.
    xmlHttp.open("GET", document.getElementById("input1").value, true);
    xmlHttp.send(null);
} else {
    status.innerHTML = "Sorry, no AJAX!";
}
```

要查看这段脚本的实际效果，请在 *输入 1* 文本框中输入任何以 http://javascript.cs.lmu.edu 开头的 URL（因为这是提供该页面的站点），单击 *运行*，然后观察绿色的状态区域。会发生什么？你应该会看到文本逐渐累积成类似这样的内容：

*设置...已发送...处理中...处理中...处理中...完成*

你刚刚发出了第一个 Ajax 风格的 HTTP 请求！让我们分解这段脚本，看看发生了什么。

脚本首先声明了后面将需要的两个对象的变量：XMLHttpRequest 和网页上的状态区域。为 status 变量赋值只是为了简洁（我们不想一遍又一遍地写 `document.getElementById("status")`），但我们绝对需要保留对 XMLHttpRequest 的引用。变量之后是函数 *stateChanged*，然后是主序列。

在清空状态区域后，脚本从这一行开始：

```
if (XMLHttpRequest) {
```

对于当前浏览器版本，这一行是对 Ajax 就绪状态的简单而优雅的检查——我们只是测试内置 XMLHttpRequest 对象是否存在。如果 XMLHttpRequest 已定义，那么 if 条件求值为 true，我们继续执行 Ajax 活动；否则，它求值为 false，网页应该以某种优雅的方式处理 Ajax 不可用的情况。在我们的示例中，网页通过绿色状态区域警告用户 Ajax 不可用。[^4]

[^4]: 如果你希望支持那些已具备 Ajax 能力但使用不同请求机制的较旧浏览器，这一行会膨胀成一个接近整页长的函数。为了简洁，而且较旧的浏览器最终无论如何都会被淘汰，我们把这个包含性更强但长得多的版本留给你自己去查找。有一天，这一检查甚至可能不再必要，因为可以合理地假设所有当前浏览器都将具备 Ajax 能力。

一旦我们知道可以“执行”Ajax，脚本就会继续基于 XMLHttpRequest 原型创建一个新对象。该 if 块的其余部分会赋值一个属性并调用两个函数。我们先看这些函数：

-   **open**：此函数定义 XMLHttpRequest 对象要建立的连接。第一个参数是用于连接的方法（常见的是“GET”、“PUT”和“POST”，但还有更多）；第二个参数是要访问的 URL；第三个参数说明连接是否应为异步（即，是否在继续之前等待它完成）。示例脚本使用“GET”方法，将你在运行脚本前输入到输入 1 字段中的任何内容作为 URL，并设为 true。当然，我们希望连接是异步的：毕竟这是 Ajax 中的第一个“A”。
-   **send**：此函数实际启动连接，并且如果适用，可以包含一些内容（其唯一参数）。在示例脚本的情况下，我们发送请求时不附带额外信息。

在 `xmlHttp.send(null);` 之后，脚本就“结束”了——没有其他代码要运行。看起来很奇怪？乍一看或许如此，但别忘了我们跳过了这一行：

```
xmlHttp.onreadystatechange = stateChanged;
```

从整体、结构的角度来看，这一赋值也许是脚本中最重要的部分。onreadystatechange 属性应当保存当 XMLHttpRequest 对象发生某些事情时要调用的 JavaScript 函数。你不会在自己的脚本中调用这个函数，但浏览器会。而且确实会。

听起来很熟悉？似曾相识？当然啦！——onreadystatechange 是一个事件。虽然它不像 onclick、onblur 和 onkeyup 那样与网页上的组件相关联，但它的行为方式相同：通过设置这个属性，你为 XMLHttpRequest “设置”了一些在发生某些事情时要调用的代码，然后就这样放着，直到在你的代码之外的某个地方，环境检测到“某些事情”发生并调用被赋值的函数。因此，XMLHttpRequest 是事件驱动的，就像动态 HTML 一样，并且 XMLHttpRequest 更改的通知可以在函数被赋值后的任何时间触发事件处理程序，就像那些不可预测的用户鼠标和键盘事件一样。

此时，我们终于可以看看 stateChanged 函数了，我们现在知道它是每当 XMLHttpRequest 的“就绪状态”改变时的事件处理程序。事实上，readyState 是 XMLHttpRequest 的另一个属性，正如在 stateChanged 的函数体中所见。在这个示例脚本中，stateChanged 只是将 readyState 的当前值显示在页面的状态组件上。你可能还记得 2.4.3 节中的 switch 语句。在这个例子中，readyState 可以取 0 到 4 的值，每个值基本上对应于脚本中显示的文本。我们在这里累积构建状态区域的 innerHTML，以展示 XMLHttpRequest 的状态如何在其连接过程中推进。

如本例所写，我们永远不会看到“未初始化”状态，因为如果 XMLHttpRequest 尚未初始化，就没有事件会触发 stateChanged。一旦调用 open，状态就会变为“设置”（试试不带 send() 行的脚本）。然后，我们可能会得到多次 stateChanged 调用，此时 readyState 为“处理中”。当 URL 处的内容完全加载后，状态变为“完成”。

即使状态没有改变，你也可能会得到多个“处理中”状态更改事件，因为“处理中”是 XMLHttpRequest 正在从 URL 的服务器接收数据的状态。由于传入的数据可能相当多，一个好的 XMLHttpRequest 实现应该让你随时了解情况，以防管道中有一些数据，而你的网页应用程序可能想对它们做些什么。

这大致涵盖了所给出的整个示例脚本。如果你理解这段脚本，你通常就理解了 XMLHttpRequest。一旦请求对象完成其工作，并稳定在 readyState === 4（即“已完成”、“已加载”、“已结束”），从技术上讲，XMLHttpRequest 的参与就结束了。但从 Ajax 的角度来看，还有一件事要做，那就是……

## 5.3.3 处理响应

你可以通过在 // Deal with the data. 注释和 the 之间添加一行，来完善 5.3.2 节中给出的入门 Ajax 脚本。



在 stateChanged 中的 break; 语句，使整个 case 4 分支看起来像这样：

```
case 4: status.innerHTML += "...Complete";
    // Deal with the data.
    document.getElementById("footer").innerHTML = xmlHttp.responseText;
    break;
```

在运行这个调整后的脚本版本之前，花点时间想一想，当你为想要输入到 Input 1 文本框中的任何 URL 点击 Run 时，你会在演练页面中看到什么。现在实际运行它。实际发生的情况与你预想的一致吗？

无论如何，那条单独的赋值语句访问了本书涵盖的最后一个 XMLHttpRequest 属性：responseText。简单地说，该属性在 HTTP 连接完成后保存服务器对请求响应的确切内容。我们如何处理该内容现在完全取决于我们自己。

在示例草稿脚本中，内容很可能是 HTML 源代码，因为要求你提供一个 URL 作为输入。这应该能解释你看到的内容——注意，responseText 被直接赋值为页面页脚组件的 innerHTML 属性。当以这种方式给该属性赋值时，浏览器会像渲染任何其他网页一样尝试渲染这段文本。当然，这些内容看起来很可能与你以“正常”方式访问该 URL 时看到的内容完全不同，但一些片段应该仍可辨认。造成这种差异的原因可能有很多，但总体上是由于你检索到的内容原本是要作为独立网页查看的，而不是嵌入另一个页面的 HTML 中。

这里的重点不在于你成功地把某个网站的内容塞进了页面，而在于你可以自由地对从服务器收到的信息做任何你想做的事。既然你已经了解了 XMLHttpRequest，就可以更仔细地查看 5.3.1 节中完整可运行的 Ajax 示例的源代码。具体来说，找到传给请求的 open 函数的 URL。如果你把该 URL 直接输入 Web 浏览器，你应该看到的不是网页，而是纯文本。然而，这段纯文本包含最终会在动态网页上美观显示的原始信息。

那么，这就是典型 Ajax 周期的最后阶段：服务器内容已被接收，现在驻留在请求对象的 responseText 属性中。现在可以以某种方式将这些内容呈现给用户。最终，responseText 会按需进行加工或处理，从而引发对 DOM 中某处某个组件属性的赋值。如果处理得当，这些信息会以可视方式呈现，用户看到这些信息，而他或她的后续操作现在可能会基于这些信息。

## 5.3.4 Ajax 的总体结构

到现在你可能已经注意到，一个有效的 Ajax 应用不能只是“临时拼凑”出来的。相反，创建一个这样的应用需要真正的规划、设计和规范。回顾一下，一个完整的 Ajax 应用由以下主要部分组成：

- 应用中涉及数据的*模型*。最初呈现哪些信息？当用户与网页交互时，用户将提供哪些新信息？必须根据用户输入从 Web 检索哪些更新信息？这些信息如何转换回网页？
- 以用户最初访问的网页形式呈现的、经过精心规划的*视图*。该网页必须正确标识所有相关组件（通过 HTML 标签中的 id 属性），以便 JavaScript 轻松操作。传出信息来自文本框、按钮和选择列表等交互组件，而传入信息几乎可以出现在页面上的任何位置。
- 一组有效*控制*应用行为的 JavaScript 函数。这些函数决定信息何时以及如何从一个地方移动到另一个地方。在原始 HTML 中正确设置事件处理程序（例如 onclick、onfocus、onkeyup）有助于触发交互周期，因为它允许浏览器在用户执行感兴趣的操作时调用正确的 JavaScript 代码。由这些事件触发的代码随后可以完全在本地操作内容（例如，更改其他控件的状态、更新它们的值、修改其他显示的信息），或者通过 XMLHttpRequest 从网络获取新信息。当新信息到达时，由 onreadystatechange 事件处理程序触发的代码会相应地更新显示内容。正是后一种活动构成了现在所谓的 Ajax 风格编程的基础。

“控制”也不一定必须由用户触发。在没有明显浏览器重新加载的情况下表现出“实时更新”行为的网页，通常具有持续活动，这些活动通过 JavaScript 内置的 setTimeout 或 setInterval 函数设置，并在设定时间自动触发。这也构成一种控制形式，最终具有相同的结构：在某个时刻，调用一个函数，该函数使用 XMLHttpRequest 来启动网页内容的自动更新。

随着你进一步深入 Ajax，请牢记这一总体结构。它将有助于“校准”关于使用哪种技术或机制以及何时使用的决策，同时使你的 HTML 和 JavaScript 组合代码更易于理解和跟踪。⁵

5. 一些读者可能会认出这种结构和信息流就是 MVC（模型-视图-控制器）架构。它正是如此——如果你感兴趣，可以查一查。

## 5.3.5 XML 在哪里？

你可能已经注意到，本节使用的示例交换纯文本信息来完成工作——易读、易懂。但 Ajax 中的“X”不是代表“XML”吗？也就是可扩展标记语言（eXtensible Markup Language）？是的，确实如此——但也不是，Ajax 不一定使用 XML。在这方面，“Ajax”有点用词不当。但它听起来肯定比“AJAT”（文本）、“AJAPT”（纯文本）、“AJAD”（数据）或你能想到的任何其他替代方案更好。这只是许多技术人员仍然有的一种执念——我们仍然想要听起来很酷的首字母缩略词。

对于本书，我们选择省略 XML 的使用，因为它需要大量额外的背景知识。归根结底，除了纯文本之外，Ajax 风格的应用程序还可以与它们的服务器交换任何它们想要的信息：图像、文档，以及没错，XML。关键是选择最适合应用需求的数据格式。XML 能够表示结构化、可能复杂的信息，因此当交换的数据具有明确的结构和复杂性时，通常会使用 XML。但最终，它只是创建动态、信息丰富且高效的 Web 应用程序的众多选项之一。

## 本章小结

- 除了 alert 和 prompt 之外，网页是另一种允许用户与 JavaScript 程序交互的技术。
- 当前网页对 JavaScript 而言是内置的 document 对象，它像任何其他 JavaScript 对象一样具有属性、结构和函数。
- 网页的 JavaScript 对象表示称为文档对象模型（DOM）。与“常规”JavaScript 属性不同，DOM 属性通常与网页“热连接”，因此对属性的修改会立即导致网页可见内容发生变化——这就是动态 HTML（DHTML）名称的由来。
- JavaScript 代码通过事件响应用户活动，这些事件将相关网页元素上的用户操作或来自网络连接的传入数据与处理这些事件的脚本“挂接”起来。
- JavaScript 可以直接嵌入 HTML 代码，也可以从单独文件引用。这两种技术都使用 HTML script 标签。
- Ajax 编程风格由 DHTML 与“页面内”访问 Web 相结合而成，用于获取原本不属于该页面的新信息，尤其是基于用户输入的信息。

## 练习

- **1.** 运行第 64 页列出的单行代码，确保你确切知道每一条的作用。
  - **(a)** 找出没有立即产生可见效果的那条单行代码。
  - **(b)** 找出受那条“不可见”单行代码影响的其他单行代码。可以查阅资料，而不必通过试错来弄清楚。无论哪种方式，都请单独运行这些单行代码以验证你的答案。

- **2.** 将第 63 页加法器程序的最后一行改为与下面这行匹配（即，删除包围表达式 number1 + number2 的括号）：

```
status.innerHTML = number1 + " + " + number2 + " = " +
number1 + number2;
```

运行这个新版本的加法器。它与原始版本有什么不同？那些被删除的括号原本起什么作用？

- **3.** 在大多数图形用户界面（GUI）上，复选框和单选按钮不仅控件本身“可点击”，其关联标签也“可点击”（例如，当典型的原生 GUI 显示一个“□ 不再显示”复选框时，点击*复选框本身*或“不再显示”标签中的*任一*都会切换该控件）。网页上并非如此：默认情况下，复选框或单选按钮的标签*不会*响应鼠标点击。编写一个 HTML/JavaScript 组合，为网页复选框和单选按钮实现标准 GUI 行为。

- **4.** 修改 5.2.2 节中的脚本，使演练页面变成一个基本计算器。
  - **(a)** 编写一个基于第 64 页脚本的设置脚本，修改页面，使单选按钮分别重新标记为 +、−、× 和 ÷。



(b) 根据第63页的脚本，编写实际的计算器脚本：从文本字段中获取两个数字，对它们执行所选的算术运算，并将结果显示在绿色状态区域中。

5. 第67页的“数字限制器”示例对 Input 1 存在一个漏洞；可以向该字段输入非数字字符。你能找出这个漏洞吗（也就是说，用户可以通过哪些具体操作——当然，除了运行 JavaScript 代码之外——使 Input 1 接受非数字字符）？

6. 如果你长时间玩“盒子拖动器”示例（第69页提到，可从 http://javascript.cs.lmu.edu/boxes 获取），你会注意到它并不十分完美。有时拖动操作会“中止”，并使盒子处于不一致状态。

   - (a) 稍微试验一下这个示例。你能找出这种行为的一种可能解释吗？
   - (b) 你可能会如何解决这个问题？
   - (c) 把你的想法写成代码，看看它是否有效。

7. 实现一个简单的“找零”Web 应用。该应用应包含一个 HTML 文件，其中有一个输入字段，要求输入要用来找零的金额，以及一个 Make Change 按钮。点击按钮后，应在文本字段下方显示用户所给金额所需的25美分、10美分、5美分和1美分硬币数量。提供此功能的 JavaScript 应存放在单独的 .js 文件中；HTML 文件中直接包含的唯一 JavaScript 应是交付所需功能所需的事件处理程序。

8. 在 XMLHttpRequest 对象的生命周期中，它的 readyState 属性在什么时候会是 0，即“未初始化”？编写一个 JavaScript 程序来展示这一点。

9. 第76页的脚本在第79页做了调整，以便你可以在草稿页的页脚中看到由 XMLHttpRequest 检索到的文本或 HTML 内容。但此内容不一定是 HTML 或纯文本；它实际上可以是从 Web 下载的任何内容。修改 playground 页面和/或 JavaScript，以处理包含图像数据的响应。

10. Ajax 沙箱安全模型适用于已从 Web 下载的代码；作为文件驻留在你机器上的代码（即通过 Web 浏览器的“文件 | 打开”命令打开的代码）可以连接到任何内容。

   - (a) 将 http://javascript.cs.lmu.edu/playground 处的草稿页保存为你自己机器上的 HTML 文件，然后在 Web 浏览器中打开它。输入并运行第76页的脚本，并尝试访问不以 http://javascript.cs.lmu.edu/ 开头的 URL。与直接从 http://javascript.cs.lmu.edu/playground 执行相同操作相比，会发生什么？
   - (b) 你认为为什么本地文件会“豁免”于沙箱？

11. 阅读 http://javascript.cs.lmu.edu/ajax-sample 的源代码，回答以下问题：

   - (a) 该应用的 XMLHttpRequest 所调用的 URL 是什么样子（即它的格式是什么）？
   - (b) 尝试直接从 Web 浏览器访问这种格式的 URL。会发生什么？

12. 编写一个完全不同的 Web 页面，执行与 http://javascript.cs.lmu.edu/ajax-sample 处页面相同的任务，但具有完全属于你自己的外观和感觉。确保考虑到这个 Web 页面将由不同的机器提供（例如在你自己的计算机本地），同时仍然为 XMLHttpRequests 使用同一服务器。

## 后记

![](img/8b2f777e78c0b5f77130ace12a52e3b1_94_0.png)

当我们到达本书的结尾时，你可能已经注意到，我们以一篇引言开始，也以一篇引言结束。首先，我们向你介绍 JavaScript 作为一种编程语言；最后，我们以对 Ajax 的介绍收尾，这是 JavaScript 的一种极其强大的应用，能够通过 Web 交付真正具有交互性的软件。当然，这是有意为之：对于所有有价值的主题，都没有真正的终点，只有向其他（更深、更广）领域的过渡。你一开始把 JavaScript 看作一种纯粹的编程语言，没有伴随技术潮流和趋势而来的干扰或炒作。最后，想必你对这门语言有了更好的掌握，发现自己正处于使用 JavaScript 实现一类应用的临界点，这类应用已经改变了许多人使用万维网的方式，而其全部潜力尚未实现。

那么，你从这里往哪里走呢？假设这本小书已经引起了你的注意和兴趣，那么“任何地方”这个老生常谈的答案实际上并不算太离谱。我们当然没有涵盖 JavaScript 语言的全部内容（那需要一本长得多的书！），也没有提到当今现实世界中使用的许多专业 JavaScript 库。相反，我们有时使用“超出本书范围”或“把细节留给你”这样的说法。这些都是很好的起点：找到某个让你希望它被涵盖的内容，找到在这些领域深入细节的信息，并尝试应用这些信息。

- 如果你对 JavaScript 语言感兴趣，拿起一本语言参考书，你会在其中遇到高级而强大的特性，例如异常、反射、枚举，以及一种叫作“鸭子类型”的东西。进一步了解闭包和正则表达式。了解带标签语句、`typeof` 运算符、构造函数属性，以及神秘且备受诟病的 `eval` 函数。若干内置对象，例如 `Number` 和 `String`（及其原型），具有你可能觉得有用的属性。对于特别好奇的人，钻研参考书来回答诸如“为什么我在遍历对象属性时看不到 `isPrototypeOf`？”以及“为什么我不能从 `Object.prototype` 中删除构造函数属性？”之类的问题。

- 如果你有兴趣培养 JavaScript *编程*方面的专长以推进职业目标，请熟悉 JavaScript 工具和库，以及 HTML、XML 和 JSON 等相关技术。虽然工具确实来来去去，但我们认为可以稳妥地判断：（不可或缺的）JSLint [Cro02] 和（Firefox 专用的）Firebug 只要 JavaScript 本身仍然可行，就会继续可行。

无论你的兴趣在哪里，我们都很高兴在这本简短的书里给了你双重介绍。愿你拥有信心、技能和能力，能够*自己*去接触更多知识。

# 书籍网站指南

![](img/8b2f777e78c0b5f77130ace12a52e3b1_96_0.png)

示例网页和代码是充分利用本书不可或缺的一部分。以下是 http://javascript.cs.lmu.edu 上可用内容的列表。

- http://javascript.cs.lmu.edu/scratch
    一个基础的 JavaScript 草稿页，最适合用于学习语言和入门脚本。

- http://javascript.cs.lmu.edu/scratch/phrase-to-phone
    基础的 JavaScript 草稿页，其中第1.3节所示的入门脚本已预先输入到文本区域中。

- http://javascript.cs.lmu.edu/phone-to-phrase
    基础的 JavaScript 草稿页，其中第1.4节所示的脚本已预先输入到文本区域中。

- http://javascript.cs.lmu.edu/phone-form
    一个完整的动态 HTML 前端，用于第1.3节介绍的脚本，并附加了一些由第2章至第5章所涵盖的语言特性提供的功能。

- http://javascript.cs.lmu.edu/js/phoneConversion.js
    支持性 JavaScript 文件，定义了 http://javascript.cs.lmu.edu/phone-form 应用背后的核心功能。

- http://javascript.cs.lmu.edu/playground
    一个更高级的 JavaScript 草稿页，包含各类 HTML 元素，用于学习动态 HTML，可能还有一些 Ajax。

- http://javascript.cs.lmu.edu/boxes
    一个演示页面，展示动态 HTML 鼠标事件处理。

- `http://javascript.cs.lmu.edu/deferred`
    一个演示页面，展示使用 `setTimeout` 和 `setInterval` 的延迟执行。

- `http://javascript.cs.lmu.edu/ajax-sample`
    一个功能完整但简单的 Ajax 风格示例应用。

- `http://javascript.cs.lmu.edu/playground/ajax`
    高级 JavaScript 草稿页，其中第5.3.2节所示的入门 Ajax 脚本已预先输入到文本区域中。



## 术语表

**Ajax** 是 *异步 JavaScript 和 XML* 的缩写，是一种 JavaScript Web 编程风格：向服务器发出请求，并在不离开当前网页的情况下，稍后处理响应（通常为 XML，但不一定非得是 XML）。

**数组** 一组值，从 0 开始索引。真正的 JavaScript 数组具有 *length* 属性，如果脚本为其赋值，数组会扩展或收缩。

**字符** 一个命名的符号，例如 PLUS SIGN（加号）、MUSICAL SYMBOL F CLEF（音乐符号 F 谱号）、CHEROKEE LETTER QUV（切罗基字母 QUV）或 WHITE CHESS KNIGHT（白色国际象棋骑士）。不要将字符与 *字形* 混淆，字形是字符的图形表示。例如，两个不同的字母 LATIN CAPITAL LETTER P（拉丁大写字母 P）和 CYRILLIC CAPITAL LETTER ER（西里尔大写字母 ER）都可以用字形 P 表示；类似地，不同的字符 GREEK CAPITAL LETTER SIGMA（希腊大写字母 SIGMA）和 N-ARY SUMMATION（N 元求和）都可以用字形 Σ 表示。

**字符集** 字符的集合，每个字符都标记有一个唯一的整数，称为其 *码点*。例如，在 Unicode 字符集中，字符 CYRILLIC SMALL LETTER YU（西里尔小写字母 YU）的码点为 44E（十六进制）。当今常用的字符集有 Unicode、ASCII 和 ISO-8859-1。

**构造函数** 创建新对象的函数。

**DOM** 是 *文档对象模型* 的缩写，它将网页的结构和内容表示为一个 JavaScript 对象。

**事件** 诸如页面加载、按钮按下或按键之类的动作，脚本可能希望对其作出响应。

**表达式** 一段会被求值的代码。

**函数** 可被调用的代码，通常带有参数。与某些语言不同，JavaScript 将函数视为可以赋给变量并作为参数传递给其他函数的值。

**循环** 一段会被多次执行的代码，直到某个条件变为真（或假——但仔细想想，这基本上是一回事）。

**对象** 由命名属性组成的值。

**原型** 一个持有属性的对象，这些属性旨在由多个相似对象共享。

**脚本** 一系列旨在作为单个单元执行的语句。

**语句** 脚本中的一个执行单元。JavaScript 语句包括空语句、变量声明、求值、块、*if*、*for*、*while*、*continue*、*break*、*return*、*with*、*switch*、*throw* 和 *try*。

**字符串** 文本值。字符串可以看作符号或字符的序列。因此它们具有长度，并且字符串中的单个字符可以通过从零开始的数字索引访问。

**类型** 特定的一组值。JavaScript 中的所有值都属于六种类型之一：undefined、null、Boolean、number、string 或 object。

**Unicode** 一种国际标准化字符集，包含数十万个字符。它是 JavaScript 的原生字符集。

**变量** 值的命名“容器”。变量可以通过为其赋新值来更新。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_100_0.png)

## 参考文献

- [Cro01] Douglas Crockford。JavaScript：世界上最被误解的编程语言。http://javascript.crockford.com/javascript.html，2001。访问于 2008 年 5 月 24 日。
- [Cro02] Douglas Crockford。JSLint：JavaScript 验证器。http://www.jslint.com/，2002。访问于 2008 年 8 月 4 日。
- [Cro08a] Douglas Crockford。JavaScript：好的部分。O'Reilly Media，2008。
- [Cro08b] Douglas Crockford。JavaScript：世界上最被误解的编程语言已成为世界上最流行的编程语言。http://javascript.crockford.com/popular.html，2008。访问于 2008 年 5 月 24 日。
- [ECM99] ECMA。标准 ECMA-262，ECMAScript 语言规范，第 3 版。ECMA International，1999 年 12 月。http://www.ecma-international.org/publications/standards/Ecma-262.htm。
- [Fla06] David Flanagan。JavaScript：权威指南，第 5 版。O'Reilly Media，2006。
- [Sco05] Michael L. Scott。编程语言实用学。Morgan Kaufmann，2005。
- [Spo06] Joel Spolsky。你的编程语言能做到这一点吗？http://www.joelonsoftware.com/items/2006/08/01.html，2006。访问于 2008 年 5 月 31 日。
- [Uni06] Unicode 联盟。*Unicode 标准，第 5.0 版*。Addison-Wesley Professional，2006。
- [Uni08] Unicode, Inc.。Unicode 字符代码表。http://www.unicode.org/charts，2008。访问于 2008 年 6 月 13 日。

## 索引

- 活动对象，31，51
- Ajax，73
- 参数，30
- 算术运算符，*参见数值运算符*
- 数组，21
- 赋值，19
- 异步 JavaScript 和 XML，*参见 Ajax*
- 布尔表达式，14
- 布尔运算符，14
- *break 语句*，23，25
- 闭包，37
- 码点，16
- 注释，5，56
- 条件执行，*参见 if 语句*
- 构造函数，46
- *continue 语句*，25
- CSS，65
- 文档对象模型，*参见 DOM*
- DOM，57
  - 事件，*参见事件*
- DRY，35
- 动态 HTML，56
- 转义序列，17
- 事件，58，65
  - 处理程序，65，66，78，80
  - 对象，67
  - onblur，68
  - onclick，66
  - onkeypress，68
  - onmousedown，69
  - onmousemove，69
  - onmouseout，69
  - onmouseover，69
  - onmouseup，69
  - onreadystatechange，77
- 表达式，13
  - 布尔，*参见布尔表达式*
  - 条件，23
  - 数值，*参见数值表达式*
  - 字符串，*参见字符串表达式*
    - 转义序列，*参见转义序列*
- *for 语句*，7，24
- 函数，29，56
  - 参数，*参见参数*
  - 作为参数，35
  - 函数体，29
  - 内置
    - alert，2，4，7，51
    - clearInterval，73
    - clearTimeout，73
    - parseFloat，51，63
    - parseInt，51
    - prompt，4，7
    - setInterval，72
    - setTimeout，72
    - toLowerCase，4
    - toUpperCase，4
  - 调用者，30
    - 闭包，参见闭包
    - 参数，参见参数
    - 结果，参见 return 语句
  - 函数语句，35
- 全局对象，51
- 十六进制，16
- HTML，56
- if 语句，22
- Infinity，51
- 整数，16
- 循环，7，23
- 内存泄漏，43
- NaN，16，51
- null，13，19，43，45
- 数值表达式，14
- 数值运算符，15
- 对象，7，41
  - 内置，49，71
    - Array，49，51
    - Boolean，49，51
    - Date，49，51
    - document，51，58
    - Error，49
    - Function，4，49，51
    - Math，4，15，49
    - navigator，71
    - Number，49
    - Object，49，51
    - RegExp，49
    - screen，51，71
    - String，49
    - window，51，71
    - XMLHttpRequest，75
  - 构造函数，参见构造函数
  - 全局对象，参见全局对象
  - 字面量，41，43
  - 表示法，41
  - 属性，41
  - 原型，参见原型
  - 值，43
- 运算符
  - 算术，参见数值运算符
  - 布尔，参见布尔运算符
  - 数值，参见数值运算符
  - 字符串，参见字符串运算符
- 参数，29
- 原型，44
- 正则表达式，49
- 保留字，21
- return 语句，30
- 作用域，31
  - 作用域链，33，51
- 语句，22
  - break，参见 break 语句
  - continue，参见 continue 语句
  - 声明，22
  - 表达式，22
  - for，参见 for 语句
  - 函数语句，参见函数语句
  - if 语句，参见 if 语句
  - return，参见 return 语句
  - while，参见 while 语句
- 字符串，16
- 字符串表达式，16
- 字符串运算符，18
- *switch 语句*，23
- *switch 语句*，78
- *this*，46，67
- 类型转换，18
- undefined，13，19，21，31，51
  - undefined
    - 参数，31
    - 从函数返回，30
- Unicode，16
- 变量，19
  - 局部，32
  - 顶层，32，51
- *while 语句*，23





## JavaScript 编程语言

Ray Toal • John David N. Dionisio

*《JavaScript 编程语言》*简要介绍了 JavaScript 语言，如今它已成为每位程序员工具箱中的重要组成部分。这本实用的指南为有兴趣深入学习高级编程技能并探索 Web 开发的学生提供了 JavaScript 概览。

清晰简洁，*《JavaScript 编程语言》*是学习这门流行动态语言的优秀入门书，既适合单独使用，也适合与 Jones and Bartlett 的优秀计算机科学入门教材之一配合使用。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_107_0.png)

Jones and Bartlett 出版社  
40 Tall Pine Drive  
Sudbury, MA 01776  
978-443-5000  
info@jbpub.com  
www.jbpub.com

ISBN: 978-0-7637-6658-0

![](img/8b2f777e78c0b5f77130ace12a52e3b1_107_1.png)

9 780763 766580

71-AEH-661

