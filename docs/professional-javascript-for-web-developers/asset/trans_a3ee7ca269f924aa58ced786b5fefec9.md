

instanceof 运算符也存在问题，即在存在多个全局作用域时难以使用，例如当存在多个框架时。如第 5 章所述，此问题的经典示例是尝试使用以下代码将对象标识为数组：

```
var isArray = value instanceof Array;
```

仅当 value 是数组且在与 Array 构造函数相同的全局作用域中创建时，此代码才返回 true。（请记住，Array 是 window 的属性。）如果 value 是来自另一个框架的数组，则此代码返回 false。

类型检测的另一个问题是，在尝试确定对象是原生实现还是开发者定义的实现时会出现问题。随着浏览器开始原生实现 JSON 对象，此问题凸显出来。由于许多人已经在使用 Douglas Crockford 的 JSON 库（该库定义了一个全局 JSON 对象），开发者难以确定页面上存在哪个对象。

解决所有这些问题的方案相同。Object 的原生 toString() 方法可以用于任何值，以返回格式为 "[object NativeConstructorName]" 的字符串。每个对象都有一个内部 [[Class]] 属性，用于指定作为该字符串一部分返回的构造函数名称。例如：

```
alert(Object.prototype.toString.call(value)); //"[object Array]"
```

由于数组的原生构造函数名称无论在何种全局上下文中创建都相同，因此使用 toString() 会返回一致的值。这使你可以创建如下函数：

```
function isArray(value){
    return Object.prototype.toString.call(value) == "[object Array]";
}
```

同样的方法可用于确定值是原生函数还是正则表达式：

```
function isFunction(value){
    return Object.prototype.toString.call(value) == "[object Function]";
}

function isRegExp(value){
    return Object.prototype.toString.call(value) == "[object RegExp]";
}
```

请注意，对于实现为 COM 对象而非原生 JavaScript 函数的任何函数，isFunction() 在 Internet Explorer 中都将返回 false（有关详细信息，请参见第 10 章）。

此技术也广泛用于识别原生 JS 对象。Object 的 toString() 方法无法确定非原生构造函数的构造函数名称，因此任何开发者定义构造函数的实例都返回 "[object Object]"。几个 JavaScript 库包含类似于以下代码的内容：

```
var isNativeJSON = window.JSON && Object.prototype.toString.call(JSON) == "[object JSON]";
```

能够辨别原生和非原生 JavaScript 对象之间的差异在 Web 开发中非常重要，以确保你知道对象的可用功能。此技术可用于任何对象以明确做出此判断。

> 请记住，可以将 Object.prototype.toString() 分配给不同的值。本节讨论的技术假设 Object.prototype.toString() 是原生版本，且未被开发者覆盖。

## 作用域安全构造函数

第 6 章介绍了用于定义自定义对象的构造函数的定义和用法。你会回想，构造函数只是一个使用 new 运算符调用的函数。以这种方式使用时，构造函数内部使用的对象指向新创建的对象实例，如本示例所示：

```
function Person(name, age, job){
    this.name = name;
    this.age = age;
    this.job = job;
}

var person = new Person("Nicholas", 29, "Software Engineer");
```

ScopeSafeConstructorsExample01.htm

在此示例中，Person 构造函数使用 this 对象分配三个属性：name、age 和 job。与 new 运算符一起使用时，会创建一个新的 Person 对象，并将属性分配给它。问题出在不使用 new 运算符调用构造函数时。由于 this 对象在运行时绑定，直接调用 Person() 会将 this 映射到全局对象（window），从而意外地增强了错误的对象。例如：

```
var person = Person("Nicholas", 29, "Software Engineer");
alert(window.name);    //"Nicholas"
alert(window.age);     //29
alert(window.job);     //"Software Engineer"
```

ScopeSafeConstructorsExample01.htm

在此处，window 对象已被增强了原本用于 Person 实例的三个属性，因为构造函数作为常规函数调用，省略了 new 运算符。此问题源于 this 对象的晚期绑定，在此例中该对象被解析为 window。由于 window 的 name 属性用于标识链接目标和框架，此属性的意外覆盖可能导致页面上出现其他错误。解决方案是创建作用域安全构造函数。

作用域安全构造函数首先检查 this 对象是否为正确类型的实例，然后再应用任何更改。如果不是，则会创建并返回一个新实例。请考虑此示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_775_0.png)

```
function Person(name, age, job) {
    if (this instanceof Person) {
        this.name = name;
        this.age = age;
        this.job = job;
    } else {
        return new Person(name, age, job);
    }
}
```

```
var person1 = Person("Nicholas", 29, "Software Engineer");
alert(window.name); //"Nicholas"
alert(person1.name); //"Nicholas"

var person2 = new Person("Shelby", 34, "Ergonomist");
alert(person2.name); //"Shelby"
```

ScopeSafeConstructorsExample02.htm

此代码中的 Person 构造函数添加了一个 if 语句，用于检查 this 对象是否为 Person 的实例，这表明要么使用了 new 运算符，要么是在现有 Person 实例的上下文中调用了构造函数。无论哪种情况，对象初始化都照常继续。如果 this 不是 Person 的实例，则会再次使用 new 运算符调用构造函数并返回该值。结果是，无论是否使用 new 运算符调用 Person 构造函数，都会返回一个新的 Person 实例，从而避免在全局对象上意外设置属性。

作用域安全构造函数有一个注意事项。通过实现此模式，你限定了可以调用构造函数的上下文。如果你使用构造函数窃取继承模式而不同时使用原型链，则你的继承可能会中断。以下是一个示例：

```
function Polygon(sides) {
    if (this instanceof Polygon) {
        this.sides = sides;
        this.getArea = function() {
            return 0;
        };
    } else {
        return new Polygon(sides);
    }
}
```

```
function Rectangle(width, height) {
    Polygon.call(this, 2);
    this.width = width;
    this.height = height;
    this.getArea = function() {
        return this.width * this.height;
    };
}
```

```
var rect = new Rectangle(5, 10);
alert(rect.sides); //undefined
```

在此代码中，Polygon 构造函数是作用域安全的，而 Rectangle 构造函数不是。创建 Rectangle 的新实例时，应通过 Polygon.call() 从 Polygon 继承 sides 属性。但是，由于 Polygon 构造函数是作用域安全的，this 对象不是 Polygon 的实例，因此会创建并返回一个新的 Polygon 对象。Rectangle 构造函数中的 this 对象未被增强，且 Polygon.call() 返回的值未被使用，因此 Rectangle 实例上没有 sides 属性。

如果在使用构造函数窃取时同时使用原型链或寄生组合，则此问题将自行解决。请考虑以下示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_776_0.png)

```
function Polygon(sides){
  if (this instanceof Polygon) {
    this.sides = sides;
    this.getArea = function(){
      return 0;
    };
  } else {
    return new Polygon(sides);
  }
}
function Rectangle(width, height){
  Polygon.call(this, 2);
  this.width = width;
  this.height = height;
  this.getArea = function(){
    return this.width * this.height;
  };
}
Rectangle.prototype = new Polygon();
var rect = new Rectangle(5, 10);
alert(rect.sides); //2
```

在此重写的代码中，Rectangle 的实例也是 Polygon 的实例，因此 Polygon.call() 按预期工作，最终向 Rectangle 实例添加了 sides 属性。

作用域安全构造函数在多个开发者编写在同一页面上运行的 JavaScript 代码的环境中非常有用。在此上下文中，对全局对象的意外更改可能导致通常难以追踪的错误。除非你仅基于构造函数窃取实现继承，否则建议将作用域安全构造函数作为最佳实践。

