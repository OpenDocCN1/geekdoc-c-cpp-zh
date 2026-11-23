

这段代码专门包含一个 constructor 属性，并将其设置为 Person，以确保该属性包含适当的值。

请记住，以这种方式恢复 constructor 会创建一个 [[Enumerable]] 设置为 true 的属性。原生 constructor 属性默认不可枚举，因此如果你使用的是符合 ECMAScript 5 标准的 JavaScript 引擎，可能希望改用 Object.defineProperty()：

```
function Person() {
}

Person.prototype = {
    name : "Nicholas",
    age : 29,
    job : "Software Engineer",
    sayName : function () {
        alert(this.name);
    }
};

//ECMAScript 5 only - restore the constructor
Object.defineProperty(Person.prototype, "constructor", {
    enumerable : false,
    value : Person
});
```

## 原型的动态特性

由于在原型上查找值的过程是一种搜索，因此对原型在任何时间点所做的更改都会立即反映在实例上，即使是更改发生之前就存在的实例也是如此。这里是一个示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_235_0.png)

```
var friend= new Person();

Person.prototype.sayHi = function(){
    alert("hi");
};

friend.sayHi(); //"hi" - works!
```

在这段代码中，创建了一个 Person 的实例并将其存储在 friend 中。下一条语句向 Person.prototype 添加了一个名为 sayHi() 的方法。尽管 friend 实例是在此更改之前创建的，但它仍然可以访问新方法。这是因为实例与原型之间存在松散的链接。当调用 friend.sayHi() 时，首先在实例中搜索名为 sayHi 的属性；如果找不到，搜索将继续到原型。由于实例与原型之间的链接只是一个指针，而不是副本，因此搜索在原型上找到了新的 sayHi 属性并返回存储在那里的函数。

尽管可以随时向原型添加属性和方法，并且所有对象实例都会立即反映这些更改，但你不能覆盖整个原型并期望相同的行为。

[[Prototype]] 指针在调用构造函数时被赋值，因此将原型更改为不同的对象会切断构造函数与原始原型之间的联系。请记住：实例只有一个指向原型的指针，而不是指向构造函数。请考虑以下示例：

```
function Person(){
}
var friend = new Person();
Person.prototype = {
    constructor: Person,
    name : "Nicholas",
    age : 29,
    job : "Software Engineer",
    sayName : function () {
        alert(this.name);
    }
};
friend.sayName(); //error
```

在这个示例中，在覆盖原型对象之前创建了一个新的 Person 实例。当调用 friend.sayName() 时，会导致错误，因为 friend 指向的原型不包含该名称的属性。图 6-3 说明了发生这种情况的原因。

### 原型赋值之前

![](img/aa3758c8bb399783ef1ddf650540c2c3_236_0.png)

### 原型赋值之后

![](img/aa3758c8bb399783ef1ddf650540c2c3_236_1.png)

图 6-3

在构造函数上覆盖原型意味着新实例将引用新原型，而任何先前存在的对象实例仍然引用旧原型。

## 原生对象原型

原型模式不仅用于定义自定义类型很重要，而且因为它是实现所有原生引用类型所使用的模式。这些类型（包括 Object、Array、String 等）都在构造函数的原型上定义了方法。例如，sort() 方法可以在 Array.prototype 上找到，substring() 方法可以在 String.prototype 上找到，如下所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_237_0.png)

```
alert(typeof Array.prototype.sort); //"function"
alert(typeof String.prototype.substring); //"function"
```

通过原生对象原型，可以获取所有默认方法的引用并定义新方法。原生对象原型可以像自定义对象原型一样进行修改，因此可以随时添加方法。例如，以下代码向 String 原始包装对象添加了一个名为 startsWith() 的方法：

```
String.prototype.startsWith = function (text) {
    return this.indexOf(text) == 0;
};
```

```
var msg = "Hello world!";
alert(msg.startsWith("Hello")); //true
```

PrototypePatternExample11.htm

在这个示例中，startsWith() 方法在给定文本出现在字符串开头时返回 true。该方法被赋给 String.prototype，从而使环境中的所有字符串都可以使用它。由于 msg 是一个字符串，String 原始包装对象在幕后被创建，从而使 startsWith() 可访问。

> 虽然可能，但不建议在生产环境中修改原生对象原型。这通常会造成混淆，并可能导致名称冲突：如果一个浏览器中原生不存在的方法在另一个浏览器中被原生实现，就会出现这种情况。还可能意外覆盖原生方法。

## 原型的问题

原型模式并非没有缺点。首先，它否定了向构造函数传递初始化参数的能力，这意味着所有实例默认都会获得相同的属性值。虽然这很不方便，但并不是原型的最大问题。主要问题在于它们的共享特性。

原型上的所有属性在实例之间共享，这对于函数来说是理想的。包含原始值的属性也通常工作良好，如前面的示例所示，可以通过向实例分配同名属性来隐藏原型属性。真正的问题发生在属性包含引用值时。请考虑以下示例：

```
function Person() {
}

Person.prototype = {
    constructor: Person,
    name : "Nicholas",
    age : 29,
    job : "Software Engineer",
    friends : ["Shelby", "Court", "Van"],
    sayName : function () {
        alert(this.name);
    }
};

var person1 = new Person();
var person2 = new Person();

person1.friends.push("Van");

alert(person1.friends); //"Shelby,Court,Van"
alert(person2.friends); //"Shelby,Court,Van"
alert(person1.friends == person2.friends); //true
```

在这里，Person.prototype 对象有一个名为 friends 的属性，包含一个字符串数组。然后创建了两个 Person 实例。person1.friends 数组通过添加另一个字符串被修改。因为 friends 数组存在于 Person.prototype 上，而不是 person1 上，所以所做的更改也反映在 person2.friends 上（它指向同一个数组）。如果意图是让所有实例共享一个数组，那么这个结果是可以接受的。但是，通常情况下，实例希望拥有所有属性的自己的副本。这就是为什么原型模式很少单独使用的原因。

## 组合构造函数/原型模式

定义自定义类型最常见的方法是组合构造函数模式和原型模式。构造函数模式定义实例属性，而原型模式定义方法和共享属性。采用这种方法，每个实例最终都会拥有实例属性的自己的副本，但它们共享对方法的引用，从而节省内存。这种模式还允许将参数传递给构造函数，有效地结合了每种模式的最佳部分。前面的示例现在可以重写如下：

```
function Person(name, age, job){
    this.name = name;
    this.age = age;
    this.job = job;
    this.friends = ['Shelby', 'Court'];
}
Person.prototype = {
    constructor: Person,
    sayName : function () {
        alert(this.name);
    }
};
var person1 = new Person('Nicholas', 29, 'Software Engineer');
var person2 = new Person('Greg', 27, 'Doctor');
person1.friends.push('Van');
alert(person1.friends); //"Shelby,Court,Van"
alert(person2.friends); //"Shelby,Court"
alert(person1.friends === person2.friends); //false
alert(person1.sayName == person2.sayName); //true
```

请注意，实例属性现在仅在构造函数中定义，而共享属性 constructor 和方法 sayName() 定义在原型上。当通过添加新字符串来扩展 person1.friends 时，person2.friends 不受影响，因为它们各自拥有独立的数组。

混合构造函数/原型模式是 ECMAScript 中定义自定义引用类型最广泛使用和接受的做法。一般来说，这是定义引用类型时应使用的默认模式。

## 动态原型模式

来自其他面向对象语言的开发者可能会觉得构造函数与原型之间的视觉分离令人困惑。动态原型模式试图通过将所有信息封装在构造函数内来解决这个问题，同时保持同时使用构造函数和原型的好处，即在构造函数内部初始化原型，但仅在需要时才这样做。你可以通过检查应该可用的方法是否存在来确定原型是否需要初始化。请考虑这个示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_239_0.png)

```
function Person(name, age, job) {
    //properties
    this.name = name;
    this.age = age;
    this.job = job;

    //methods
    if (typeof this.sayName != "function") {
        Person.prototype.sayName = function() {
```

