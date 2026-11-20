

ES6 之前，JavaScript 没有类，而是使用将实际对象作为创建更多对象蓝图的概念。这被称为 **基于原型的** 语言。在榨汁机示例中，这可能涉及构建一个实际的原型榨汁机，然后使用这个原型作为制作所有其他榨汁机的基础。基于原型的榨汁机能够做原型能做的一切，有些甚至能做更多。尽管 ES6 现在支持类，但它在后台仍然使用这种基于原型的继承模型。

## 构造函数

在本书前面的 <u>对象章节</u> 中，我们了解到可以使用对象字面量表示法创建新对象。在本章末尾，我们创建了一个骰子对象：

```
const dice = {
 sides: 6,
 roll() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

创建对象的另一种方法是使用 _构造函数_。

这是一个定义对象属性和方法的函数。以下是将骰子示例重写为构造函数的代码：

```
const Dice = function(sides=6){
 this.sides = sides;
 this.roll = function() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

关键字 `this` 用于表示构造函数将返回的对象。在前面的示例中，我们使用它将 sides 属性设置为传递给构造函数的参数，如果未提供参数，则设置为 6。它还添加了一个名为 roll() 的方法，该方法返回从 1 到骰子面数的随机数。

现在可以使用 `new` 运算符创建骰子构造函数的实例。

```
const redDice = new Dice();
<< Dice { sides: 6, roll: [Function] }
```

## 无需括号时

使用构造函数实例化新对象时，不需要括号。以下代码也能达到相同结果：

```
const redDice = new Dice;
```

但是，如果需要提供默认参数，则需要括号。

例如，如果我们想创建另一个具有四个面的 Dice 对象，则需要将 4 作为参数添加，如下所示：

```
const whiteDice = new Dice(4);
```

这将返回一个分配给变量 redDice 的对象，该对象被认为是 Dice 构造函数的实例。我们可以使用 `instanceof` 运算符来确认这一点：

```
redDice instanceof Dice
<< true
```

使用此函数创建的每个新对象都将继承函数中定义的属性和方法。这意味着 redDice 将具有 sides 属性和 roll() 方法：

```
redDice.sides
<< 6
```

```
redDice.roll()
<< 4
```

### 内置构造函数

JavaScript 包含许多内置构造函数，例如 Object、Array 和 Function，可以使用它们来创建对象、数组和函数，而不是使用字面量。

创建新对象的最简单方法是使用字面量语法：

```javascript
const literalObject = {};
<< {}
```

也可以使用 Object 构造函数：

```javascript
constructedObject = new Object();
<< {}
```

字面量仍然被视为 Object 构造函数的实例：

```javascript
literalObject instanceof Object;
<< true
```

同样，创建数组的最简单方法是使用字面量语法，如下所示：

```javascript
const literalArray = [1,2,3];
<< [1, 2, 3]
```

但另一种方法是使用 Array 构造函数：

```javascript
constructedArray = new Array(1,2,3);
<< [1, 2, 3]
```

但是，Array 构造函数关于所提供参数的行为有些奇怪。如果只给出一个参数，它不会创建一个以该参数作为第一个元素的数组，如你所期望的那样。相反，它设置数组的 length 属性，并返回一个充满 undefined 的数组！

```javascript
new Array(5); // you might expect [5]
<< [undefined, undefined, undefined, undefined,
   undefined]
```

如果将浮点小数作为参数提供，则会抛出错误，因为数组的长度必须是整数：

```
new Array(2.5);
<< RangeError: Invalid array length
```

这种行为是另一个始终建议使用字面量创建数组的原因。

## ES6 类声明

在 ES6 之前，构造函数是实现类似类行为的唯一方法。

ES6 引入了新的类声明语法，它与构造函数的作用完全相同，但看起来更像是在基于类的编程语言中编写类。以下是使用类声明的骰子示例：

```
class Dice {
 constructor(sides=6) {
 this.sides = sides;
 }

 roll() {
 return Math.floor(this.sides * Math.random() + 1)
 }
}
```

## 构造函数首字母大写

按照惯例，构造函数或类声明的名称首字母大写，这是基于类的编程语言中类所使用的惯例。

要创建 Dice 类的实例，再次使用 `new` 运算符：

```
const blueDice = new Dice(20);
<< Dice { sides: 20 }
```

变量 blueDice 现在包含 Dice 类的一个实例，其行为与 redDice 对象完全相同：

```
blueDice instanceof Dice
<< true
blueDice.sides
<< 20
blueDice.roll()
<< 13
```

类声明语法的工作方式与构造函数语法完全相同，因为它实际上只是在后台以相同方式实现的语法糖。

与构造函数语法相比，ES6 类声明更可取，因为它们更简洁、更易读，并且类定义中的所有代码都隐式处于严格模式，因此不需要 'use strict' 语句。使用 ES6 类声明还可以避免与构造函数相关的许多陷阱。例如，尝试在不使用 `new` 运算符的情况下调用类构造函数时会抛出错误，而使用构造函数做同样的事情可能会导致许多难以追踪的问题：

```
// Using constructor function - noDice is just set to
// undefined without any warning
const noDice = Dice();
noDice
<< undefined
// Using class - an error is thrown
const noDice = Dice();
<< TypeError: Class constructor Dice cannot be invoked
```

### 不使用 `new`

## constructor 属性

所有对象都有一个 constructor 属性，该属性返回创建它的构造函数：

```
blueDice.constructor
<< [Function: Dice]
```

当使用对象字面量创建新对象时，我们可以看到在后台正在使用 Object 构造函数：

```
const literalObject = {};
<< {}
literalObject.constructor
<< [Function: Object]
```

我们可以使用 constructor 属性来实例化对象的副本，而无需直接引用实际的构造函数或类声明。例如，如果我们想制作 redDice 对象的另一个副本，但不知道其构造函数的名称，可以使用以下代码：

```
const greenDice = new redDice.constructor(10);
greenDice instanceof Dice
<< true
```

## 静态方法

`static` 关键字可以在类声明中用于创建静态方法。在其他编程语言中，这些方法有时被称为类方法。静态方法由类直接调用，而不是由类的实例调用。

例如，Dice 类可以有一个方法：

```
class Dice {
  constructor(sides=6) {
    this.sides = sides;
  }

  roll() {
    return Math.floor(this.sides * Math.random() + 1)
  }

  static description() {
    return 'A way of choosing random numbers'
  }
}
```

此方法从 Dice 类调用，如下所示：

```
Dice.description()
<< 'A way of choosing random numbers'
```

类的实例无法使用静态方法。因此，在我们的示例中，Dice 的实例（例如 redDice 和 blueDice）无法调用静态 description() 方法：

```
redDice.description
<< TypeError: redDice.description is not a function
```

