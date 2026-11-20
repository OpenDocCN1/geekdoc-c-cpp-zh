

## 抛出错误的优势

抛出自己的错误允许你提供浏览器将显示的确切文本。你不仅可以包含行号和列号，还可以包含成功调试问题所需的任何信息。我建议你始终在错误消息中包含函数名以及函数失败的原因。考虑以下函数：

```
function getDivs(element) {
    return element.getElementsByTagName("div");
}
```

此函数的目的是检索 element 的所有后代 <div> 元素。与 DOM 交互的函数经常会收到 null 值，而本应是 DOM 元素。如果将 null 传递给此函数会发生什么？你会得到诸如“object expected”之类的晦涩错误消息。然后你需要查看执行堆栈才能实际定位问题的来源。通过抛出错误，调试变得容易得多：

```
function getDivs(element) {
    if (element && element.getElementsByTagName) {
        return element.getElementsByTagName("div");
    } else {
        throw new Error("getDivs(): Argument must be a DOM element.");
    }
}
```

现在 getDivs() 会抛出错误，每当 element 不符合继续条件时，就会抛出一个非常明确说明问题的错误。如果此错误出现在浏览器控制台中，你会立即知道从哪里开始调试，并且最可能的原因是某个时刻检索 DOM 元素的调用返回了 null。

我喜欢将抛出错误视为为自己留下便利贴，说明某事失败的原因。

## 何时抛出错误

了解如何抛出错误只是方程式的一部分；了解何时抛出错误是另一部分。因为 JavaScript 没有类型或参数检查，许多开发人员错误地认为他们不应该为每个函数实现这种检查。这样做是不切实际的，并可能对脚本的整体性能产生不利影响。考虑这个函数，它试图实施过度严格的类型检查：

```
// Bad: Too much error checking
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  if (typeof className !== "string") {
    throw new Error("addClass(): Second argument must be a string.");
  }

  element.className += " " + className;
}
```

此函数只是向给定元素添加 CSS 类；然而，函数的大部分内容都用于错误检查。尽管在每个函数中检查每个参数（模仿静态类型语言）可能很诱人，但在 JavaScript 中这样做往往是过度的。关键是识别代码中可能以特定方式失败的部分，并且只在那里抛出错误。简而言之，只在错误已经会发生的地方抛出错误。

前一个示例中错误最可能的原因是将 null 引用传递给函数。如果第二个参数是 null、数字或布尔值，则不会抛出错误，因为 JavaScript 会将值强制转换为字符串。这可能意味着 DOM 元素的显示结果不符合预期，但这当然不算严重错误。因此，我只会检查 DOM 元素，如下所示：

```
// Good
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  element.className += " " + className;
}
```

如果函数只会由已知实体调用，则错误检查可能是不必要的（私有函数就是这种情况）；如果你无法提前识别函数将被调用的所有位置，那么你可能需要一些错误检查，并且更有可能从抛出自己的错误中受益。抛出错误的最佳位置是实用函数，例如 addClass() 函数，它是脚本环境的一般部分，可能在许多地方使用，这正是 JavaScript 库的情况。

所有 JavaScript 库都应该从其公共接口为已知错误条件抛出错误。jQuery、YUI 和 Dojo 等大型库无法预测你何时何地会调用它们的函数。它们的工作就是告诉你何时在做愚蠢的事情，因为你不应该为了弄清楚出了什么问题而调试库代码。错误的调用堆栈应该在库的接口处终止，而不应更深。没有什么比看到错误深入库中 12 个函数更糟糕的了；库开发人员有责任防止这种情况发生。

私有 JavaScript 库也是如此。许多 Web 应用程序都有自己的专有 JavaScript 库，要么与知名公共选项一起构建，要么代替它们构建。库的目标是让开发人员的生活更轻松，方法是提供远离肮脏实现细节的抽象。抛出错误有助于将那些肮脏的实现细节安全地隐藏在开发人员之外。

抛出错误的一些良好经验法则：

- 一旦你修复了难以调试的错误，尝试添加一两个自定义错误，以便在问题再次发生时能更轻松地解决它。
- 如果你在编写代码并想，“我希望 [something] 不会发生——那会真的搞乱这段代码”，那么当那个 something 发生时抛出一个错误。
- 如果你在编写将由你不认识的人使用的代码，请考虑他们可能会如何错误地使用该函数，并在这些情况下抛出错误。

请记住，目标不是防止错误——而是让错误在发生时更容易调试。

## try-catch 语句

JavaScript 提供 try-catch 语句，能够在错误由浏览器处理之前拦截抛出的错误。可能导致错误的代码位于 try 块中，处理错误的代码放入 catch 块。例如：

```
try {
  somethingThatMightCauseAnError();
} catch (ex) {
  handleError(ex);
}
```

当 try 块中发生错误时，执行立即停止并跳转到 catch 块，其中提供错误对象。你可以检查此对象以确定从错误中恢复的最佳行动方案。

还可以添加 finally 子句。finally 子句包含无论是否发生错误都将执行的代码。例如：

```
try {
  somethingThatMightCauseAnError();
} catch (ex) {
  handleError(ex);
} finally {
  continueDoingOtherStuff();
}
```

在某些情况下，finally 子句有点棘手。例如，如果 try 子句包含 return 语句，则直到 finally 被求值后才会实际返回。由于这种棘手性，finally 很少使用，但如果有必要，它是错误处理的强大工具。

## 抛出还是 try-catch？

通常，开发人员难以判断是应该抛出错误还是使用 try-catch 捕获错误。错误只应在应用程序堆栈的最深处抛出，如前面讨论的那样，这通常意味着 JavaScript 库。任何处理应用程序特定逻辑的代码都应该具有错误处理能力，因此应该捕获从较低级别组件抛出的错误。

应用程序逻辑始终知道它为何调用特定函数，因此最适合处理错误。永远不要有 catch 子句为空的 try-catch 语句；你应该始终以某种方式处理错误。例如，永远不要这样做：

```
// Bad
try {
    somethingThatMightCauseAnError();
} catch (ex) {
    // noop
}
```

如果你知道错误可能发生，那么你也应该知道如何从该错误中恢复。你从错误中恢复的方式在开发模式下可能与实际投入生产的内容不同，这没关系。重要的是你实际上在处理错误，而不是只是忽略它。

## 错误类型

ECMA-262 指定七种错误对象类型。这些类型由 JavaScript 引擎在发生各种错误条件时使用，也可以手动创建：

- **Error**：所有错误的基类型。引擎永远不会实际抛出。
- **EvalError**：在通过 eval() 执行代码时发生错误时抛出。
- **RangeError**：当数字超出其范围时抛出——例如，尝试创建包含 -20 个项目的数组（new Array(-20)）。这些错误在正常执行期间很少发生。
- **ReferenceError**：当期望对象但不可用时抛出——例如，尝试在 null 引用上调用方法。
- **SyntaxError**：当传递给 eval() 的代码有语法错误时抛出。

