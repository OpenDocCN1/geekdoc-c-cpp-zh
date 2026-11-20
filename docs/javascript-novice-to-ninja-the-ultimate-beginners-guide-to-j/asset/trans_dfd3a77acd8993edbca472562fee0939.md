

superman.friends = [batman,wonderWoman,aquaman]

superman.findFriends = function(){
this.friends.forEach(function(friend) {
console.log('${friend.name} is friends with ${this.name}');
});
};

superman.findFriends()
<< Batman is friends with undefined
Wonder Woman is friends with undefined
Aquaman is friends with undefined

findFriends() 方法无法产生预期输出，因为 this.name 实际上引用的是全局 window 对象的 name 属性，其值为 undefined。

解决这个问题有几种方法。

## 使用 that = this

一种常见的解决方案是在嵌套函数之前将变量 that 设置为等于 this，并在嵌套函数中引用 that 而不是 this。下面是使用 that 的示例：

```
superman.findFriends = function(){
const that = this;
this.friends.forEach(function(friend) {
console.log('${friend.name} is friends with ${that.name}');
});
};

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

你可能还会看到使用 self 或 _this 以同样的方式来维持作用域。

## 使用 bind(this)

bind() 方法是所有函数都有的方法，用于设置函数中 this 的值。如果在 this 仍在作用域内时将其作为参数传递给 bind()，则嵌套函数内对 this 的任何引用都将绑定到调用原始方法的对象：

```
superman.findFriends = function() {
  this.friends.forEach(function(friend) {
    console.log(`${friend.name} is friends with ${this.name}`);
  }).bind(this));
}

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

## 使用 for-of 代替 forEach()

ES6 为数组引入了 for-of 语法，这不需要使用嵌套函数，因此 this 仍绑定到 superman 对象：

```
superman.findFriends = function() {
  for(const friend of this.friends) {
    console.log(`${friend.name} is friends with ${this.name}`);
  };
}

superman.findFriends();
<< Batman is friends with Superman
```

## 使用箭头函数

箭头函数在 ES6 中引入，使用它们的一个优势是它们没有自己的 this 上下文，因此 this 仍绑定到发起函数调用的原始对象：

```
superman.findFriends = function() {
  this.friends.forEach((friend) => {
    console.log(`${friend.name} is friends with ${this.name}`);
  });
};

superman.findFriends();
<< Batman is friends with Superman
Wonder Woman is friends with Superman
Aquaman is friends with Superman
```

因此，在回调中需要匿名函数时应使用箭头函数（而且它们敲起来也更少！）

## 从原型借用方法

可以从对象借用方法，而无需继承其所有属性和方法。这是通过引用想要借用的函数来实现的（即不带括号，以免被调用）。

例如，batman 对象没有 superman 对象拥有的任何超能力方法，但我们可以创建对它们的引用，然后由另一个对象使用。例如，我们可以通过引用 superman 对象的 fly 方法来创建一个 fly() 函数：

```
const fly = superman.fly;
```

现在可以使用所有函数都有的 call 方法在另一个对象上调用此方法，我们在第 11 章中学习过：

```
fly.call(batman);
<< Up, up and away! Batman soars through the air!
```

### 借用数组方法

借用方法最常见的用途之一是在 ES5 中从数组借用方法。JavaScript 中有许多类数组对象，例如函数中可用的 arguments 对象，以及许多 DOM 方法返回的节点列表。它们表现得像数组，但缺少数组拥有的许多方法——如果它们有这些方法通常会很方便。

例如，arguments 对象可以通过赋值一个指向它的变量来使用 Array 构造函数原型上的 slice() 方法：

```
const slice = Array.prototype.slice;
```

然后可以使用 call() 方法在 arguments 对象上调用此方法：

```
slice.call(arguments, 1, 3);
```

call() 方法将要应用函数的对象作为其第一个参数，然后是通常的参数。

该方法也可以直接从数组字面量借用，如下所示：

```
[].slice.call(arguments, 1, 3)
```

可以使用不带参数的 slice() 方法将类数组对象有效地转换为数组：

```
const argumentsArray = Array.prototype.slice.call(arguments);
```

这将把 arguments 对象作为数组返回（因为 slice() 方法返回一个数组）。

从 ES6 开始，大多数这些技术都不再需要，因为可以使用 Array.from() 方法将类数组对象转换为数组：

```
const argumentsArray = Array.from(arguments);
```

或者，可以使用展开运算符轻松地将类数组对象转换为数组，如下所示：

```
const argumentsArray = [...arguments];
```

你在实际项目中仍然会看到大量使用“数组方法借用”技术，转译器也使用这些技术来复制 ES6 功能。

## 组合优于继承

面向对象编程有很多好处，但继承也带来了一些问题。

本章前面我们创建了一个 Turtle 类，然后扩展该类创建了一个名为 ninjaTurtle 的子类。但是 ninjaTurtle 类应该是 Turtle 类的子类还是 Ninja 类的子类？有些语言使用多重继承（虽然 JavaScript 不是其中之一），但这可能带来的问题比解决的问题更多。

“大猩猩香蕉”问题发生在你需要一个对象的方法，因此从该对象继承时。这个名字来自 Erlang 编程语言创建者 Joe Armstrong 的一句名言：

> 你想要一根香蕉，但你得到的是一只拿着香蕉和整个丛林的大猩猩。

他描述的问题是，如果一个对象需要 Gorilla 类所属的 banana() 方法，你必须继承整个类才能访问该方法。但是，除了你想要的方法之外，对象还会继承许多不需要的其他属性和方法，导致其变得不必要地臃肿。

一种旨在解决这些问题的设计模式是使用“组合优于继承”。这种方法主张创建描述单个任务或行为的小对象，并将其用作更复杂对象的构建块。这与我们在上一章中讨论的纯函数的想法类似。这些单任务对象更易于测试和维护，可以使用 mixin 函数组合在一起，以创建更复杂的对象。组合优于继承将对象视为相互组合以构成其他对象的构建块，而不是彼此层叠的单体结构的类。

如果你确实决定使用类，建议将其做得“精简”——即不要拥有太多属性和方法。创建类时的另一个良好做法是保持继承链简短。如果你有很长的继承链，这些链末端的对象通常最终会充斥着不需要的属性和方法。如果链中的任何对象需要更改，这也会造成问题，因为这些更改也会影响链中的其他对象。一个好的经验法则是只继承一次，将继承链保持在仅两个对象，这样排查任何问题都容易得多。

如果你想使用类中的某个特定方法，但它拥有许多你不需要的属性和方法，那么最好只是借用

