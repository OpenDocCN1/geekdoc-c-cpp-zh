

在第 2 行，$mood 被设置为 "sad"。在第 3 行，$mood 被测试是否等于字符串 "happy"。由于此测试返回 false，因此返回三个表达式中的第三个表达式的结果。

将这些行放入名为 testtern.php 的文本文件中，并将此文件放在 Web 服务器的文档根目录中。当您通过 Web 浏览器访问此脚本时，它会产生以下输出：I am in a sad mood.

三元运算符可能难以阅读，但如果您只处理两个替代方案并希望编写紧凑代码，则它很有用。

## 实现循环

到目前为止，您已了解脚本关于要执行什么代码所能做出的决策。脚本还可以决定执行代码块多少次。循环语句专门设计用于让您执行重复性任务，因为它们会持续运行，直到达到指定条件，或者您明确选择退出循环。同样，基于之前包含 JavaScript 循环讨论的章节，这些结构对您来说应该很熟悉。

### while 语句

while 语句在结构上与基本 if 语句类似，但它具有循环功能：

```
while (expression) {
    // do something
}
```

与 if 语句不同，while 语句会一直执行，只要表达式的求值结果为 true，如果需要，会反复执行。循环中代码块的每次执行称为一次迭代。在代码块中，您通常会更改某些会影响 while 语句表达式的内容；否则，您的循环将无限期继续。例如，您可以使用变量来计算迭代次数并相应地采取行动。清单 13.28 创建了一个 while 循环，用于计算并打印 2 的倍数，最高到 24。

### 清单 13.28 while 语句

```php
<?php
$counter = 1;
while ($counter <= 12) {
    echo $counter . " times 2 is " . ($counter * 2) . "<br>";
    $counter++;
}
?>
```

此示例在第 2 行将变量 $counter 初始化为值 1。第 3 行的 while 语句测试 $counter 变量，只要 $counter 的值小于或等于 12，循环就会继续运行。在 while 语句的代码块中，$counter 的值乘以 2，并将结果打印到浏览器。在第 5 行，$counter 的值递增 1。此步骤非常重要，因为如果您不递增 $counter 变量的值，while 表达式将永远不会求值为 false，循环也永远不会结束。

将这些行放入名为 testwhile.php 的文本文件中，并将此文件放在 Web 服务器的文档根目录中。当您通过 Web 浏览器访问此脚本时，它会产生以下输出：

```
1 times 2 is 2
2 times 2 is 4
3 times 2 is 6
4 times 2 is 8
5 times 2 is 10
6 times 2 is 12
7 times 2 is 14
8 times 2 is 16
9 times 2 is 18
10 times 2 is 20
11 times 2 is 22
12 times 2 is 24
```

### do...while 语句

do...while 语句有点像颠倒过来的 while 语句。两者之间的本质区别在于，代码块在真值测试之前执行，而不是之后：

```
do {
    // code to be executed
} while (expression);
```

### 注意

do...while 语句的测试表达式应始终以分号结尾。

当您希望代码块至少执行一次（即使 while 表达式求值为 false）时，这种语句很有用。清单 13.29 创建了一个 do...while 语句。代码块至少执行一次。

### 清单 13.29 do...while 语句

```php
<?php
$num = 1;
do {
    echo "The number is: " . $num . "<br>";
    $num++;
} while (($num > 200) && ($num < 400));
?>
```

do...while 语句测试变量 $num 是否包含大于 200 且小于 400 的值。第 2 行将 $num 初始化为 1，因此此表达式返回 false。尽管如此，在求值表达式之前，代码块至少会执行一次，因此该语句会向浏览器打印一行。

将这些行放入名为 testdowhile.php 的文本文件中，并将此文件放在 Web 服务器的文档根目录中。当您通过 Web 浏览器访问此脚本时，它会产生以下输出：

The number is: 1

如果将第 2 行中 $num 的值更改为 300 然后运行脚本，循环会显示

The number is: 300

并继续打印类似行，数字递增，直到

The number is: 399

### for 语句

您想用 for 语句完成的任何事情，也可以用 while 语句完成，但 for 语句通常是实现相同效果的更便捷方法。在清单 13.28 中，您看到如何在 while 语句之外初始化变量，然后在其表达式中进行测试，并在代码块中递增。使用 for 语句，您可以在单行代码中实现同一系列事件。这允许更紧凑的代码，并使您不太可能忘记递增计数器变量，从而创建无限循环：

```
for (initialization expression; test expression; modification expression) {
    // code to be executed
}
```

### 注释

顾名思义，无限循环是指没有边界的循环。如果您的循环无限运行，您的脚本将无限期运行。这种行为会对 Web 服务器造成很大压力，并可能使网站无法使用。

`for` 语句括号内的表达式由分号分隔。通常，第一个表达式初始化计数器变量，第二个表达式是循环的测试条件，第三个表达式递增计数器。清单 13.30 显示了一个 `for` 语句，它重新创建了清单 13.28 中的示例，该示例将 12 个数字乘以 2。

### 清单 13.30 使用 for 语句

```php
<?php
for ($counter = 1; $counter <= 12; $counter++) {
    echo $counter . " times 2 is " . ($counter * 2) . "<br>";
}
?>
```

将这些行放入名为 `testfor.php` 的文本文件中，并将此文件放在 Web 服务器的文档根目录中。当您通过 Web 浏览器访问此脚本时，它会产生以下输出：

```
1 times 2 is 2
2 times 2 is 4
3 times 2 is 6
4 times 2 is 8
5 times 2 is 10
6 times 2 is 12
7 times 2 is 14
8 times 2 is 16
9 times 2 is 18
10 times 2 is 20
11 times 2 is 22
12 times 2 is 24
```

清单 13.28 和 13.30 的结果相同，但 `for` 语句使清单 13.30 中的代码更紧凑。因为 `$counter` 变量在语句开头被初始化和递增，所以循环逻辑一目了然。也就是说，如第 2 行所示，第一个表达式初始化 `$counter` 变量并赋值为 1，测试表达式验证 `$counter` 包含小于或等于 12 的值，最后一个表达式递增 `$counter` 变量。这些项目都位于单行代码中。

当脚本执行序列到达 `for` 循环时，`$counter` 变量被初始化并求值测试表达式。如果表达式求值为 `true`，则执行代码块。然后递增 `$counter` 变量并再次求值测试表达式。此过程持续进行，直到测试表达式求值为 `false`。

### 使用 break 语句跳出循环

`while` 和 `for` 语句都包含一个内置测试表达式，可用于结束循环。但是，`break` 语句使您能够根据其他测试的结果跳出循环。这可以提供防错保障。清单 13.31 创建了一个简单的 for 语句，用大数除以递增变量，并将结果打印到屏幕上。

### 清单 13.31 将 4000 除以 10 个递增数字的 for 循环

```php
<?php
for ($counter = 1; $counter <= 10; $counter++) {
    $temp = 4000 / $counter;
    echo "4000 divided by " . $counter . " is... " . $temp . "<br>";
}
?>
```

在第 2 行，此示例初始化变量 $counter 并赋值为 1。for 语句中的测试表达式验证 $counter 的值小于或等于 10。在代码块中，4000 除以 $counter，并将结果打印到浏览器。

将这些行放入名为 testfor2.php 的文本文件中，并将此文件放在 Web 服务器的文档根目录中。当您通过 Web 浏览器访问此脚本时，它会产生以下输出：

4000 divided by 1 is ... 4000
4000 divided by 2 is ... 2000
4000 divided by 3 is ... 1333.3333333333
4000 divided by 4 is ... 1000
4000 divided by 5 is ... 800
4000 divided by 6 is ... 666.6666666667
4000 divided by 7 is ... 571.428571429
4000 divided by 8 is ... 500
4000 divided by 9 is ... 444.4444444444
4000 divided by 10 is ... 400

这似乎足够简单。但是，如果您放入 $counter 中的值来自用户输入怎么办？该值可能是负数，甚至是字符串。让我们考虑第一种情况，即用户输入值为负数。将 $counter 的初始值从 1 更改为 -4 会导致在代码块第五次执行时 4000 除以 0。通常，代码中除以 0 不是个好主意，因为此类操作会产生“未定义”的结果。清单 13.32 通过在 $counter 变量的值等于 0 时跳出循环来防止这种情况发生。

### 清单 13.32 使用 break 语句

```php
<?php
$counter = -4;
for (; $counter <= 10; $counter++) {
    if ($counter == 0) {
        break;
    }
}
?>
```

