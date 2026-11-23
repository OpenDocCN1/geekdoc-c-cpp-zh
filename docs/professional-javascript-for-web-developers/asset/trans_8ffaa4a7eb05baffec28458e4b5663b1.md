

如果你无法完全控制页面上的所有脚本，那么建议仅在经过测试的特定函数中启用严格模式。

## 变量

在严格模式下，变量的创建方式和时间有所不同。第一个变化是不允许意外创建全局变量。在非严格模式下，以下代码会创建一个全局变量：

```javascript
//Variable is not declared
//Non-strict mode: creates a global
//Strict mode: Throws a ReferenceError

message = "Hello world!";
```

尽管 message 前面没有 var 关键字，也没有显式定义为全局对象的属性，但它仍会被自动创建为全局变量。在严格模式下，给未声明的变量赋值在代码执行时会抛出 ReferenceError。

相关的变化是不能对变量使用 delete。非严格模式允许这样做，但可能会静默失败（返回 false）。在严格模式下，尝试删除变量会导致错误：

```javascript
//Deleting a variable
//Non-strict mode: Fails silently
//Strict mode: Throws a ReferenceError

var color = "red";
delete color;
```

严格模式还对变量名施加限制。具体来说，它不允许使用 implements、interface、let、package、private、protected、public、static 和 yield 作为变量名。这些现在是保留字，旨在用于未来的 ECMAScript 版本。在严格模式下，任何尝试将这些词用作变量名的行为都会导致语法错误。

## 对象

在严格模式下，对象操作比非严格模式更有可能抛出错误。严格模式倾向于在非严格模式会静默失败的情况下抛出错误，从而增加在开发早期捕获错误的可能性。

首先，在尝试操作对象属性时，有几种情况会抛出错误：

- 给只读属性赋值会抛出 TypeError。
- 对不可配置属性使用 delete 会抛出 TypeError。
- 尝试向不可扩展对象添加属性会抛出 TypeError。

对象的另一个限制涉及通过对象字面量声明它们。使用对象字面量时，属性名必须唯一。例如：

```javascript
//Two properties with the same name
//Non-strict mode: No error, second property wins
//Strict mode: Throws a syntax error

var person = {
    name: "Nicholas",
    name: "Greg"
};
```

在这段代码中，person 的对象字面量有两个名为 name 的属性。在非严格模式下，第二个属性是最终附加到 person 上的那个。在严格模式下，这是一个语法错误。

## 函数

首先，严格模式要求命名函数参数必须唯一。请看以下示例：

```javascript
//Duplicate named arguments
//Non-strict mode: No error, only second argument works
//Strict mode: Throws a SyntaxError

function sum (num, num) {
    //do something
}
```

在非严格模式下，这个函数声明不会抛出错误。你只能通过名称访问第二个 num 参数，而第一个只能通过 arguments 访问。

arguments 对象在严格模式下也有轻微的行为变化。在非严格模式下，对命名参数的更改也会反映在 arguments 对象中，而严格模式确保两者完全分离。例如：

```javascript
//Change to named argument value
//Non-strict mode: Change is reflected in arguments
//Strict mode: Change is not reflected in arguments

function showValue(value) {
    value = "Foo";
    alert(value);       //"Foo"
    alert(arguments[0]); //Non-strict mode: "Foo"
                        //Strict mode: "Hi"
}

showValue("Hi");
```

在这段代码中，函数 `showValue()` 有一个名为 `value` 的命名参数。函数使用参数 `"Hi"` 被调用，该参数被赋值给 `value`。在函数内部，`value` 被更改为 `"Foo"`。在非严格模式下，这也会更改 `arguments[0]` 中的值，但在严格模式下它们保持分离。

另一个变化是消除了 `arguments.callee` 和 `arguments.caller`。在非严格模式下，它们分别指函数本身和调用函数。在严格模式下，尝试访问其中任何属性都会抛出 `TypeError`。例如：

```javascript
//Attempt to access arguments.callee
//Non-strict mode: Works as expected
//Strict mode: Throws a TypeError

function factorial(num) {
    if (num < 1) {
        return 1;
    } else {
        return num * arguments.callee(num-1)
    }
}

var result = factorial(5);
```

同样，函数的 `caller` 和 `arguments` 属性在尝试读取或写入时现在会抛出 `TypeError`。因此，在这个示例中，尝试访问 `factorial.caller` 和 `factorial.callee` 也会抛出错误。

同样，与变量一样，严格模式对函数名施加限制，不允许函数名为 `implements`、`interface`、`let`、`package`、`private`、`protected`、`public`、`static` 和 `yield`。

对函数的最后一个变化是不允许函数声明，除非它们位于脚本或函数的顶层。这意味着例如在 `if` 语句中声明的函数现在是语法错误：

```javascript
//Function declaration in an if statement
//Non-strict mode: Function hoisted outside of if statement
//Strict mode: Throws a syntax error

if (true) {
    function doSomething() {
        //...
    }
}
```

这种语法在非严格模式下被所有浏览器容忍，但在严格模式下现在会抛出语法错误。

## EVAL()

备受诟病的 `eval()` 函数在严格模式下得到了改进。对 `eval()` 最大的变化是它不再会在包含上下文中创建变量或函数。例如：

```javascript
//eval() used to create a variable
//Non-strict mode: Alert displays 10
//Strict mode: Throws a ReferenceError when alert(x) is called

function doSomething(){
    eval("var x=10");
    alert(x);
}
```

在非严格模式下运行时，这段代码在函数 `doSomething()` 中创建一个局部变量 `x`，然后使用 `alert()` 显示该值。在严格模式下，对 `eval()` 的调用不会在 `doSomething()` 内部创建变量 `x`，因此对 `alert()` 的调用会抛出 `ReferenceError`，因为 `x` 未声明。

变量和函数可以在 `eval()` 内部声明，但它们保留在代码求值期间使用的特殊作用域中，并在完成后销毁。因此，以下代码可以在不出现任何错误的情况下工作：

```javascript
"use strict";
var result = eval("var x=10, y=11; x+y");
alert(result); //21
```

变量 `x` 和 `y` 在 `eval()` 内部声明，并在返回值之前相加。然后 result 变量包含 21，即 `x` 和 `y` 相加的结果，尽管在调用 `alert()` 时 `x` 和 `y` 已不存在。

## EVAL 和 ARGUMENTS

严格模式现在明确禁止将 `eval` 和 `arguments` 用作标识符并操纵它们的值。例如：

```javascript
//Redefining eval and arguments as variables
//Non-strict mode: Okay, no error.
//Strict mode: Throws a syntax error

var eval = 10;
var arguments = "Hello world!";
```

在非严格模式下，你可以覆盖 `eval` 并将 `arguments` 赋予一个值。在严格模式下，这会导致语法错误。你不能将其中任何一个用作标识符，这意味着以下所有用例都会抛出语法错误：

- 使用 `var` 声明
- 赋值给另一个值
- 尝试更改包含的值，例如使用 `++`
- 用作函数名
- 用作命名函数参数
- 用作 try-catch 语句中的异常名

## THIS 的强制转换

JavaScript 中最大的安全问题之一，也是最令人困惑的方面之一，是 `this` 的值在某些情况下如何被强制转换。在使用函数的 `apply()` 或 `call()` 方法时，非严格模式下 null 或 undefined 值会被强制转换为全局对象。在严格模式下，函数的 `this` 值始终按指定使用，无论其值如何。例如：

```javascript
//Access a property
//Non-strict mode: Accesses the global property
//Strict mode: Throws an error because this is null

var color = "red";

function displayColor(){
    alert(this.color);
}

displayColor.call(null);
```

这段代码将 null 传递给 `displayColor.call()`，在非严格模式下这意味着函数的 `this` 值是全局对象。结果是一个显示 “red” 的警告。在严格模式下，函数的 `this` 值是 `null`，因此在尝试访问 null 对象的属性时会抛出错误。

## 其他变化

你需要了解严格模式的其他几个变化。第一个是消除了 `with` 语句。`with` 语句改变了标识符的解析方式，并作为简化措施从严格模式中移除。在严格模式下尝试使用 `with` 会导致语法错误。

```javascript
//Use of the with statement
//Non-strict mode: Allowed
//Strict mode: Throws a syntax error

with(location){
    alert(href);
}
```

严格模式还从 JavaScript 中消除了 *八进制字面量*。八进制字面量以零开头，传统上是许多错误的根源。在严格模式下，八进制字面量现在被视为无效语法。

