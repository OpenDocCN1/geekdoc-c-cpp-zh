

other naming conventions, constructors follow the native language, so constructors are formatted using Pascal case.

其他命名约定中，构造函数遵循原生语言，因此构造函数使用 Pascal 大小写格式。

Pascal case is the same as camel case except that the initial letter is uppercase. So instead of `anotherName`, you would use `AnotherName`. Doing so helps to differentiate constructors from both variables and nonconstructor functions. Constructor names also are typically nouns, as they are used to create instances of a type. Here are some examples:

Pascal 大小写与驼峰大小写相同，只是首字母大写。因此，你应使用 `AnotherName` 而不是 `anotherName`。这样做有助于将构造函数与变量和非构造函数区分开来。构造函数名称通常也是名词，因为它们用于创建类型的实例。以下是一些示例：

```
// Good
constructor Person(name) {
    this.name = name;
}
```

```
Person.prototype.sayName = function() {
    alert(this.name);
};
```

```
var me = new Person("Nicholas");
```

Following this convention also makes it easier to spot errors later. You know that functions whose names are nouns in Pascal case must be preceded by the `new` operator. Consider the following:

遵循此约定也能更容易地在以后发现错误。你知道，名称是 Pascal 大小写名词的函数必须由 `new` 运算符前置。请考虑以下内容：

var me = Person("Nicholas");
var you = getPerson("Michael");

Here, line 1 should jump out at you as a problem to you, but line 2 looks okay according to the conventions already laid out in this chapter.

在这里，第 1 行应该让你立即看出这是一个问题，但根据本章已阐述的约定，第 2 行看起来没问题。

Crockford's Code Conventions, the Google JavaScript Style Guide, and the Dojo Style Guide all recommend this practice. JSLint will warn if a constructor is found without an initial uppercase letter or if a constructor function is used without the `new` operator. JSHint will warn if a constructor is found without an initial uppercase letter only if you add the special `newcap` option.

Crockford 代码约定、Google JavaScript 风格指南和 Dojo 风格指南都推荐这种做法。如果发现构造函数没有大写字母开头，或者构造函数未使用 `new` 运算符，JSLint 会发出警告。只有在添加特殊 `newcap` 选项的情况下，JSHint 才会在发现构造函数没有大写字母开头时发出警告。

## Literal Values

## 字面量值

JavaScript has several types of primitive literal values: strings, numbers, booleans, `null`, and `undefined`. There are also object literals and array literals. Of these, only booleans are self-explanatory in their use. All of the other types require a little bit of thought as to how they should be used for optimum clarity.

JavaScript 有几种原始字面量值类型：字符串、数字、布尔值、`null` 和 `undefined`。还有对象字面量和数组字面量。其中，只有布尔值在使用上是不言自明的。其他所有类型都需要稍加思考，以确定如何使用才能达到最佳清晰度。

## Strings

## 字符串

Strings are unique in JavaScript, in that they can be indicated by either double quotes or single quotes. For example:

字符串在 JavaScript 中是独特的，因为它们可以用双引号或单引号表示。例如：

```
// Valid JavaScript
var name = "Nicholas says, \"Hi.\"";
```

```
// Also valid JavaScript
var name = "Nicholas says, \"Hi\"";
```

Unlike other languages such as Java and PHP, there is absolutely no functional difference between using double quotes and single quotes for strings. They behave exactly the same, except that the string delimiter must be escaped. So in this example, in the string using double quotes, we had to escape the double quote characters, and in the string using single quotes, we did not. What matters is that you pick a single style and stick with it throughout the code base.

与 Java 和 PHP 等其他语言不同，在字符串中使用双引号和单引号绝对没有功能差异。它们的行为完全相同，只是字符串分隔符必须转义。因此，在此示例中，在使用双引号的字符串中，我们必须转义双引号字符，而在使用单引号的字符串中，则不需要。重要的是，你要选择一种风格并在整个代码库中始终如一地使用它。

Crockford's Code Conventions and the jQuery Core Style Guide both specify the use of double quotes for strings. The Google JavaScript Style Guide specifies the use of single quotes for strings. I prefer using double quotes, because I tend to switch back and forth between writing Java and JavaScript frequently. Because Java uses only double quotes for strings, I find it easier to switch between contexts by maintaining that convention in JavaScript. This sort of issue should always be a consideration when developing conventions: do what makes it easiest for engineers to do their jobs.

Crockford 代码约定和 jQuery 核心风格指南都规定字符串使用双引号。Google JavaScript 风格指南规定字符串使用单引号。我更喜欢使用双引号，因为我经常在编写 Java 和 JavaScript 之间切换。由于 Java 仅对字符串使用双引号，我发现通过在 JavaScript 中保持该约定，在上下文之间切换更容易。在制定约定时，这类问题应始终予以考虑：做让工程师工作最轻松的事情。

Another aspect of strings is the hidden ability to create multiline strings. This feature was never specified as part of the JavaScript language but still works in all engines:

字符串的另一个方面是隐藏的创建多行字符串的能力。此功能从未作为 JavaScript 语言的一部分指定，但在所有引擎中仍然有效：

```
// Bad
var longString = "Here's the story, of a man \\
 named Brady.";
```

Although this is technically invalid JavaScript syntax, it effectively creates a multiline string in code. This technique is generally frowned upon because it relies on a language quirk rather than a language feature, and it is explicitly forbidden in the Google JavaScript Style Guide. Instead of using multiline strings, split the string into multiple strings and concatenate them together:

虽然这在技术上是无效的 JavaScript 语法，但它实际上在代码中创建了一个多行字符串。这种技术通常不被推荐，因为它依赖于语言的怪癖而非语言特性，并且在 Google JavaScript 风格指南中被明确禁止。不要使用多行字符串，而是将字符串拆分为多个字符串并将它们连接在一起：

```
// Good
var longString = "Here's the story, of a man " +
    "named Brady.";
```

## Numbers

## 数字

The number type is unique to JavaScript, because all types of numbers—integers and floats—are stored in the same data type. There are also several literal formats for numbers to represent various numeric formats. Most formats are fine to use, but some are quite problematic:

数字类型在 JavaScript 中是独特的，因为所有类型的数字——整数和浮点数——都存储在同一数据类型中。还有几种数字字面量格式用于表示各种数值格式。大多数格式可以使用，但有些格式相当有问题：

```
// Integer
var count = 10;
```

```
// Decimal
var price = 10.0;
var price = 10.00;
```

```
// Bad Decimal: Hanging decimal point
var price = 10.;
```

```
// Bad Decimal: Leading decimal point
var price = .1;
```

```
// Bad: Octal (base 8) is deprecated
var num = 010;
```

```
// Hexadecimal (base 16)
var num = 0xA2;
```

```
// E-notation
var num = 1e23;
```

The first two problematic numeric formats are the hanging decimal point, such as 10., and the leading decimal point, such as .1. Each format has the same problem: it's hard to know if the omission of values before or after the decimal point are intentional. It could very well be that the developer mistyped the value. It's a good idea to always include digits before and after the decimal point to avoid any confusion. These two formats are explicitly forbidden in the Dojo Style Guide. Both JSLint and JSHint warn when one of these two patterns is found.

前两种有问题的数字格式是悬浮小数点（如 10.）和前导小数点（如 .1）。每种格式都有同样的问题：难以判断小数点前后省略值是否有意。很有可能是开发人员输入错误。最好始终在小数点前后都包含数字，以避免任何混淆。Dojo 风格指南明确禁止这两种格式。JSLint 和 JSHint 在发现这两种模式之一时都会发出警告。

The last problematic numeric format is the octal format. JavaScript's support of octal numbers has long been a source of error and confusion. The literal number 010 doesn't represent 10; it represents 8 in octal. Most developers aren't familiar with octal format, and there's rarely a reason to use it, so the best approach is to disallow octal literals in code. Although not called out in any of the popular style guides, both JSLint and JSHint will warn when they come across an octal literal.

最后一种有问题的数字格式是八进制格式。JavaScript 对八进制数的支持长期以来一直是错误和混淆的根源。字面量数字 010 不表示 10；在八进制中它表示 8。大多数开发人员不熟悉八进制格式，而且很少有理由使用它，因此最好的方法是在代码中禁止八进制字面量。尽管没有任何流行的风格指南明确指出这一点，但 JSLint 和 JSHint 在遇到八进制字面量时都会发出警告。

## Null

## 空值

The special value null is often misunderstood and confused with undefined. This value should be used in just a few cases:

特殊值 null 经常被误解并与 undefined 混淆。此值应仅在少数几种情况下使用：

- To initialize a variable that may later be assigned an object value
- 为可能稍后被赋予对象值的变量进行初始化
- To compare against an initialized variable that may or may not have an object value
- 与可能或可能没有对象值的已初始化变量进行比较
- To pass into a function where an object is expected
- 传递给期望对象的函数
- To return from a function where an object is expected
- 从期望对象的函数中返回

There are also some cases in which null should not be used:

也有一些不应使用 null 的情况：

- Do not use null to test whether an argument was supplied.
- 不要使用 null 来测试是否提供了参数。
- Do not test an uninitialized variable for the value null.
- 不要测试未初始化变量的值是否为 null。

Here are some examples:

以下是一些示例：

```
// Good
var person = null;
```

```
// Good
function getPerson() {
    if (condition) {
        return new Person("Nicholas");
    } else {
        return null;
    }
}
```

```
// Good
var person = getPerson();
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing against uninitialized variable
var person;
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing to see whether an argument was passed
function doSomething(arg1, arg2, arg3, arg4) {
    if (arg1 !== null) {
        doSomethingElse();
    }
}
```

The best way to think about null is as a placeholder for an object. These rules are not covered by any major style guide but are important for overall maintainability.

思考 null 的最佳方式是将其视为对象的占位符。这些规则未被任何主要风格指南涵盖，但对整体可维护性很重要。

![](img/b5952fb0eafff982c42c2013b569fa4e_34_0.png)

A longer discussion around the pitfalls of null is found in Chapter 8.

关于 null 陷阱的更长讨论见第 8 章。

## Undefined

## 未定义值

The special value undefined is frequently confused with null. Part of the confusion is that null === undefined is true. However, these two values have two very different uses. Variables that are not initialized have an initial value of undefined, which essentially means the variable is waiting to have a real value. For example:

特殊值 undefined 经常与 null 混淆。部分混淆在于 null === undefined 为 true。然而，这两个值有两种非常不同的用途。未初始化的变量具有初始值 undefined，这基本上意味着变量正在等待一个真实值。例如：

```
// Bad
var person;
console.log(person === undefined); // true
```

Despite this working, I recommend avoiding the use of undefined in code. This value is frequently confused with the typeof operator returning the string "undefined" for a value. In fact, the behavior is quite confusing, because typeof will return the string "undefined" both for variables whose value is undefined and for undeclared variables. Example:

尽管这有效，但我建议避免在代码中使用 undefined。此值经常与 typeof 运算符为值返回字符串 "undefined" 混淆。事实上，这种行为非常令人困惑，因为 typeof 对于值为 undefined 的变量和未声明的变量都会返回字符串 "undefined"。示例：

```
// foo is not declared
var person;
console.log(typeof person); // "undefined"
console.log(typeof foo); // "undefined"
```

In this example, both person and foo cause typeof to return "undefined" even though they behave very different in almost every other way (trying to use foo in a statement will cause an error, but using person will not).

在此示例中，person 和 foo 都会导致 typeof 返回 "undefined"，尽管它们在几乎所有其他方面的行为都非常不同（在语句中尝试使用 foo 会导致错误，但使用 person 不会）。

By avoiding the use of the special value undefined, you effectively keep the meaning of typeof returning "undefined" to a single case: when a variable hasn't been declared. If you're using a variable that may or may not be assigned an object value later on, initialize it to null:

通过避免使用特殊值 undefined，你实际上将 typeof 返回 "undefined" 的含义限制在单一情况：即变量未声明时。如果你正在使用一个可能或可能不会稍后被赋予对象值的变量，请将其初始化为 null：

```
// Good
var person = null;
console.log(person == null); // true
```

Setting a variable to null typically indicates your intent for that variable; it should eventually contain an object. The typeof operator returns "object" for a null value, so it can be differentiated from undefined.

将变量设置为 null 通常表明你对该变量的意图；它最终应包含一个对象。typeof 运算符对 null 值返回 "object"，因此可以将其与 undefined 区分开。

## Object Literals

## 对象字面量

Object literals are a popular way to create new objects with a specific set of properties, as opposed to explicitly creating a new instance of Object and then adding properties. For example, this pattern is rarely used:

对象字面量是创建具有特定属性集的新对象的流行方式，而不是显式创建 Object 的新实例然后添加属性。例如，这种模式很少使用：

```
// Bad
var book = new Object();
book.title = "Maintainable JavaScript";
book.author = "Nicholas C. Zakas";
```

Object literals allow you to specify all of the properties within two curly braces. Literals effectively perform the same tasks as their nonliteral counterparts, just with more compact syntax.

对象字面量允许你在两个花括号内指定所有属性。字面量实际上执行与其非字面量对应物相同的任务，只是语法更紧凑。

When defining object literals, it's typical to include the opening brace on the first line, then each property-value pair on its own line, indented one level, then the closing brace on its own line. For example:

定义对象字面量时，通常在第一行包含左花括号，然后每个属性-值对各占一行并缩进一级，最后右花括号单独占一行。例如：

```
// Good
var book = {
    title: "Maintainable JavaScript",
    author: "Nicholas C. Zakas"
};
```

This is the format most commonly seen in open source JavaScript code. Though it's not commonly documented, the Google JavaScript Style Guide does recommend this format. Crockford's Code Conventions recommends using object literals over the Object constructor but does not specify a particular format.

这是开源 JavaScript 代码中最常见的格式。尽管通常不予记录，但 Google JavaScript 风格指南确实推荐这种格式。Crockford 代码约定推荐使用对象字面量而非 Object 构造函数，但不指定特定格式。

