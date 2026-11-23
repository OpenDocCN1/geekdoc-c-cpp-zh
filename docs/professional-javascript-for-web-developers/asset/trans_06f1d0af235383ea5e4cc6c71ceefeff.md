
toLocaleString() 方法最终可能返回与 toString() 和 valueOf() 相同的值，但并非总是如此。当在数组上调用 toLocaleString() 时，它会创建一个以逗号分隔的数组值字符串。此方法与另外两个方法的唯一区别在于，toLocaleString() 调用每个项目的 toLocaleString() 而不是 toString() 来获取其字符串值。请参阅以下示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_152_0.png)

```
var person1 = {
    toLocaleString : function () {
        return "Nikolaos";
    },
    toString : function() {
        return "Nicholas";
    }
};
var person2 = {
    toLocaleString : function () {
        return "Grigorios";
    },
    toString : function() {
        return "Greg";
    }
};
var people = [person1, person2];
alert(people); //Nicholas,Greg
alert(people.toString()); //Nicholas,Greg
alert(people.toLocaleString()); //Nikolaos,Grigorios
```

这里定义了两个对象，person1 和 person2。每个对象都定义了 toString() 方法和 toLocaleString() 方法，它们返回不同的值。创建了一个名为 people 的数组来包含这两个对象。当传入 alert() 时，输出为 "Nicholas,Greg"，因为数组中每个项目上都会调用 toString() 方法（与在下一行显式调用 toString() 相同）。当在数组上调用 toLocaleString() 时，结果为 "Nikolaos,Grigorios"，因为这会在每个数组项上调用 toLocaleString()。

继承的方法 toLocaleString()、toString() 和 valueOf() 都会将数组项作为逗号分隔的字符串返回。可以使用 join() 方法构建带有不同分隔符的字符串。join() 方法接受一个参数，即要使用的字符串分隔符，并返回包含所有项的字符串。请参阅此示例：

```
var colors = ["red", "green", "blue"];
alert(colors.join(",")); //red,green,blue
alert(colors.join("||")); //red||green||blue
```

这里，在 colors 数组上使用了 join() 方法来复制 toString() 的输出。通过传入逗号，结果是一个逗号分隔的值列表。在最后一行，传入了双竖线，结果是字符串 "red|green|blue"。如果向 join() 方法传入无值或 undefined，则使用逗号作为分隔符。Internet Explorer 7 及更早版本错误地将字符串 "undefined" 用作分隔符。

> 如果数组中的某一项为 null 或 undefined，则在 join()、toLocaleString()、toString() 和 valueOf() 的结果中将其表示为空字符串。

## 栈方法

ECMAScript 数组的一个有趣之处在于，它们提供了一种方法，使数组表现得像其他数据结构一样。数组对象可以像堆栈一样工作，堆栈是限制项插入和删除的一组数据结构之一。堆栈被称为后进先出（LIFO）结构，这意味着最近添加的项是第一个被移除的。堆栈中项的插入（称为 push）和移除（称为 pop）仅在一个点发生：堆栈顶部。ECMAScript 数组专门提供 push() 和 pop() 以允许堆栈般的行为。

```
var colors = new Array();    //create an array
var count = colors.push("red", "green");  //push two items
alert(count);    //2

count = colors.push("black");    //push another item on
alert(count);    //3

var item = colors.pop();    //get the last item
alert(item);    //"black"
alert(colors.length);    //2
```

在这段代码中，创建了一个用作堆栈的数组（请注意，使其工作不需要特殊代码；push() 和 pop() 是数组的默认方法）。首先，使用 push() 将两个字符串推入数组末尾，并将结果存储在变量 count 中（其值为 2）。然后，又推入一个值，结果再次存储在 count 中。由于数组中现在有三个项，push() 返回 3。当调用 pop() 时，它返回数组中的最后一项，即字符串 "black"。数组随后只剩下两个项。

堆栈方法也可以与所有其他数组方法结合使用，如本示例所示：

```
var colors = ["red", "blue"];
colors.push("brown"); //add another item
colors[3] = "black"; //add an item
alert(colors.length); //4
var item = colors.pop(); //get the last item
alert(item); //"black"
```

这里，数组初始化为两个值。通过 push() 添加第三个值，并通过直接赋值到位置 3 添加第四个值。当调用 pop() 时，它返回字符串 "black"，这是添加到数组中的最后一个值。

## 队列方法

正如堆栈在后进先出（LIFO）数据结构中限制访问一样，队列在先进先出（FIFO）数据结构中限制访问。队列将项添加到列表末尾，并从列表前端检索项。由于 push() 方法将项添加到数组末尾，因此模拟队列所需的只是一个用于检索数组中第一个项的方法。用于此目的的数组方法称为 shift()，它删除数组中的第一个项并将其返回，同时使数组长度减一。将 shift() 与 push() 结合使用，允许将数组用作队列：

```
var colors = new Array(); //create an array
var count = colors.push("red", "green"); //push two items
alert(count); //2
count = colors.push("black"); //push another item on
alert(count); //3
var item = colors.shift(); //get the first item
alert(item); //"red"
alert(colors.length); //2
```

此示例使用 push() 方法创建一个包含三种颜色的数组。高亮行显示了使用 shift() 方法检索数组中的第一个项，即 "red"。移除该项后，"green" 移至第一个位置，"black" 移至第二个位置，数组剩下两个项。

ECMAScript 还为数组提供了 unshift() 方法。正如名称所示，unshift() 执行与 shift() 相反的操作：它将任意数量的项添加到数组前端，并返回新的数组长度。通过将 unshift() 与 pop() 结合使用，可以模拟反向队列，即新值添加到数组前端，而值从数组末端检索，如本示例所示：

```
var colors = new Array(); //create an array
var count = colors.unshift("red", "green"); //push two items
alert(count); //2
count = colors.unshift("black"); //push another item on
alert(count); //3
var item = colors.pop(); //get the first item
alert(item); //"green"
alert(colors.length); //2
```

在这段代码中，创建了一个数组，然后使用 unshift() 对其填充。首先将 “red” 和 “green” 添加到数组，然后添加 “black”，结果顺序为 “black”、“red”、“green”。当调用 pop() 时，它移除最后一项 “green” 并将其返回。

> Internet Explorer 7 及更早版本对于 unshift() 始终返回 undefined，而不是数组的新长度。Internet Explorer 8 在非兼容模式下会正确返回长度。

## 重新排序方法

有两种方法直接处理数组中现有项的重新排序：reverse() 和 sort()。如所料，reverse() 方法只是反转数组中项的顺序。请参阅此代码：

```
var values = [1, 2, 3, 4, 5];
values.reverse();
alert(values); //5,4,3,2,1
```

这里，数组的值最初按顺序设置为 1、2、3、4、5。在数组上调用 reverse() 会将顺序反转为 5、4、3、2、1。此方法相当简单，但不提供太多灵活性，这时 sort() 方法就派上用场了。

默认情况下，sort() 方法将项按升序排列——最小值在前，最大值在后。为此，sort() 方法会对每个项调用 String() 强制转换函数，然后比较字符串以确定正确顺序。即使数组中的所有项都是数字，也会发生这种情况，如本示例所示：

```
var values = [0, 1, 5, 10, 15];
values.sort();
alert(values); //0,1,10,15,5
```

尽管本示例中的值最初按正确的数字顺序排列，但 sort() 方法会根据它们的字符串等效项更改该顺序。因此，尽管 5 小于 10，但字符串 “10” 排在
