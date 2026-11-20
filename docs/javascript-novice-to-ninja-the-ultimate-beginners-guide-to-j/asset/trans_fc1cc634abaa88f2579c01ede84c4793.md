

当它被调用时。要指定默认参数，只需在函数定义中为其赋予默认值：

```javascript
function hello(name='World') {
console.log(`Hello ${name}!`);
}
```

现在如果我们不带参数调用此函数，它将使用 World 作为 name 参数：

```
hello();
<< 'Hello World!'
```

我们可以通过指定自己的参数来覆盖默认值：

```
hello('Universe');
<< 'Hello Universe!'
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_161_0.png)

## ES6 之前

ES6 之前为参数赋予默认值的方法是在函数体中使用类似下面的一行代码：

```
name = name || 'World';
```

这使用逻辑 OR 运算符来检查 `name` 参数是否具有 truthy 值。如果是，则表示向函数提供了参数，`name` 将保持该值。如果没有提供参数，`name` 的值将是 undefined，它是 falsy 的，因此将采用 `World` 的值。这种方法仍然被经常使用，但它确实有一个陷阱，即依赖于 `undefined` 是 falsy。不幸的是，这并不是唯一的 falsy 值。然而，如果 `name` 参数本意是要是一个 falsy 值，例如 `0`，它将不会被使用，值仍会被设置为默认值 `World`。出于这个原因，你应尽可能坚持使用 ES6 声明默认参数的方法。

默认参数应始终放在非默认参数之后，否则无论如何都必须输入默认值。考虑下面用于计算商店折扣价格的函数：

```javascript
function discount(price, amount=10) {
return price*(100-amount)/100;
}
```

此函数接受两个参数：商品价格和要应用的折扣百分比。商店最常见的折扣是 10%，因此将其作为默认值提供。这意味着在大多数情况下可以省略 amount 参数，并且仍会应用 10% 的折扣：

```
discount(20) // standard discount of 10%
<< 18
```

如果应用不同的折扣，可以提供 amount 参数：

```
discount(15, 20) // discount of 20%
<< 12
```

然而，如果参数顺序颠倒，这将无法工作：

```javascript
function discount(amount=10, price) {
return price*(100-amount)/100;
}
```

现在如果我们尝试只用一个参数使用该函数，函数将无法工作，因为 price 未设置：

```
discount(20); // this sets amount = 20, but doesn't provide a value for price
<< NaN
```

然而，如果输入两个值，它将工作：

```
discount(10,20);
<< 18
```

这在某种程度上违背了设置默认参数的初衷！这里要记住的金科玉律是始终将默认参数放在 *所有其他参数之后*。

## 箭头函数

ES6 引入了一种称为 **箭头** 语法的新函数声明语法。这些语法通过使用更少冗长的语法，使声明函数变得更加简洁。

箭头函数可以通过箭头符号 => 来识别，这也赋予了它们名称。参数位于箭头之前，函数主体位于箭头之后。箭头函数始终是匿名的，因此如果要引用它们，必须将其赋值给变量。例如，我们之前编写的 **square** 函数可以这样写：

```
const square = x => x*x;
```

与其他声明函数的方式相比，箭头函数有许多优势：

- 它们比普通函数声明简洁得多。
- 单个参数不需要放入括号中。
- 如果函数体只有一行，则不需要将其放在块中。
- 如果 return 语句是函数体中唯一的语句，则不需要 return 关键字。

它们不将自己的 this 值绑定到函数（我们将在本书后面介绍对象时了解为什么这是一个特别有用的属性）。

在上面的 square 示例中，参数 x 不需要放入括号，因为它是唯一的参数。多个参数需要放在括号内，例如，下面的函数将两个数字相加：

```
const add = (x, y) => x + y;
```

如果函数不需要任何参数，则必须在箭头之前放一对空括号：

```
const hello = () => alert('Hello World!');
```

在所有示例中，函数主体都只有一行，因此不需要将其放在块中或显式使用 return 关键字。

较长的函数仍然需要花括号来界定函数体，并在末尾使用 return 关键字，如这个（相当简单的）计税函数所示：

```
const tax = (salary) => {
  const taxable = salary - 8000;
  const lowerRate = 0.25 * taxable;
  taxable = taxable - 20000;
  const higherRate = 0.4 * taxable;
  return lowerRate + higherRate;
}
```

如你所见，一旦函数体超过一行，许多优势就会丧失。

箭头函数非常适合短小的匿名函数，你将在本书后面经常看到它们的使用。

## 函数提升

提升是 JavaScript 解释器的一种行为，即将所有变量和函数声明移动到当前作用域的顶部，无论它们在哪里定义。

使用函数声明定义的函数会自动提升，这意味着它们可以在定义之前被调用。例如，在下面的代码中，函数 hoist() 可以在实际定义之前被调用：

```
// function is invoked at the start of the code
hoist();

// ...
// ... lots more code here
// ...

// function definition is at the end of the code
function hoist(){
console.log('Hoist Me!');
}
```

这非常有用，因为这意味着所有函数定义可以放在一起，可能放在程序末尾，而不是必须在使用前定义每个函数。

## 变量提升

使用 var 关键字的变量声明会自动移动到当前作用域的顶部。但是，变量赋值不会被提升。这意味着在函数末尾赋值的变量，在赋值之前其值将是 undefined：

```
console.log(name); // will return undefined before assignment

// variable is defined here
var name = 'Alexa';
```

```
console.log(name); // will return 'Alexa' after assignment
```

变量提升可能会造成相当大的混淆，并且还依赖于使用 var 声明变量。如果你尝试在使用 const 和 let 声明之前引用变量，将会抛出错误。更好的做法是在块的开头使用 const 和 let 声明任何变量，这样就不需要提升了。

函数表达式（将匿名函数赋值给变量）的提升方式与变量类似。因此，如果使用 var 声明，则声明会被提升，但实际函数不会。这意味着函数不能在代码中出现之前被调用：

```
// the variable helloExpression has a value of undefined, so
// the function cannot be invoked
helloExpression(); // throws an error

// the function declaration can be invoked before it is
// declared
helloDeclaration(); // returns 'hello'

// assign function expression to a variable
var helloExpression = function() {
  console.log('hello')
}

// declare function declaration
function helloDeclaration() {
  console.log('hello')
}

// The function expression can only be invoked after
// assignment
helloExpression(); // returns 'hello'
```

这是定义函数字面量的两种方式之间的主要区别，可能会影响你使用哪一种的决定。有些人喜欢使用函数表达式，因为这要求你在使用之前定义所有函数并将其赋值给变量。

提升最初可能是一个难以理解的概念——你可以在 SitePoint² 上阅读更多相关内容。

## 回调函数

还记得本章开头我们说过 JavaScript 中的函数是一等对象，因此它们的行为与其他任何对象完全相同吗？这意味着函数也可以作为参数传递给另一个函数。作为参数传递给另一个函数的函数称为回调函数。

下面是一个名为 sing() 的基本示例，它接受歌曲名称：

```
function sing(song) {
console.log( `I'm singing along to ${song}` );
}

sing( 'Let It Go' )
<< 'I'm singing along to Let It Go'
```

我们可以通过添加回调参数使 sing() 函数更加灵活：

```
function sing(song,callback) {
console.log( `I'm singing along to ${song}.` );
callback();
}
```

回调作为参数提供，然后在函数体内被调用。

