

必须在声明匿名函数的同一语句中执行此操作。这样做的语法如示例 9.13 所示。这种技巧称为模块模式。

```
(function() {
 statements;
 })();
```

## 示例 9.13 模块模式的语法模板

请注意此处所有各种圆括号和花括号。函数体仍然由 {} 花括号包围，但整体函数声明还必须包含在额外的一组圆括号中。在这些包围圆括号之后和之外，跟随另一组 () 以表示我们要调用刚刚声明的函数。此语法的字面意思是：“我想声明以下匿名函数，并且现在立即想要调用它。”

将该模式应用于我们之前的示例代码，会产生示例 9.14 中所示的代码

```
(function() {
 // @ global symbols declared (module pattern)
 var a = 42;
 var b = "hi";
 function f() { alert(a + b); }
 })();
```

## 示例 9.14 使用模块模式

如果你编写的代码可能会与其他脚本合并，或将来可能会合并，则使用模块模式被视为良好做法。

### 9.1.3 this 关键字

以非侵入式方式附加事件处理程序还有另一个我们尚未讨论的好处。附加后，事件处理程序会绑定到元素对象。这意味着处理程序函数的代码知道它正在监听哪个元素，并可以在其代码中引用该对象。引用元素对象的关键字是 this。

this
一个引用当前对象的关键字。在事件处理程序中，引用附加了处理程序的元素。

假设我们想要编写一个带有简单小费计算器的页面。用户将输入小计金额，然后单击三个按钮之一以指示 10%、15% 或 18% 的小费。单击按钮后，将计算并显示适当的小费金额。示例 9.15 显示了相关 HTML 代码。

```
<h1>Tip Calculator</h1>

<div>
$<input id="subtotal" type="text" size="5" /> subtotal <br />
<button id="tenpercent">10%</button>
<button id="fifteenpercent">15%</button>
<button id="eighteenpercent">18%</button>
<span id="total"></span>
</div>
```

## 小费计算器

![](img/b9238616310716971170a44e5b96fc70_363_0.png)

## 示例 9.15 小费计算器 HTML 代码

让我们编写代码来仅处理 10% 小费按钮。我们将设置一个 window.onload 处理程序，在单击 tenpercent 按钮时运行。（我们使用稍微简化的语法来做到这一点，调用 document.getElementById 并直接设置返回的 DOM 对象的 .onclick 属性。）示例 9.16 显示了代码。在 computeTip10 事件处理程序函数中，我们从页面获取小计金额并将其解析为实数。然后计算该金额的 10%，并将结果插入到 id 为 total 的 span 中。

```
window.onload = function() {
 document.getElementById("tenpercent").onclick = computeTip10;
};

// Computes proper tip amount based on the subtotal and 10% tip.
function computeTip10() {
 var subtotal = parseFloat(document.getElementById("subtotal").value);
 var tipAmount = subtotal * 10 / 100.0;
 document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## 示例 9.16 小费计算器初始 JavaScript 代码

如你所想象，15% 和 18% 小费的代码与 10% 小费的代码几乎相同。我们不想冗余地复制同一份代码三次。

> **常见错误**
> 尝试附加带参数的事件处理程序
> 
> 新学生常常错误地尝试附加带参数的事件处理程序。例如，在这个小费计算器程序中，学生试图编写一个接受小费百分比作为参数的 computeTip 函数，并在附加事件处理程序时调用该函数。示例 9.17 的代码没有正确附加其事件处理程序。

```
// This does not work!
window.onload = function() {
    document.getElementById("tenpercent").onclick
        = computeTip(10);
    document.getElementById("fifteenpercent").onclick
        = computeTip(15);
    document.getElementById("eighteenpercent").onclick
        = computeTip(18);
};
```

## 示例 9.17 常见错误：附加事件处理程序时传递参数

代码无法工作的原因是事件处理程序不能有参数。当你编写 computeTip(10) 时，你并不是将 computeTip 函数作为要稍后执行的事件处理程序来附加。你是在调用 computeTip 函数，无论它返回什么值都会被附加为 onclick 处理程序。该函数不返回任何内容，因此 onclick 处理程序被设置为 undefined。

这不是我们想要的；你可能会收到诸如 "subtotal is not defined" 或 "Tip: $NaN" 之类的错误。这是因为 computeTip 函数在 window.onload 处理程序中立即被调用，而不是在单击按钮时稍后调用。因此，DOM 对象尚未正确设置。

将相同的小费计算行为附加到每个按钮的正确方法是利用 this 关键字。我们可以在所有三个按钮上使用相同的事件处理程序。首先，我们将在 window.onload 处理程序中将相同的 computeTip 函数附加到所有三个按钮：

```
window.onload = function() {
    document.getElementById("tenpercent").onclick = computeTip;
    document.getElementById("fifteenpercent").onclick = computeTip;
    document.getElementById("eighteenpercent").onclick = computeTip;
};
```

当我们将 computeTip 附加到每个按钮时，这使得在 computeTip 的代码内部，我们可以通过 this 关键字引用每次单击的按钮的 DOM 对象。我们可以通过查看按钮中的 innerHTML 来找出来自该按钮的小费金额。innerHTML 文本将是诸如 "10%" 或 "18%" 之类的字符串。如果我们在此字符串上调用 JavaScript 的 parseInt 函数，它将剥离 % 符号并返回相应的整数，例如 10 或 18。示例 9.18 显示了代码。

```
// Computes proper tip amount based on the subtotal and tip percentage.
function computeTip() {
    var subtotal = parseFloat(document.getElementById("subtotal").value);
    var tipPercent = parseInt(this.innerHTML);
    var tipAmount = subtotal * tipPercent / 100.0;
    document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## 示例 9.18 改进的小费计算器事件处理程序

现在我们能够重用同一个事件处理程序来监听三个不同的元素，并且对每个被单击的元素都能做正确的事情。

在全局代码或常规函数（未绑定到任何对象或 DOM 元素的函数）中，this 引用指的是整个浏览器窗口，即全局 window 对象。通常，不鼓励引用或向全局对象分配属性。如果你的脚本正在按照前一章所述运行在严格模式下，则未绑定代码上的 this 引用将出于安全考虑指向 null 而不是 window。

在许多元素上共享一个事件处理程序只有在你以非侵入式方式在 JavaScript 代码中附加事件处理程序时才有效。如果你的事件处理程序以 HTML 中的属性形式“侵入式”附加，代码将无法正确绑定，this 关键字也无法按预期工作。在这样的代码中，this 实际上指的是全局 window 对象，这可能不是你想要的。原因很微妙，与将函数绑定到对象的概念有关。像 onclick 属性这样的侵入式处理程序从技术上讲将其代码包装在一个匿名块中，这会干扰我们希望将函数绑定到对象的方式。有关此问题的详细解释，请参阅本章末尾的参考资料部分，查找关于 this 关键字的 Quirksmode 链接。

## 自我检查

- 1. 什么是非侵入式 JavaScript？为什么使用侵入式 JavaScript 是不良风格，为了使 JavaScript 代码变得非侵入式，需要做哪些关键更改？
- 2. 六个全局 JavaScript DOM 对象是什么，每个对象分别代表什么？
- 3. 什么是“用户代理”字符串？为什么在 JavaScript 代码中检查浏览器名称和用户代理字符串，并使用它们的值来控制程序的行为或功能是不良做法？
- 4. 描述必须对上一章案例研究中的 Hangman JavaScript 代码进行哪些特定更改，以使其使用非侵入式 JavaScript。
- 5. 什么是匿名函数，它在 JavaScript 代码中如何有用？
- 6. 假设一个页面有以下 HTML 代码，包含四个代表美式足球得分选项的按钮。单击每个按钮时，相应的分数将添加到玩家的总分中。描述一种为该页面编写 JavaScript 代码的方法，通过使用 this 关键字来避免冗余。

```
<button id="touchdown">6 points (touchdown)</button>
<button id="fieldgoal">3 points (field goal)</button>
<button id="safety">2 points (safety/2-point conversion)</button>
<button id="extrapoint">1 point (extra point)</button>
<input id="total" type="text" value="0" />
```

