

```
const total = words.reduce( (acc,word) => acc +
  word.length,0 );
<< 36
```

一个简单的除法运算告诉我们平均单词长度：

```
const average = total/words.length;
<< 4
```

## filter() 方法

filter() 方法返回一个新数组，该数组仅包含原始数组中作为回调函数参数传递后返回 true 的项。例如，我们可以使用以下代码将数字数组筛选为仅包含偶数：

```
const numbers = [ 2, 7, 6, 5, 11, 23, 12 ]
numbers.filter(x => x%2 === 0 ); // this returns true if
=> the number is even
<< [ 2, 6, 12 ]
```

filter() 方法提供了一种从数组中查找所有真值的有用方法：

```
const array = [ 0, 1, '0', false, true, 'hello' ];
array.filter(Boolean);
<< [ 1, '0', true, 'hello' ]
```

这利用了 Boolean() 函数会返回值的布尔表示这一事实，因此只有真值会返回 true 并被 filter() 方法返回。

要查找所有假值，可以使用以下过滤器：

```
array.filter(x => !x);
[ 0, false ]
```

这使用了非运算符 ! 来返回值的布尔表示的补集。这意味着任何假值都会返回 true 并被 filter 返回。

还有其他使用回调的数组方法值得探索，例如 reduceRight()、every()、find() 和 some()。有关它们的更多信息可以在 Mozilla Developer Network³ 上找到。

## 将迭代器链式调用

各种迭代器函数可以组合使用，对存储在数组中的数据进行强大的转换。这是通过一种称为将方法链式调用的过程实现的。

链式调用之所以有效，是因为迭代器函数返回一个数组，这意味着另一个迭代器函数可以链接到末尾，并应用于新数组。

例如，我们可以使用 map() 方法对数组中的每个数字求平方，然后在末尾链式调用 reduce() 方法将结果相加，从而计算平方数之和：

```
[1,2,3].map( x => x*x ).reduce((acc,x) => acc + x );
<< 14
```

另一个更复杂的示例可以用于获取订单数组，使用 map() 对它们应用销售税，然后使用 reduce() 计算总额：

```
const sales = [ 100, 230, 55];
totalAfterTaxSales = sales.map( (amount) => amount * 1.15 ).reduce( (acc,val) => acc + val );
<< 442.75
```

SitePoint⁴ 上有关于将迭代器链式调用的一些很好的示例。

## 改进 mean() 函数

本章前面我们创建了一个 mean() 函数，用于计算任意数量参数的平均值。我们可以通过使用 reduce() 方法将所有提供的值相加来改进它：

```
function mean(array) {
const total = array.reduce((a, b) => a + b);
return total/array.length;
}
```

我们的下一项改进是将回调作为最后一个参数，指定在计算平均值之前要应用于所有数字的函数。这将允许我们计算诸如所有数字翻倍或平方后的平均值等内容。

以下是接受回调的改进函数的代码：

```
function mean(array,callback) {
if (callback) {
array.map( callback );
}
const total = array.reduce((a, b) => a + b);
return total/array.length;
}
```

此代码与我们之前的 `mean()` 函数类似，只是在以下 `if` 块中，我们检查是否提供了回调。如果提供了，则在将值添加到总数之前先应用回调；否则，总数仅使用作为第一个参数给出的数组中的值来计算：

让我们试着使用它：

```
mean([2,5,7,11,4]); // this should just calculate the mean
<< 5.8
```

现在让我们使用匿名箭头函数在计算平均值之前将所有数字翻倍：

```
mean([2,5,7,11,4], x => 2*x);
<< 11.6
```

这相当于计算 2*2、2*5、2*7、2*11 和 2*4 的平均值。

最后，让我们使用本章前面编写的 square 函数作为回调，在计算平均值之前对所有数字求平方：

```
mean([2,5,7,11,4],square);
<< 43
```

这相当于计算 2²、5²、7²、11² 和 4² 的平均值。

希望这些示例有助于展示使用回调如何使函数更强大、更灵活。

## Quiz Ninja 项目

现在我们对函数有了良好的理解，将尝试重构 Quiz Ninja 项目的代码，使其使用函数来描述程序的主要部分。重构是在不改变代码行为的情况下，改进代码结构和可维护性的过程。

我们要做的是用函数替换一些代码块。这将使代码更易于遵循和维护，因为如果我们想更改功能，只需更改相关函数内的代码即可。

打开 main.js 文件，并用以下代码替换所有代码：

```
const quiz = [
 ["What is Superman's real name?","Clark Kent"],
 ["What is Wonder Woman's real name?","Diana Prince"],
 ["What is Batman's real name?","Bruce Wayne"]
];

function start(quiz){
 let score = 0;

 // main game loop
 for(const [question,answer] of quiz){
 const response = ask(question);
 check(response,answer);
 }
 // end of main game loop

gameOver();

 // function declarations
 function ask(question){
 return prompt(question);
 }

function check(response,answer){
if(response === answer){
    alert('Correct!');
    score++;
} else {
    alert('Wrong! The correct answer was ${answer}');
    }
}

function gameOver(){
    alert('Game Over, you scored ${score} point${score === 1 ? 's' : ''}');
    }

start(quiz);
```

此代码的第一部分保持不变——我们创建一个问题和答案的映射，并将其存储在 quiz 变量中。

接下来我们创建一个名为 play() 的函数。这是包含游戏所有步骤的主游戏函数。该函数还包含若干有助于描述游戏运行方式的函数。它首先将名为 score 的变量初始化为 0。

之后，它遍历 quiz 数组，并为每个问题调用 ask() 函数。然后，我们调用 check() 函数来检查玩家的回答是否正确。在遍历完 quiz 数组中的每个问题后，游戏结束，因此会调用 gameOver() 函数。

这展示了如何通过将代码抽象为命名描述性的独立函数来简化代码。另一个好处是，它允许我们在以后更改函数内容。例如，如果我们决定更改检查问题的方式，只需编辑 check() 函数即可。

ask()、check() 和 gameOver() 函数定义在 play() 函数体的末尾。它们需要作为嵌套函数放置在 play() 函数内部，因为这使它们可以访问 play() 函数作用域内定义的任何变量。由于它们使用函数声明定义，因此会被提升，所以可以在调用后定义。

ask() 函数接受一个 question 参数。函数名和参数名的这种组合用于使代码非常具有描述性——它几乎读起来像一个英语句子：“提出问题。”它使用提示对话框，并返回玩家输入的文本，然后将其保存在名为 answer 的变量中。

check() 函数写在 ask() 函数之后，有两个参数：response 和 answer。函数名和参数名的这种组合再次使代码读起来更像英语句子。以这种方式命名函数意味着我们不需要使用注释来解释代码的作用——它是自解释的。

此函数使用与上一章相同的逻辑来检查玩家输入的答案是否与映射中存储的答案相同。如果是，则将分数增加 1；如果不是，则显示一个警告对话框来告诉他们答案应该是什么。

当所有问题都已询问，所有答案都已检查后，循环终止，并调用 gameover() 函数。这使用警告对话框来提供关于有多少个问题回答正确的反馈，使用与上一章相同的代码。

文件末尾有一行重要代码：

```
start(quiz);
```

这会使用 quiz 变量作为参数调用 start() 函数。这是实际启动测验所必需的！

做出这些更改后，通过在浏览器中打开 index.html 文件来尝试玩测验。

在玩游戏时，您可能会注意到测验的功能没有任何变化。这是重构代码的一个示例——应用程序的功能保持不变，但底层代码变得更加灵活、更易于维护，并且由于使用了函数，可读性和描述性也大大增强。我们将大部分内部游戏逻辑抽象化到

