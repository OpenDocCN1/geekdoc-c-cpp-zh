

```c
printf("Which choice would you like?\n");
printf("1. Print a normal right triangle, left justified.\n");
printf("2. Print a right triangle, backwards.\n");
printf("3. Print a pyramid.\n");
printf("4. Print a parallelogram.\n");
printf("5. Quit.\n");
```

```c
// Loop until a valid answer is entered.
while (1) {
    scanf(" %d", &choice);

    if (choice < TRI || choice > QUIT)
        printf("Sorry, that is not a valid choice, try again.\n");
    else
        break;
}

return choice;
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: c will be printed n times.
void printChars(char c, int n) {
    int i;

    for (i=0; i<n; i++)
        printf("%c", c);
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A triangle design will be printed
// with the character c on n rows.
void printTriangle(char c, int n) {
    int i;

    for (i=1; i<=n; i++) {
        printChars(c, i);
        printf("\n");
    }
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
// printed with the character c on n rows.
void printBackwardTriangle(char c, int n) {
    int i;
    for (i=n; i>0; i--) {
        printChars(c, i);
        printf("\n");
    }
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
//                  printed with the character c on n rows.
void printSidePyramid(char c, int n) {
    printTriangle(c, n);
    printBackwardTriangle(c, n-1);
}
```

```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A parallelogram with the desired height
//                  and width is printed with the char c.
void printParallelogram(char c, int height, int width) {
    int i;
    for (i=0; i<height; i++) {
        printChars(' ', i);
        printChars(c, width);
        printf("\n");
    }
}
```

关于 main 的几点说明：

- 1) scanf 控制字符串中 ch 前的空格是必要的。它确保在读取下一个字符时跳过空白字符。
- 2) 由于平行四边形所需的信息与其他三种图形不同，main 中的 if 语句负责处理读取用户输入的两组不同指令。由于设计字符始终被读取，因此它仅位于 if 语句外出现一次。这里的关键思想是使用 if 语句仅区分各种情况中真正不同的工作。

## 图形程序跟踪

让我们最终跟踪一下这个程序，用户使用 '#' 字符打印一个大小为 5 的侧向金字塔。

main 启动后，当我们处于 menu 函数调用过程中，且用户刚刚输入菜单选择 3 时，内存图如下：

```
main             menu
ch [ ]           choice [3]
n [ ]
ans [ ]  height [ ]
     width [ ]
```

不久之后，menu 将 3 返回给 main，main 将此值存储在 ans 中。然后，用户输入 '#' 字符。接着，if 语句触发，用户被要求输入侧向金字塔的大小。输入 5 后，内存图如下：

```
main
ch [#] n [5]
ans [3] height [ ]
     width [ ]
```

接下来，main 将触发对 printSidePyramid 函数的调用。以下是将相应实际参数值复制到对应形式参数后的内存图：

```
main                      printSidePyramid
ch [#] n [5]              c [#]
ans [3] height [ ]        n [5]
     width [ ]
```

printSidePyramid 函数做的第一件事就是调用 printTriangle 函数。以下是将实际参数值复制到 printTriangle 的形式参数后的内存图：

```
main                      printSidePyramid
ch [#] n [5]              c [#]
ans [3] height [ ]        n [5]
     width [ ]
```

```
printTriangle
c [#]
n [5]
```

之后，在 printTriangle 中声明变量 i 并调用 printChars。以下是将 printChars 的实际参数值复制到对应形式参数，且 printChars 中的 i 被设置为 0 后的内存图：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle           printChars
c #    i 1             c #    i 0
n 5                     n 1
```

此时，printChars 在终止前将打印出一个 "#" 字符。然后 printTriangle 将打印出一个换行符并将 i 改为 2。当前屏幕输出为：

#

我们的内存图如下：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle
c #    i 2
n 5
```

这次，我们再次调用 printChars，内存图如下：

```
main                    printSidePyramid
ch #    n 5             c #
ans 3   height          n 5
          width

printTriangle           printChars
c #    i 2             c #    i 0
n 5                     n 2
```

当 printChars 此次运行完成时，它将打印出 2 个 '#' 字符。随后是一个换行符，因此现在的输出为：

```
#
##
###
```

从这一点开始，你应该能看到，每次调用 printChars 时，都会传入不同的信息，输出会累积到屏幕上。main、printSidePyramid、printTriangle 和 printChars 每个函数都有自己的变量，在任一时刻只有一个函数处于活动状态。当函数结束时，其内存会消失。

当 printTriangle 结束时，输出如下：

```
#
##
###
####
#####
######
```

在 printTriangle 结束之前，内存状态如下：

| main | printSidePyramid |
|---|---|
| ch # | c # |
| n 5 | n 5 |
| ans 3 | |
| height | |
| width | |

| printTriangle |
|---|
| c # | i 6 |
| n 5 | |

此时，for 循环停止执行，函数终止，将控制权返回给 printSidePyramid：

| main | printSidePyramid |
|---|---|
| ch # | c # |
| n 5 | n 5 |
| ans 3 | |
| height | |
| width | |

从此处，printBackwardTriangle 函数从 printSidePyramid 被调用，实际参数为 '#' 和 4（因为 n 是 5）：

```
main
ch #   n 5
ans 3  height
       width
printSidePyramid
c #
n 5
printTriangle
c #
n 4
```

仔细遵循 printBackwardTriangle 函数的步骤可知，它将调用 printChars 四次，分别打印四个 '#' 字符、三个、两个和一个，从而生成最终输出：

```
#
##
###
####
#####
######
#######
########
#########
##########
###########
############
#############
##############
###############
################
#################
##################
###################
####################
```

通常编写函数时，我们无需考虑如此详细的内部细节。但是，具备理解多函数程序中每一步发生情况的能力很重要。一旦你熟悉函数，就会学会将它们视为解决问题的黑盒。如果需要解决某个问题，你会制定一个规范，并在函数的范围内解决该一般性问题。然后，每当需要完成该任务时，只需用适当的实际参数调用该函数即可。

## 13.8 练习程序

这些问题的示例解答将于 2013 年初在以下网站提供：

http://www.cs.ucf.edu/~dmarino/ucf/transparency/cop3223/book/

以下每个问题都要求你编写一个函数。为了测试你的函数，你还必须编写一个调用该函数的 main 函数

