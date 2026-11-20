

let bottles = 11;
while ( --bottles ) {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall` );
}

这段代码之所以有效，是因为只要 bottles 变量为真，循环就会继续，并且在每次循环之前，bottles 变量的值都会减 1。当 bottles 变量达到 0 时，它不再为真（请记住 0 是一个 falsy 值），因此循环将停止。请注意，你必须从多一个瓶子（11）开始，因为即使在第一个代码块运行之前，它也会先减 1。

## 无限循环

确保 while 循环中的条件在某个时刻会被满足非常重要，否则你的代码可能会陷入无限循环，从而可能导致程序崩溃。

请看下面的循环：

```
let n = 1;
while (n>0) {
  console.log('Hello');
  n++;
}
```

这个循环会一直运行，因为变量 n _总是_ 会大于零。当这种情况发生时，大多数浏览器会警告你有一个运行缓慢的脚本，并给你停止它的选项。如果没有，你可以通过关闭标签页或重启浏览器来终止进程。显然，你希望避免这种情况发生；尤其是面向公众的代码时。

## do ... while 循环

do ... while 循环与 while 循环类似。唯一的区别是条件位于代码块之后：

```
do {
do something
} while(condition)
```

这意味着无论条件为真还是假，代码块都会至少运行一次。

下面是我们之前看到的同一个示例，改写为 do ... while 循环：

```
let bottles = 10;
do {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--;
} while (bottles > 0)
```

## for 循环

for 循环可能是 JavaScript 中最常用的循环类型，其形式如下：

```
for (initialization ; condition ; after) { do something }
```

初始化代码在循环开始前运行，通常用于初始化循环中使用的任何变量。条件必须满足，循环才能继续。后置代码是在每次循环迭代后执行的操作，通常用于递增某种计数器。

下面是用 for 循环编写的绿色瓶子示例：

```
for (let bottles = 10 ; bottles > 0 ; bottles--) {
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
}
```

for 循环的每个部分都是可选的，代码可以写成：

```
let bottles = 10; // bottles is initialized here instead
for ( ; bottles > 0 ; ) { // empty initialization and
increment
  console.log(`There were ${bottles} green bottles, hanging on
a wall. And if one green bottle should accidentally fall,
there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--; // increment moved into code block
}
```

如你所见，可以使用 while 循环、do ... while 循环或 for 循环来达到相同的结果。for 循环被认为更清晰，因为循环的所有细节（初始化、条件和递增）都显示在同一位置，并保留在实际代码块之外。

## 嵌套 for 循环

你可以将一个循环放在另一个循环内部来创建嵌套循环。它会有一个内层循环，在外层循环的下一步发生之前，内层循环会完全运行完毕。

下面是一个生成 12 x 12 乘法表的示例：

```
for(let i=1 ; i<13 ; i++){
  for(let j=1 ; j<13 ; j++){
    console.log(`${j} multiplied by ${i} is ${i*j}`);
  }
}
```

外层循环从 i=1 计数到 i=12。对于外层循环的每次迭代，内层循环从 j=1 计数到 j=12。这意味着它在第一次迭代时以 i = 1 和 j = 1 开始，产生以下输出并记录到控制台：

<< 1 multiplied by 1 is 1

在下一次迭代中，我们仍在内层循环内，因此 i 保持为 1，但 j 递增到 2，得到：

<< 1 multiplied by 2 is 2

j 会继续增加，直到达到 12。之后，我们离开内层循环并返回外层循环，其中 i 增加到 2。然后我们重新进入内层循环，j 被重置回 1 并再次开始计数到 12。这会持续到最后一次迭代产生以下行：

<< 12 multiplied by 12 is 144

## 遍历数组

可以使用 for 循环遍历数组中的每个值。如果我们使用之前的 avengers 数组示例，可以创建一个 for 循环，使用以下循环将数组中的每个项输出到控制台：

```
for(let i=0, max=avengers.length; i < max; i++){
console.log(avengers[i]);
}
<< 'Black Widow'
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

在这个示例中有几点需要注意。数组索引从零开始编号，因此请确保 `for` 循环中初始计数器的值也从零开始。我们希望循环继续直到达到数组的长度；这可以在 `for` 循环的初始化部分设置为变量 max，然后条件变为 `i < max`。这比使用 `i < avengers.length` 更可取，因为否则在每次循环迭代后都必须重新计算 avengers 数组的长度。这听起来可能不那么重要，但在使用大型数组时，它会对程序的速度产生很大影响。

ES6 为数组引入了一个改进的迭代器函数，称为 `for`-of 循环，它使用略有不同的语法：

```
for(const value of avengers) {
console.log(value);
}
<< 'Black Widow'
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

这用一个变量（上面示例中的 `value`）替换了 `for` 循环的所有设置，该变量表示数组中每个元素的值。请注意，此变量需要使用 `const` 声明。

## 遍历集合

集合是 **可枚举** 的，这意味着它们具有允许你遍历集合中每个值的方法。循环将按照值添加到集合中的 _相同顺序_ 遍历每个值。为了演示这一点，我们将使用之前创建的字母集合：

```
const letters = new Set('hello');
```

我们可以使用 for-of 循环遍历集合中的每个值，如下所示：

```
for(const letter of letters) {
  console.log(letter);
}
<< h
e
l
o
```

请注意，弱集是 **不可枚举** 的，因此无法以这种方式遍历它们。

## 遍历映射

映射也是可枚举的，因此也可以以类似于集合的方式遍历映射。循环将按照键值对添加到映射中的相同顺序遍历每个键值对。例如，让我们使用之前创建的 romanNumerals 映射：

```
const romanNumerals = new Map();
romanNumerals.set(1, 'I').set(2, 'II').set(3, 'III').set(4, 'IV')
  .set(5, 'V');
romanNumerals
<< Map { 1 => 'I', 2 => 'II', 3 => 'III', 4 => 'IV', 5 => 'V' }
```

每个映射对象都有一个 keys() 方法，允许我们使用以下 for-of 循环遍历每个键：

```
for(const key of romanNumerals.keys()) {
  console.log(key);
}
<< 1
2
3
4
5
```

还有一个 values() 方法，允许我们以类似的方式遍历值：

```
for(const value of romanNumerals.values()) {
  console.log(value);
}
<< I
II
III
IV
V
```

如果你想同时访问键和值，可以使用 entries() 方法：

```
for(const [key,value] of romanNumerals.entries()) {
  console.log(`${key} in Roman numerals is ${value}`);
}
<< 1 in Roman numerals is I
2 in Roman numerals is II
3 in Roman numerals is III

