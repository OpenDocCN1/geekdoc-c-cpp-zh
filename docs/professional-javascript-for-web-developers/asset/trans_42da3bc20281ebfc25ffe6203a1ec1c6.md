
> 在严格模式下，不带上下文对象调用的函数的 this 值不会被强制转换为 window。相反，除非通过将函数附加到对象或使用 apply() 或 call() 显式设置，否则 this 变为 undefined。

call() 方法与 apply() 表现出相同的行为，但传递参数的方式不同。第一个参数是 this 值，但其余参数会直接传入函数。使用 call() 时，参数必须明确列举，如本示例所示：

```javascript
function sum(num1, num2){
    return num1 + num2;
}

function callSum(num1, num2){
    return sum.call(this, num1, num2);
}

alert(callSum(10,10)); //20
```

使用 call() 方法，callSum() 必须显式传入每个参数。结果与使用 apply() 相同。选择使用 apply() 还是 call() 完全取决于你向函数传递参数的最简便方式。如果你打算直接传入 arguments 对象，或者已经有一个要传入的数据数组，那么 apply() 是更好的选择；否则，call() 可能是更合适的选择。（如果没有要传入的参数，这些方法是相同的。）

apply() 和 call() 的真正威力不在于它们传递参数的能力，而在于它们增强函数内部 this 值的能力。请参考以下示例：

```javascript
window.color = "red";
var o = { color: "blue" };

function sayColor(){
    alert(this.color);
}

sayColor(); //red

sayColor.call(this); //red
sayColor.call(window); //red
sayColor.call(o); //blue
```

本示例是用于说明 this 对象的示例的修改版。再说一次，sayColor() 被定义为全局函数，在全局作用域中调用时，它会显示 "red"，因为 this.color 求值为 window.color。然后你可以在全局作用域中通过 sayColor.call(this) 和 sayColor.call(window) 显式调用该函数，两者都会显示 "red"。运行 sayColor.call(o) 会切换函数的上下文，使 this 指向 o，从而显示 "blue"。

使用 call()（或 apply()）来增强作用域的优势在于，对象不需要知道方法的任何信息。在本示例的第一个版本中，sayColor() 函数在调用前被直接放置在对象 o 上；在更新后的示例中，该步骤已不再必要。

ECMAScript 5 定义了一个名为 bind() 的额外方法。bind() 方法创建一个新函数实例，其 this 值绑定到传入 bind() 的值。例如：

![](img/aa3758c8bb399783ef1ddf650540c2c3_187_0.png)

```javascript
window.color = "red";
var o = { color: "blue" };
function sayColor(){
    alert(this.color);
}
var objectSayColor = sayColor.bind(o);
objectSayColor(); //blue
```

FunctionTypeBindMethodExample01.htm

在这里，通过调用 bind() 并传入对象 o，从 sayColor() 创建了一个名为 objectSayColor() 的新函数。objectSayColor() 函数的 this 值等同于 o，因此调用该函数（即使作为全局调用）也会显示字符串 "blue"。该技术的优势在第 22 章中讨论。

bind() 方法受到 Internet Explorer 9+、Firefox 4+、Safari 5.1+、Opera 12+ 和 Chrome 的支持。

对于函数，继承的方法 toLocaleString() 和 toString() 始终返回函数的代码。此代码的确切格式因浏览器而异——有些会按源代码中出现的样子原样返回你的代码（包括注释），而有些则返回你的代码的内部表示形式，其中注释已被删除，并且解释器可能对代码做了一些更改。由于这些差异，你不能依赖返回的内容来实现任何重要功能，尽管这些信息可能对调试有用。继承的方法 valueOf() 只是返回函数本身。

## 基本包装类型

三种特殊的引用类型旨在简化与基本值的交互：Boolean 类型、Number 类型和 String 类型。这些类型可以像本章中描述的其他引用类型一样工作，但它们还具有与其基本类型等价物相关的特殊行为。每次读取基本值时，都会在幕后创建相应的基本包装类型的对象，从而允许访问任意数量的用于操作数据的方法。请参考以下示例：

```javascript
var s1 = "some text";
var s2 = s1.substring(2);
```

在这段代码中，s1 是一个包含字符串的变量，字符串是一个基本值。在下一行，substring() 方法在 s1 上被调用并存储在 s2 中。基本值不是对象，因此从逻辑上讲它们不应该有方法，但这仍然如你所期望地工作。事实上，有很多幕后操作来实现这种无缝操作。当在第二行访问 s1 时，它正在以读取模式访问，也就是说其值正在从内存中读取。每次以读取模式访问字符串值时，都会发生以下三个步骤：

- 1. 创建 String 类型的实例。
- 2. 在实例上调用指定的方法。
- 3. 销毁实例。

你可以将这三个步骤视为在以下三行 ECMAScript 代码中使用的方式：

```javascript
var s1 = new String("some text");
var s2 = s1.substring(2);
s1 = null;
```

这种行为允许基本字符串值表现得像对象一样。使用 Boolean 和 Number 类型，对 Boolean 和数值分别重复相同的三个步骤。

引用类型与基本包装类型之间的主要区别在于对象的生存期。使用 new 运算符实例化引用类型时，它会一直留在内存中，直到超出作用域；而自动创建的基本包装对象只存在一行代码，随后即被销毁。这意味着无法在运行时添加属性和方法。请看以下示例：

```javascript
var s1 = "some text";
s1.color = "red";
alert(s1.color); //undefined
```

在这里，第二行尝试向字符串 s1 添加 color 属性。但是，当在第三行访问 s1 时，color 属性已不存在。这是因为第二行中创建的 String 对象在执行第三行时已被销毁。第三行会创建其自己的 String 对象，该对象没有 color 属性。

可以使用 Boolean、Number 和 String 构造函数显式创建基本包装对象。这只应在绝对必要时执行，因为开发者通常会困惑自己正在处理的是基本值还是引用值。对基本包装类型的实例调用 typeof 返回 "object"，所有基本包装对象都会转换为布尔值 true。

Object 构造函数也充当工厂方法，能够根据传入构造函数的值的类型返回一个基本包装类型的实例。例如：

```javascript
var obj = new Object("some text");
alert(obj instanceof String); //true
```

当将字符串传入 Object 构造函数时，会创建一个 String 实例；数字参数会生成一个 Number 实例，而布尔参数则返回一个 Boolean 实例。

请记住，使用 new 调用基本包装构造函数与调用同名的强制转换函数不同。例如：

```javascript
var value = "25";
var number = Number(value); //casting function
alert(typeof number); //"number"
var obj = new Number(value); //constructor
alert(typeof obj); //"object"
```

在此示例中，变量 number 被填入基本数字值 25，而变量 obj 被填入一个 Number 实例。有关强制转换函数的更多信息，请参见第 3 章。

尽管不建议显式创建基本包装对象，但其功能对于操作基本值非常重要。每种基本包装类型都具有使数据操作更加容易的方法。

### Boolean 类型

Boolean 类型是与布尔值对应的引用类型。要创建 Boolean 对象，请使用 Boolean 构造函数并传入 true 或 false，如以下示例所示：

```javascript
var booleanObject = new Boolean(true);
```

Boolean 实例重写了 valueOf() 方法，以返回 true 或 false 的基本值。toString() 方法也被重写，在调用时返回字符串 "true" 或 "false"。不幸的是，Boolean 对象不仅在 ECMAScript 中用处不大，反而可能相当令人困惑。问题通常出现在尝试在布尔表达式中使用 Boolean 对象时，如本示例所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_189_0.png)

```javascript
var falseObject = new Boolean(false);
var result = falseObject & true;
alert(result); //true
var falseValue = false;
result = falseValue & true;
alert(result); //false
```

在这段代码中，创建了一个值为 false 的 Boolean 对象。然后将同一个对象与基本值 true 进行 AND 运算。在布尔数学中，false AND true 等于 false。但是，在此
