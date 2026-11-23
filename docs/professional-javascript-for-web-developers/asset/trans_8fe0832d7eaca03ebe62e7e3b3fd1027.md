
在进行字符串比较时，如果在“5”之前，数组会相应更新。显然，在许多情况下这不是最佳解决方案，因此 sort() 方法允许你传入一个比较函数，用于指示哪个值应排在哪个值之前。

比较函数接受两个参数。如果第一个参数应排在第二个之前，则返回负数；如果两个参数相等，则返回零；如果第一个参数应排在第二个之后，则返回正数。下面是一个简单比较函数的示例：

```
function compare(value1, value2) {
    if (value1 < value2) {
        return -1;
    } else if (value1 > value2) {
        return 1;
    } else {
        return 0;
    }
}
```

这个比较函数适用于大多数数据类型，可以将其作为参数传递给 sort() 方法来使用，如下例所示：

```
var values = [0, 1, 5, 10, 15];
values.sort(compare);
alert(values); //0,1,5,10,15
```

当比较函数传递给 sort() 方法时，数字将保持正确顺序。当然，如果你只是交换返回值，比较函数也可以生成降序结果，如下所示：

```
function compare(value1, value2) {
    if (value1 < value2) {
        return 1;
    } else if (value1 > value2) {
        return -1;
    } else {
        return 0;
    }
}
```

```
var values = [0, 1, 5, 10, 15];
values.sort(compare);
alert(values); //15,10,5,1,0
```

在这个修改后的示例中，如果第一个值应排在第二个之后，比较函数返回 1；如果第一个值应排在第二个之前，则返回 -1。交换这些值意味着较大的值将排在前面，数组将按降序排列。当然，如果你只是想反转数组中项目的顺序，reverse() 比排序快得多。reverse() 和 sort() 都返回它们作用的数组的引用。

对于数值类型以及 valueOf() 方法返回数值的对象（例如 Date 对象），可以使用更简单版本的比较函数。在这两种情况下，你只需用第一个值减去第二个值，如下所示：

```
function compare(value1, value2){
    return value2 - value1;
}
```

因为比较函数通过返回小于零、等于零或大于零的数字来工作，减法操作能恰当地处理所有情况。

## 操作方法

处理数组中已包含的项目有多种方式。例如，concat() 方法允许你基于当前数组中的所有项目创建一个新数组。该方法首先创建数组的副本，然后将方法参数追加到末尾并返回新构建的数组。当不传入参数时，concat() 只是克隆数组并返回它。如果传入一个或多个数组，concat() 会将这些数组中的每个项目追加到结果的末尾。如果值不是数组，则它们会被简单地追加到结果数组的末尾。请看下例：

```
var colors = ["red", "green", "blue"];
var colors2 = colors.concat(["yellow", ["black", "brown"]]);

alert(colors);    //red,green,blue
alert(colors2);   //red,green,blue,yellow,black,brown
```

ArrayTypeConcatExample01.htm

这段代码以包含三个值的 colors 数组开始。在 colors 上调用 concat() 方法，传入字符串 "yellow" 和一个包含 "black" 和 "brown" 的数组。存储在 colors2 中的结果包含 "red"、"green"、"blue"、"yellow"、"black" 和 "brown"。原始数组 colors 保持不变。

下一个方法是 slice()，它创建一个包含数组中一个或多个已有项目的数组。slice() 方法可以接受一个或两个参数：要返回的项目的起始位置和结束位置。如果只有一个参数，该方法返回从该位置到数组末尾的所有项目。如果有两个参数，该方法返回从起始位置到结束位置之间的所有项目，不包括结束位置的项目。请记住，此操作不会以任何方式影响原始数组。请看以下示例：

```
var colors = ["red", "green", "blue", "yellow", "purple"];
var colors2 = colors.slice(1);
var colors3 = colors.slice(1,4);
alert(colors2); //green,blue,yellow,purple
alert(colors3); //green,blue,yellow
```

在这个示例中，colors 数组最初包含五个项目。调用 slice() 并传入 1 会得到一个包含四个项目的数组，省略了“red”，因为操作从位置 1 开始复制，该位置包含“green”。生成的 colors2 数组包含“green”、“blue”、“yellow”和“purple”。colors3 数组是通过调用 slice() 并传入 1 和 4 构建的，这意味着该方法将从位置 1 的项目开始复制，并在位置 3 的项目处停止复制。结果，colors3 包含“green”、“blue”和“yellow”。

> 如果 slice() 的起始位置或结束位置是负数，则该数字将从数组长度中减去以确定适当的位置。例如，在包含五个项目的数组上调用 slice(-2, -1) 与调用 slice(3, 4) 相同。如果结束位置小于起始位置，则返回一个空数组。

也许最强大的数组方法是 splice()，它可以以多种方式使用。splice() 的主要目的是将项目插入数组中间，但使用此方法有三种不同的方式。它们如下：

- 删除 — 只需指定两个参数（要删除的第一个项目的位置和要删除的项目数量），即可从数组中删除任意数量的项目。例如，splice(0, 2) 删除前两个项目。

- 插入 — 通过提供三个或更多参数（起始位置、0（要删除的项目数量）和要插入的项目），可以将项目插入到特定位置。可选地，你可以指定第四个参数、第五个参数或任意数量的其他参数来插入。例如，splice(2, 0, “red”, “green”) 将字符串“red”和“green”插入到位置 2 的数组中。

- 替换 — 如果指定三个参数（起始位置、要删除的项目数量和任意数量的要插入的项目），可以在同时删除项目的同时将项目插入到特定位置。要插入的项目数量不必与要删除的项目数量匹配。例如，splice(2, 1, “red”, “green”) 删除位置 2 的一个项目，然后将字符串“red”和“green”插入到位置 2 的数组中。

splice() 方法始终返回一个包含从数组中删除的任何项目的数组（如果未删除任何项目，则返回一个空数组）。以下代码说明了这三种用法：

![](img/aa3758c8bb399783ef1ddf650540c2c3_159_0.png)

```
var colors = ["red", "green", "blue"];
var removed = colors.splice(0,1); //remove the first item
alert(colors); //green,blue
alert(removed); //red - one item array

removed = colors.splice(1, 0, "yellow", "orange"); //insert two items at position 1
alert(colors); //green,yellow,orange,blue
alert(removed); //empty array

removed = colors.splice(1, 1, "red", "purple"); //insert two values, remove one
alert(colors); //green,red,purple,orange,blue
alert(removed); //yellow - one item array
```

这个示例以包含三个项目的 colors 数组开始。第一次调用 splice 时，它只是删除第一个项目，使 colors 剩下项目 "green" 和 "blue"。第二次调用 splice() 时，它在位置 1 插入两个项目，使 colors 包含 "green"、"yellow"、"orange" 和 "blue"。此时未删除任何项目，因此返回一个空数组。最后一次调用 splice() 时，它从位置 1 开始删除一个项目，并插入 "red" 和 "purple"。执行完所有这些代码后，colors 数组包含 "green"、"red"、"purple"、"orange" 和 "blue"。

## 位置方法

ECMAScript 5 为数组实例添加了两个项目定位方法：indexOf() 和 lastIndexOf()。每个方法都接受两个参数：要查找的项目和可选的起始查找索引。indexOf() 方法从数组前面（项目 0）开始搜索并继续向后，而 lastIndexOf() 从数组的最后一个项目开始并继续向前。

这些方法各自返回项目在数组中的位置，如果项目不在数组中，则返回 -1。在将第一个参数与数组中的每个项目进行比较时，使用恒等比较，这意味着项目必须严格相等，就像使用 === 进行比较一样。以下是此用法的一些示例：

```
var numbers = [1,2,3,4,5,4,3,2,1];

alert(numbers.indexOf(4)); //3
alert(numbers.lastIndexOf(4)); //5

alert(numbers.indexOf(4, 4)); //5
alert(numbers.lastIndexOf(4, 4)); //3

var person = { name: "Nicholas" };
var people = [ { name: "Nicholas" }];
```
