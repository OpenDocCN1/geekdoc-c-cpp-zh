

## for-in 循环

for-in 循环用于遍历对象的属性。循环不是定义控制条件，而是有条不紊地遍历每个命名的对象属性，并将属性名返回到一个变量中，如下所示：

```
var prop;

for (prop in object) {
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

for-in 的一个问题是，它不仅返回实例属性，还返回从原型继承的属性。因此，在遍历自身对象的属性时，你可能会得到意想不到的结果。出于这个原因，最好使用 hasOwnProperty() 将 for-in 循环过滤为仅包含实例属性。示例如下：

```
var prop;

for (prop in object) {
    if (object.hasOwnProperty(prop)) {
        console.log("Property name is " + prop);
        console.log("Property value is " + object[prop]);
    }
}
```

Crockford 的代码规范要求所有 for-in 循环都使用 hasOwnProperty()。默认情况下，JSLint 和 JSHint 都会在 for-in 循环缺少对 hasOwnProperty() 的调用时发出警告（两者都允许关闭此选项）。我的建议是，除非你有意查找原型链，否则始终在 for-in 循环中使用 hasOwnProperty()，在这种情况下，应通过注释加以说明，例如：

```
var prop;

for (prop in object) { // include prototype properties
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

与 for-in 循环相关的另一个关注点是其与对象的用法。一个常见的错误是使用 for-in 遍历数组的成员，如下例所示：

```
// Bad
var values = [ 1, 2, 3, 4, 5, 6, 7],
    i;

for (i in values) {
    process(items[i]);
}
```

由于可能导致潜在错误，Crockford 的代码规范和 Google JavaScript 风格指南都不允许这种做法。请记住，`for-in` 遍历的是实例和原型上的对象键，因此不仅限于数组中数值索引的属性。`for-in` 循环绝不应以这种方式使用。

## 变量、函数和运算符

任何 JavaScript 程序的核心都是你编写的用于完成任务的函数。在函数内部，变量和运算符用于移动位并使事情发生。这就是为什么，在掌握 JavaScript 的基本格式后，决定如何使用函数、变量和运算符以降低复杂性并提高可读性非常重要。

### 变量声明

变量声明是通过使用 var 语句完成的。JavaScript 允许在脚本中多次使用 var 语句，并且几乎可以在任何位置使用。这种用法会为开发人员创造有趣的认知问题，因为无论 var 语句在代码中实际出现在哪里，所有 var 语句都会被提升到包含函数的顶部。例如：

```
function doSomething() {
    var result = 10 + value;
    var value = 10;
    return result;
}
```

在这段代码中，变量 value 在声明之前使用是完全有效的，尽管这会导致 result 具有特殊值 NaN。要理解原因，你需要知道 JavaScript 引擎会将这段代码更改为：

```
function doSomething() {
    var result;
    var value;

    result = 10 + value;
    value = 10;

    return result;
}
```

两个 var 语句被提升到函数顶部；初始化随后发生。当变量 value 在第 6 行被使用时，它具有特殊值 undefined，因此 result 变为 NaN（不是数字）。只有在该值最终被赋值为 10 之后，情况才会改变。

开发人员容易忽略变量声明提升的一个领域是 for 语句，其中变量作为初始化的一部分声明：

```
function doSomethingWithItems(items) {
    for (var i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

JavaScript 在 ECMAScript 5 之前没有块级变量声明的概念，因此这段代码实际上等同于以下代码：

```
function doSomethingWithItems(items) {
    var i, len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

变量声明提升意味着在函数中任何位置定义变量与在函数顶部声明它是相同的。因此，一种流行的风格是将所有变量都声明在函数顶部，而不是分散在各处。简而言之，你最终编写的代码与 JavaScript 引擎解释它的方式相似。

我的建议是将局部变量定义为函数中的第一条语句。Crockford 的代码规范、SproutCore 风格指南和 Dojo 风格指南都推荐这种方法：

```
function doSomethingWithItems(items) {
    var i, len;
    var value = 10;
    var result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Crockford 还建议在函数顶部使用单个 var 语句：

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Dojo 风格指南仅在变量彼此相关时才允许合并 var 语句。

我个人的偏好是将所有 var 语句合并，每行一个已初始化的变量。等号应对齐。对于未初始化的变量，它们应出现在最后，如下例所示：

```
function doSomethingWithItems(items) {
    var value = 10,
        result = value + 10,
        i,
        len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

至少，我建议合并 var 语句，因为这样做可以使代码更小，因此下载速度更快。

### 函数声明

函数声明（就像变量声明一样）会被 JavaScript 引擎提升。因此，在声明函数之前就可以在代码中使用它：

```
// Bad
doSomething();

function doSomething() {
    alert("Hello world!");
}
```

这种方法之所以有效，是因为 JavaScript 引擎将代码解释为如下形式：

```
// Bad
function doSomething() {
    alert("Hello world!");
}

doSomething();
```

由于这种行为，建议 JavaScript 函数始终在使用之前声明。这种设计出现在 Crockford 的代码规范中。Crockford 还建议将局部函数放在包含函数中的变量声明之后立即出现，如下所示：

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    function doSomething(item) {
        // do something
    }

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

当函数在声明之前被使用时，JSLint 和 JSHint 都会发出警告。

此外，函数声明绝不应出现在块语句内部。例如，这段代码的行为不会如预期：

```
// Bad
if (condition) {
    function doSomething() {
        alert("Hi!");
    }
} else {
    function doSomething() {
        alert("Yo!");
    }
}
```

这在不同浏览器中的工作方式会有所不同。大多数浏览器会自动采用第二个声明而不评估 condition；Firefox 会评估 condition 并使用相应的函数声明。这是 ECMAScript 规范中的一个灰色区域，因此应避免。函数声明应仅在条件语句之外使用。Google JavaScript 风格指南明确禁止这种模式。

### 函数调用间距

几乎普遍推荐的函数调用样式是函数名和左括号之间没有空格，这样做是为了将其与块语句区分开。例如：

```
// Good
doSomething(item);
```

