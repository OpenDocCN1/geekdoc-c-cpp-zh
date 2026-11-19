

这个样例类是为存储历史天气数据而创建的。它用于表示温度和降水量的月度数据记录。你会将整个文件中的这些记录加载到一个 `Array` 中。如果你想看看最热的十个月，可以按最高温度对数组进行排序。这样的排序代码如下所示。

```
def bubbleSortWeatherHighTemps(a:Array[Weather]) {
for(j <- 0 until a.length-1) {
for(i <- 0 until a.length-1-j) {
if(a(i).tmax > a(i+1).tmax) {
val tmp=a(i)
a(i)=a(i+1)
a(i+1)=tmp
}
}
}
}
```

选择冒泡排序是因为排序的简单性。很容易看出发生了什么变化。唯一的变化是传入的 `Array` 参数中的类型，以及比较是在 `Array` 元素的字段之间进行这一事实。在对 `Array` 应用此排序后，你可以使用 `take` 或 `takeRight` 来提取一端或另一端的元素。

样例类还提供了一种我们使用单值时无法真正获得的替代方案，即能够基于多个字段进行比较。对于天气数据，它很可能按时间顺序存储在数据文件中。正确的时间顺序是年份和月份字段的组合。如果你想按时间搜索条目，你可能需要一个可以查找特定年份和月份的二分查找。执行此操作的代码如下所示。

```
def binarySearchWeather(a:Array[Weather],year:Int,month:Int):Int = {
var start=0
var end=a.length
var mid=(end+start)/2
while(end>start && (a(mid).year!=year || a(mid).month!=month)) {
if(year < a(mid).year || (year==a(mid).year && month < a(mid).month)) {
end=mid
}
else {
start=mid+1
}
mid=(end+start)/2
}
if(end <= start) -1 else mid
}
```

请注意，比较变得复杂得多。它必须先比较年份，如果年份相同，则用月份来打破平局。

不幸的是，以这种方式编写时，我们需要为 `case class` 上可能想要的每种顺序编写完全独立的排序或搜索。例如，如果你想要最潮湿的月份而不是最热的月份，你需要一个单独的排序。你可能会觉得，仅为了做出如此小的改动而复制整个排序或搜索函数效率不高，应该有一种方法可以创建更通用的排序或搜索。我们可以在此处帮助改进这些针对 `case classes` 的函数。后来，在第 19 章中，我们将获得抽象这些想法的能力，使函数能够处理多种类型，而不仅仅是单一类型上的不同排序顺序。

回顾第 6.4 节，我们了解到如何通过将函数传递给递归函数来使其更强大。这种方法正是 Scala 集合库中高阶函数所采用的方法。因此，从那以后我们自己不太需要亲自使用这种方法。然而，不想为 case class 上的每一种可能顺序编写完全新的排序或搜索函数的愿望，为我们重新提出这些想法提供了动力。

如果你要编写一个按降水量对 `Weather` 对象进行排序的冒泡排序新版本，你会发现唯一要更改的是与元素比较相关的代码。为了获得可以按最高温度、降水量或与 `Weather` 类型相关的任何其他内容进行排序的排序，我们所要做的就是使比较可以从外部进行变化。这可以通过传入一个执行比较的函数来实现。对于我们的排序，我们一直在使用小于和大于进行比较，因此我们只需要传入一个表示其中一种关系的函数。我们这里选择小于，尽管代码也可以轻松重写为使用大于。此更改后的排序代码如下所示。

```
def bubbleSortWeather(a:Array[Weather],lessThan:(Weather,Weather)=>Boolean) {
for(i <- 0 until a.length-1) {
for(j <- 0 until a.length-i-1) {
if(lessThan(a(i+1),a(i))) {
val temp=a(i)
a(i)=a(i+1)
a(i+1)=temp
}
}
}
}
```

比较运算符表示为一个函数，该函数接受两个 `Weather` 对象并返回一个 `Boolean`。对该函数的调用用于 `if` 语句中。

使用这个修改后的版本，我们可以通过如下调用按最高温度排序。
`bubbleSortWeather(weather,(w1,w2)=>(w1.tmax < w2.tmax))`

或者，同样的方法可以用于按降水量排序，调用如下。
`bubbleSortWeather(weather,(w1,w2)=>(w1.precip < w2.precip))`

不仅如此，使用这个版本的排序，很容易将其更改为从最大到最小排序，而不是标准的从小到大。对于降水量，可以通过以下方式更改调用来实现。
`bubbleSortWeather(weather,(w1,w2)=>(w1.precip > w2.precip))`

唯一更改的是比较运算符的方向。如你所见，这个使用函数而非硬编码比较运算符的抽象版本要灵活得多。

在看到我们在排序中使用这种方法所能获得的好处后，能够以同样的方式启用搜索将是很好的。如果你开始用相同的比较运算符编写搜索代码，你会发现有一个重大问题：搜索不仅仅需要小于或大于。搜索要求我们能够判断两个事物是否相等。处理此问题的标准方法是使用一个返回 Int 而不是 Boolean 的函数。该 Int 为负、零或正，分别表示小于、等于或大于。使搜索略有不同的另一个变化是，该函数只接受一个 Weather 对象，因为我们只想知道我们要查找的东西相对于我们正在搜索的值的位置。

Translating all of this into code gives the following.

```
def binarySearchWeather(a:Array[Weather],comp:(Weather)=>Int):Int = {
    var start=0
    var end=a.length
    var mid=(end+start)/2
    var c=0
    while(end>start && {c=comp(a(mid)); c!=0}) {
        if(c<0) {
            end=mid
        } else {
            start=mid+1
        }
        mid=(end+start)/2
    }
    if(end <= start) -1 else mid
}
```

该函数名为 comp，它接受一个 Weather 并返回一个 Int。为了防止代码调用 comp 的次数超过必要次数，我们引入一个名为 c 的变量来存储最近一次比较的结果。我们在代码块条件中对其进行赋值。循环检查以确保它不为零。if 检查它是否为负。在计算出新的 mid 后，我们也会进行一次新的比较。

现在的问题是，我们如何使用这个搜索来查找数组中的不同元素。

The first example we will give is one that duplicates the search we had above searching for a specific year and month.

```
binarySearchWeather(data, w => {
    if(w.year>1896) -1
    else if(w.year<1896) 1
    else if(w.month>2) -1
    else if(w.month<2) 1
    else 0
})
```

在这种情况下，我们正在搜索 1896 年 2 月。这个版本使用一系列 if 表达式来确定元素 w 是在该时间之前还是之后。通过一点数学，我们可以利用每年有 12 个月这一事实来创建一个更短的版本。

```
binarySearchWeather(data, w => (1996*12*2)-(w.year*12+w.month))
```

基于日期搜索数据变得更加复杂，因为它取决于两个值。如果我们使用灵活的排序按降水量重新排序数组，我们可以使用以下代码来搜索降雨量为 1.43 英寸的月份。

```
binarySearchWeather(data, w => {
    val diff = 1.43-w.precip
    if(diff > 1e-8) 1
    else if(diff < -1e-8) -1
    else 0
})
```

这里的逻辑可能难以编写。幸运的是，返回负数、零或正数的行为是常见且标准的。Scala 库包含使用内置数值类型执行此操作的代码。因此，代码可以更简单地表达如下。

```
binarySearchWeather(data, 1.43 compare _.precip)
```

compare 调用实际上是我们可以在 Double 上调用的方法。由于句点对数字有其他含义，这导致我们为该方法使用运算符表示法，而不是更标准的带点和括号的表示法。

## 桶排序/基数排序（进阶）

本章前面讨论的排序只需要能够比较元素。有些情况下，你对值有更多信息，可以利用这些信息更高效地对它们进行排序。此类非通用排序的示例包括桶排序和基数排序。两者都利用关于正在排序的数据的知识将其分组。

要理解这是如何工作的，请考虑这样一种情况：你被给了大量文件夹需要按名称排序，而你身处一个大房间。许多人会先浏览整叠文件夹，将其分成不同的堆。这些堆对应字母表的不同部分。如果原始堆非常大且你有一个非常大的房间，你可能会为每个起始字母制作一堆。你可以继续以这种方式分解，再次针对每一堆，或者在堆变小后切换到其他方法。这种通用方法称为桶排序，这些堆称为桶。桶排序实际上是将排序问题分解为更小、更易管理的部分的一种通用方法。

基数排序使用类似的方法，但它是专门用于排序整数值的算法。它一次按一位数组织值。以一种反直觉的方式，它从最低有效位开始。之所以有效，是因为每次遍历都保留了元素的顺序。因此，如果在一次遍历中 A 的数字低于 B，而下一次遍历将它们放入同一个桶，那么 A 将在该桶中排在 B 之前。

按照惯例，我们将使用十进制数字以及十的幂的除法和取模运算来实现基数排序。以下代码是一个相当高效的实现，它使用 Array[List[Int]] 作为桶来对 Array[Int] 进行排序。请注意，将项目移动到桶中不是原地操作。分桶后，值会被复制回数组，但它至少需要原地排序两倍的内存。

```
def radixSort(a: Array[Int]) {
 var max = a.max max a.min.abs
 var powerOf10 = 1
 while(max > 0) {
 val byDigit = Array.fill(19)(List[Int]())
 for(num <- a) {
 val digit = num/powerOf10%10+9
 byDigit(digit) = num
 }
 var i = 0
 for(bin <- byDigit; num <- bin.reverse) {
```

