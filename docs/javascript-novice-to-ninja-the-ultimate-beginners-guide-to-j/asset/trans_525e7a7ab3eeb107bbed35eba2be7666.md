
## 但是如果函数未作为参数提供呢？

实际上没有什么可以将参数定义为回调，所以如果函数未作为参数提供，这段代码将无法工作。可以使用以下代码检查参数是否为函数：

```
if(typeof(callback) === 'function'){
callback();
}
```

只有在参数是函数时，这段代码才会尝试调用回调。

现在我们可以创建另一个名为 dance() 的函数，它可以用作回调：

```
function dance() {
console.log("I'm moving my body to the groove.");
}
```

在这些示例中，我们只是向控制台记录一条简单的消息，但从实际角度来看，这些函数可以用于做任何事情。

现在我们可以调用 sing 函数，也可以在唱歌的同时跳舞：

```
sing('Let It Go',dance);
```

```
I'm singing along to Let It Go.
I'm moving my body to the groove.
```

请注意，回调 dance 作为参数传递时没有括号。这是因为该参数只是对函数的引用。实际回调在函数体中被调用，此时使用了括号。

好吧，在这些示例中，dance() 函数实际上什么也不做，只是向控制台记录另一条消息，但希望这能向你展示，回调可以根据作为参数提供的回调函数，与 sing() 函数做非常不同的事情，从而使其成为一个更灵活的函数。

函数还可以将匿名函数作为回调。例如，假设我们想调用 sing() 函数，并且在唱歌时倒立，但我们没有 standOnHead() 函数。我们可以编写一个匿名函数来代替：

```
sing('Let It Go', ()=>{ console.log("I'm standing on my head.");});
```

```
I'm singing along to Let It Go.
I'm standing on my head.
```

这仅对一次性任务真的有用。通常最好将函数分开并命名，以便重复使用。对长函数定义使用这种方法也不是个好主意，因为回调从哪里开始、到哪里结束可能会令人困惑。命名函数也更容易识别代码中错误的来源。在此示例中，由于我们只需要一个单行匿名函数，因此它非常适合使用箭头表示法。

回调在许多 JavaScript 函数中被广泛使用，我们在书的后面会看到更多。事实上，这里有一个实际示例，解决了我们在上一章中遇到的问题：

## 使用回调对数组进行排序

在上一章中，我们看到数组有一个 sort() 方法，它将数组中的项目按字母顺序排序。这对于字符串没问题，但你可能记得，它对数字效果不佳：

```
[1,3,12,5,23,18,7].sort();
```

```
[ 1, 12, 18, 23, 3, 5, 7 ]
```

这是因为数字被转换为字符串，然后按字母顺序排列。

那么如何对数值数组进行排序呢？答案是向 sort() 方法提供一个回调函数，告诉它如何比较两个值 a 和 b。回调函数应返回以下内容：

- 如果 a 在 b 之前，则返回负值
- 如果 a 和 b 相等，则返回 0
- 如果 a 在 b 之后，则返回正值

下面是一个可用作回调来对数字进行排序的数值函数示例：

```
function numerically(a,b){
return a-b;
}
```

这只是简单地相减两个正在比较的数字，结果要么是负数（如果 b 大于 a），要么是零（如果 a 和 b 相同），要么是正数（如果 a 大于 b）。

现在可以将此函数作为回调用于 sort() 方法，以正确对数字数组进行排序：

```
[1,3,12,5,23,18,7].sort(numerically);
```

```
[1, 3, 5, 7, 12, 18, 23]
```

好多了！

## 溢出错误

在某些罕见情况下，如果数组包含一些非常大的负数，可能会发生溢出错误，a-b 的结果会小于 JavaScript 能够处理的最小数字。如果是这种情况，可以改用以下函数作为回调：

```
function numerically (a,b) {
if (a < b) {
return -1;
} else if (a> b) {
return 1;
} else {
return 0;
}
}
```

## 数组迭代器

数组有许多利用回调来使其更灵活的方法。

## 使用箭头函数

你会注意到，在这些示例中，箭头函数经常用于声明回调。这是因为它们是短函数，通常只占一行，因此非常适合使用箭头表示法。

### forEach()

在上一章中，我们看到可以使用 for 循环遍历数组中的每个值，如下所示：

```
const colors = ['Red', 'Green', 'Blue']
for(let i = 0, max = colors.length ; i < max ; i++ ) {
console.log(`Color at position ${i} is ${colors[i]}`);
}
```

```
Color at position 0 is Red
Color at position 1 is Green
Color at position 2 is Blue
```

另一种方法是使用 forEach() 方法。它将遍历数组，并使用每个值作为参数调用回调函数。回调函数接受三个参数，第一个表示数组中的值，第二个表示当前索引，第三个表示正在调用回调的数组。上面的示例可以写成：

```
colors.forEach( (color,index) =>
 console.log(`Color at position ${index} is ${color}`) );
```

```
Color at position 0 is Red
Color at position 1 is Green
Color at position 2 is Blue
```

## map()

map() 方法与 forEach() 方法非常相似。它也遍历数组，并将回调函数作为参数，在数组的每个项目上调用。这通常用于处理以数组形式从数据库返回的数据，例如向纯文本添加 HTML 标签。区别在于，它返回一个新数组，用回调函数的返回值替换每个值。例如，我们可以使用之前编写的 square 函数作为 map() 方法的回调，对数组中的每个数字进行平方：

```
[1,2,3].map( square )
```

```
[1, 4, 9]
```

匿名函数也可以用作回调。此示例将使数组中的所有数字翻倍：

```
[1,2,3].map( x => 2 * x);
```

```
[ 2,4,6 ]
```

下一个示例将数组中的每个项目放在段落 HTML 标签内，并转换为大写：

```
['red', 'green', 'blue'].map( color => '<p>' + color.toUpperCase() + '</p>' );
```

```
[ '<p>RED</p>', '<p>GREEN</p>', '<p>BLUE</p>' ]
```

请注意，在此示例和前一个示例中，匿名函数接受一个参数 color，它指代数组中的项目。此回调还可以接受两个额外参数——第二个参数指代数组中的索引号，第三个参数指代数组本身。回调通常只使用第一个索引参数，但下一个示例展示了三个参数都被使用：

```
['red', 'green', 'blue'].map( (color, index, array) =>
  `Element ${index} is ${color}. There are ${array.length} items in total.` );
```

```
[ 'Element 0 is red. There are 3 items in total.',
  'Element 1 is green. There are 3 items in total.',
  'Element 2 is blue. There are 3 items in total.' ]
```

## Reduce()

reduce() 方法是另一个遍历数组中每个值的方法，但这次它会累积地组合每个结果，只返回一个单一值。回调函数用于描述如何将数组中的每个值与运行总计组合。这通常用于计算从数组中存储的数据得出的平均值等统计信息。它通常接受两个参数。第一个参数表示迄今所有计算的累积值，第二个参数表示数组中的当前值。下面的示例展示了如何对数字数组求和：

```
[1,2,3,4,5].reduce( (acc,val) => acc + val );
```

```
15
```

在上面的示例中，acc 的值初始为 1（数组中的第一个项目），然后跟踪累积总计。数组中的下一个项目随后被添加到这个运行总计中，依此类推，直到数组中的每个项目都被相加并返回结果。

reduce() 方法在回调之后还接受第二个参数，即累加器 acc 的初始值。例如，我们可以对数组中的数字求和，但从 10 开始，而不是从 0 开始：

```
[1,2,3,4,5].reduce( (acc,val) => acc + val,10); // <--- second parameter of 10 here
```

```
25
```

另一个示例可以是计算句子中单词的平均长度：

```
const sentence = 'The quick brown fox jumped over the lazy dog'
```

```
'The quick brown fox jumped over the lazy dog'
```

可以使用 split() 方法将句子转换为数组：

```
[ 'The', 'quick', 'brown', 'fox', 'jumped', 'over', 'the', 'lazy', 'dog']
```

现在我们可以使用 reduce() 函数来计算句子中的字母总数，方法是从 0 开始计数，并在每个步骤中加上每个单词的长度：
