

以某种方式，然后返回对象，仿佛它完成了所有工作。基本的寄生继承模式如下：

```javascript
function createAnother(original){
    var clone = object(original); //create a new object by calling a function
    clone.sayHi = function(){ //augment the object in some way
        alert("hi");
    };
    return clone; //return the object
}
```

在这段代码中，createAnother() 函数接受一个参数，即用作新对象基础的对象。这个对象 original 被传入 object() 函数，结果被赋值给 clone。接下来，clone 对象被修改为包含一个名为 sayHi() 的新方法。最后一步是返回该对象。createAnother() 函数可以如下使用：

```javascript
var person = {
    name: "Nicholas",
    friends: ["Shelby", "Court", "Van"]
};

var anotherPerson = createAnother(person);
anotherPerson.sayHi(); //"hi"
```

本示例中的代码基于 person 返回一个新对象。anotherPerson 对象拥有 person 的所有属性和方法，但添加了一个名为 sayHi() 的新方法。

当你主要关注对象而非自定义类型和构造函数时，寄生继承是另一种可使用的模式。寄生继承不需要 object() 方法；任何返回新对象的函数都符合该模式。

> 请记住，使用寄生继承向对象添加函数会导致与函数重用相关的低效问题，这与构造函数模式类似。

## 寄生组合继承

组合继承是 JavaScript 中最常用的继承模式，尽管它并非没有低效之处。该模式中最低效的部分是超类型构造函数始终会被调用两次：一次用于创建子类型的原型，另一次在子类型构造函数内部。本质上，子类型原型最终会拥有超类型对象的所有实例属性，但这些属性会在子类型构造函数执行时被覆盖。请再次考虑组合继承示例：

```javascript
function SuperType(name){
    this.name = name;
    this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function(){
    alert(this.name);
};

function SubType(name, age){
    SuperType.call(this, name);    //second call to SuperType()
    this.age = age;
}

SubType.prototype = new SuperType();    //first call to SuperType()
SubType.prototype.constructor = SubType;
SubType.prototype.sayAge = function(){
    alert(this.age);
};
```

高亮的代码行指示 SuperType 构造函数何时执行。执行这段代码时，SubType.prototype 最终会拥有两个属性：name 和 colors。这些是 SuperType 的实例属性，但现在位于 SubType 的原型上。当调用 SubType 构造函数时，SuperType 构造函数也会被调用，这会在新对象上创建实例属性 name 和 colors，从而遮盖原型上的属性。图 6-6 说明了这一过程。

![](img/aa3758c8bb399783ef1ddf650540c2c3_254_0.png)

图 6-6

如你所见，存在两组 `name` 和 `colors` 属性；一组在实例上，另一组在 `SubType` 原型上。这是调用 `SuperType` 构造函数两次的结果。幸运的是，有办法避免这个问题。

寄生组合继承使用构造函数窃取来继承属性，但使用一种混合形式的原型链来继承方法。基本思路是：不再调用超类型构造函数来为子类型分配原型，你只需要超类型原型的一个副本。本质上，使用寄生继承从超类型的原型继承，然后将结果分配给子类型的原型。寄生组合继承的基本模式如下：

```javascript
function inheritPrototype(subType, superType){
   var prototype = object(superType.prototype); //create object
   prototype.constructor = subType; //augment object
   subType.prototype = prototype; //assign object
}
```

`inheritPrototype()` 函数实现了非常基本的寄生组合继承。该函数接受两个参数：子类型构造函数和超类型构造函数。在函数内部，第一步是创建超类型原型的一个克隆。接下来，将 `constructor` 属性赋值给 `prototype`，以弥补原型被覆盖时丢失默认 `constructor` 属性的问题。最后，将子类型的原型分配给新创建的对象。调用 `inheritPrototype()` 可以替换前面示例中的子类型原型赋值，如下所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_255_0.png)

```javascript
function SuperType(name){
   this.name = name;
   this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function(){
   alert(this.name);
};

function SubType(name, age){
   SuperType.call(this, name);
   this.age = age;
}

inheritPrototype(SubType, SuperType);

SubType.prototype.sayAge = function(){
   alert(this.age);
};
```

ParasiticCombinationInheritanceExample01.htm

此示例更高效，因为 `SuperType` 构造函数只被调用一次，避免了在 `SubType.prototype` 上拥有不必要且未使用的属性。此外，原型链保持完整，因此 instanceof 和 isPrototypeOf() 的行为与通常情况一致。寄生组合继承被认为是引用类型最优的继承范式。

> Yahoo! 用户界面（YUI）库是第一个通过 Y.extend() 方法在广泛分发的 JavaScript 库中包含寄生组合继承的库。有关 YUI 的更多信息，请访问 http://yuilibrary.com/。

## 摘要

ECMAScript 支持面向对象（OO）编程，无需使用类或接口。对象在代码执行期间的任何点都可以被创建和增强，使对象成为动态实体而非严格定义的实体。作为类的替代，以下模式用于对象的创建：

- 工厂模式使用一个简单的函数来创建对象、分配属性和方法，然后返回对象。当构造函数模式出现时，这种模式就不再受欢迎了。

- 使用构造函数模式，可以定义自定义引用类型，这些类型可以像内置对象实例一样使用 new 操作符来创建。然而，构造函数模式有一个缺点，即其成员（包括函数）都不会被重用。由于函数可以以松散类型的方式编写，因此没有理由不能让多个对象实例共享它们。

- 原型模式考虑到了这一点，使用构造函数的 prototype 属性来分配应共享的属性和方法。组合构造函数/原型模式使用构造函数定义实例属性，并使用原型模式定义共享属性和方法。

JavaScript 中的继承主要通过原型链的概念来实现。原型链涉及将构造函数的原型分配为另一种类型的实例。这样，子类型会以类似于基于类继承的方式承担超类型的所有属性和方法。原型链的问题在于，所有继承的属性和方法都在对象实例之间共享，因此不适合单独使用。构造函数窃取模式避免了这些问题，它在子类型构造函数内部调用超类型的构造函数。这允许每个实例拥有自己的属性，但强制类型仅使用构造函数模式来定义。最流行的继承模式是组合继承，它使用原型链来继承共享属性和方法，并使用构造函数窃取来继承实例属性。

