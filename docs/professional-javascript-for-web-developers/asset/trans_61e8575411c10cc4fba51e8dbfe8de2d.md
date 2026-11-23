
行代码，被求值的是名为 falseObject 的对象，而不是它的值（false）。如前所述，所有对象在布尔表达式中都会自动转换为 true，因此 falseObject 在表达式中实际上被赋值为 true。然后，true AND true 等于 true。

原始布尔类型和引用布尔类型之间还有另外几个区别。typeof 运算符对原始类型返回 "boolean"，对引用类型返回 "object"。此外，布尔对象是布尔类型的实例，与 instanceof 运算符一起使用时会返回 true，而原始值则返回 false，如下所示：

```
alert(typeof falseObject); //object
alert(typeof falseValue); //boolean
alert(falseObject instanceof Boolean); //true
alert(falseValue instanceof Boolean); //false
```

理解原始布尔值和布尔对象之间的区别非常重要——建议永远不要使用后者。

## Number 类型

Number 类型是数值的引用类型。要创建 Number 对象，请使用 Number 构造函数并传入任意数字。示例如下：

```
var numberObject = new Number(10);
```

与布尔类型一样，Number 类型重写了 valueOf()、toLocaleString() 和 toString()。valueOf() 方法返回对象表示的原始数值，而另外两个方法则将数字作为字符串返回。如第 3 章所述，toString() 方法可选地接受一个参数，指示表示数字的进制，如以下示例所示：

```
var num = 10;
alert(num.toString()); //"10"
alert(num.toString(2)); //"1010"
alert(num.toString(8)); //"12"
alert(num.toString(10)); //"10"
alert(num.toString(16)); //"a"
```

除了继承的方法之外，Number 类型还有几个用于将数字格式化为字符串的其他方法。

toFixed() 方法返回带有指定小数位数的数字的字符串表示形式，如本示例所示：

```
var num = 10;
alert(num.toFixed(2)); //"10.00"
```

在这里，toFixed() 方法接收参数 2，指示应显示多少位小数。因此，该方法返回字符串 "10.00"，并用零填充空的小数位。如果数字的小数位数多于给定的位数，则结果会四舍五入到最接近的小数位，如下所示：

```
var num = 10.005;
alert(num.toFixed(2)); // "10.01"
```

toFixed() 的舍入特性对于处理货币的应用可能很有用，但值得注意的是，使用此方法进行舍入在不同浏览器之间有所不同。当向 toFixed() 传递零时，Internet Explorer 8 及更早版本会错误地对范围 (-0.94,-0.5]、[0.5,0.94] 中的数字进行舍入。在这些情况下，Internet Explorer 返回 0，而实际上应返回 -1 或 1（取决于符号）；其他浏览器的行为符合预期，Internet Explorer 9 修复了此问题。

> toFixed() 方法可以表示 0 到 20 位小数的数字。某些浏览器可能支持更大的范围，但这是通常实现的范围。

与格式化数字相关的另一个方法是 toExponential() 方法，它返回一个字符串，其中数字以指数记数法（又称 e-记数法）格式化。与 toFixed() 类似，toExponential() 接受一个参数，即要输出的小数位数。请看本示例：

```
var num = 10;
alert(num.toExponential(1)); // "1.0e+1"
```

此代码将 "1.0e+1" 作为结果输出。通常，这个小数不会使用 e-记数法表示。如果您希望获得数字最合适的形式，则应改用 toPrecision() 方法。

toPrecision() 方法返回数字的定点表示或指数表示，具体取决于哪种更合理。此方法接受一个参数，即用于表示数字的总位数（不包括指数）。示例如下：

```
var num = 99;
alert(num.toPrecision(1)); // "1e+2"
alert(num.toPrecision(2)); // "99"
alert(num.toPrecision(3)); // "99.0"
```

在本示例中，第一个任务是用单个数字表示数字 99，结果为 "1e+2"，也称为 100。因为 99 不能仅用一位数字准确表示，所以该方法向上舍入到 100，而 100 可以用一位数字表示。用两位数字表示 99 得到 "99"，用三位数字返回 "99.0"。toPrecision() 方法基本上根据您正在处理的数值来决定是调用 toFixed() 还是 toExponential()；所有三种方法都会向上或向下舍入，以用正确的小数位数准确表示数字。

toPrecision() 方法可以表示 1 到 21 位小数的数字。某些浏览器可能支持更大的范围，但这是通常实现的范围。

与布尔对象类似，Number 对象为数值提供了重要功能，但由于同样的潜在问题，实际上不应直接实例化。typeof 和 instanceof 运算符在处理原始数字与引用数字时的工作方式不同，如以下示例所示：

```
var numberObject = new Number(10);
var numberValue = 10;
alert(typeof numberObject); //"object"
alert(typeof numberValue); //"number"
alert(numberObject instanceof Number); //true
alert(numberValue instanceof Number); //false
```

对原始数字调用 typeof 时始终返回 "number"，而 Number 对象返回 "object"。同样，Number 对象是 Number 的实例，但原始数字不是。

## String 类型

String 类型是字符串的对象表示形式，使用 String 构造函数创建，如下所示：

```
var stringObject = new String("hello world");
```

String 对象的方法在所有字符串原始值上均可用。所有三个继承的方法——valueOf()、toLocaleString() 和 toString()——都返回对象的原始字符串值。

String 的每个实例都包含一个属性 length，它指示字符串中的字符数。请看本示例：

```
var stringValue = "hello world";
alert(stringValue.length); //"11"
```

本示例输出 "11"，即 "hello world" 中的字符数。请注意，即使字符串包含双字节字符（与仅使用一个字节的 ASCII 字符相对），每个字符仍计为一个。

String 类型拥有大量方法，用于在 ECMAScript 中拆分和操作字符串。

### 字符方法

有两个方法用于访问字符串中的特定字符：`charAt()` 和 `charCodeAt()`。这些方法各接受一个参数，即字符的基于零的位置。`charAt()` 方法简单地将给定位置的字符作为单字符字符串返回。（ECMAScript 中没有字符类型。）例如：

```
var stringValue = "hello world";
alert(stringValue.charAt(0)); //"e"
```

"hello world" 中位置 1 的字符是 "e"，因此调用 `charAt(1)` 返回 "e"。如果您想要字符的字符代码而不是实际字符，那么调用 `charCodeAt()` 是合适的选择，如以下示例所示：

```
var stringValue = "hello world";
alert(stringValue.charCodeAt(1)); //outputs "101"
```

本示例输出 "101"，这是小写 "e" 字符的字符代码。

ECMAScript 5 定义了另一种访问单个字符的方法。支持的浏览器允许您使用带数字索引的括号表示法来访问字符串中的特定字符，如本示例所示：

```
var stringValue = "hello world";
alert(stringValue[1]); //"e"
```

使用括号表示法访问单个字符在 Internet Explorer 8 以及 Firefox、Safari、Chrome 和 Opera 的所有当前版本中受支持。如果在 Internet Explorer 7 或更早版本中使用此语法，结果为 undefined（但不是特殊值 undefined）。

### 字符串操作方法

有几个方法用于操作字符串的值。其中第一个方法是 `concat()`，用于将一个或多个字符串连接到另一个字符串，并将连接后的字符串作为结果返回。请看本示例：

```
var stringValue = "hello ";
var result = stringValue.concat("world");
alert(result); //"hello world"
alert(stringValue); //"hello world"
```

在本示例中，对 `stringValue` 调用 `concat()` 方法的结果是 "hello world" —— `stringValue` 的值保持不变。`concat()` 方法接受任意数量的参数，因此它可以从任意数量的其他字符串创建一个字符串，如下所示：

```
var stringValue = "hello ";
var result = stringValue.concat("world", "!");
```
