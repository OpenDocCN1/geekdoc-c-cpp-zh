

下一组程序语句将列表的三个元素链接在一起，并将 n3 的 next 成员设置为空指针，以标记列表的末尾。

然后设置一个 while 循环来遍历列表的每个元素。只要 list_pointer 的值不等于空指针，就会执行此循环。while 循环内的 printf() 调用显示 list_pointer 当前指向的条目的 value 成员。

printf() 调用后面的语句，

点击此处查看代码图片

```
list_pointer = list_pointer->next;
```

其作用是获取 list_pointer 所指向结构的 next 成员中的指针，并将其赋值给 list_pointer。因此，第一次循环时，此语句获取 n1.next 中包含的指针（记住，list_pointer 最初被设置为指向 n1），并将其赋值给 list_pointer。由于该值不为空——它是指向条目结构 n2 的指针——因此 while 循环重复。

第二次循环时，while 循环显示 n2.value，其值为 200。然后将 n2 的 next 成员复制到 list_pointer，因为你将此值设置为指向 n3，所以在第二次循环结束时，list_pointer 指向 n3。

当 while 循环第三次执行时，printf 调用显示 n3.value 中包含的值 300。此时，list_pointer->next（实际上是 n3.next）被复制到 list_pointer，因为你将此成员设置为空指针，因此 while 循环在执行三次后终止。

如果有必要，请用铅笔和纸跟踪刚才讨论的 while 循环的操作，以记录各个变量的值。理解此循环的操作是理解 C 语言中指针操作的关键。顺便说一句，应该指出，只要列表末尾由空指针标记，此相同的 while 循环可用于遍历任何大小列表的元素。

在程序中处理实际链表时，通常不会像本节程序示例中那样将显式定义的列表条目链接在一起。你在这里这样做只是为了说明处理链表的机制。在实际操作中，你通常会要求系统为每个新列表条目分配内存，并在程序执行期间将其链接到列表中。这是通过一种称为动态内存分配的机制完成的，并在第 16 章中介绍。

## const 关键字和指针

你已经看到，可以将变量或数组声明为 const，以提醒编译器和读者，变量或数组的内容不会被程序更改。对于指针，需要考虑两点：指针本身是否会更改，以及指针所指向的值是否会更改。请思考一下。假设有以下声明：

```
char c = 'X';
char *charPtr = &c;
```

指针变量 `charPtr` 被设置为指向变量 `c`。如果指针变量始终指向 `c`，则可以按如下方式将其声明为 `const` 指针：

```
char * const charPtr = &c;
```

（读作“charPtr 是指向字符的常量指针”。）因此，像这样的语句：

点击此处查看代码图片

```
charPtr = &d; // not valid
```

会导致 GNU C 编译器给出类似这样的消息：2

2. 你的编译器可能会给出不同的警告消息，或者根本不给出任何消息。

点击此处查看代码图片

```
foo.c:10: warning: assignment of read-only variable
'charPtr'
```

现在，如果 `charPtr` 所指向的位置不会通过指针变量 `charPtr` 更改，可以按如下声明来标注：

```
const char *charPtr = &c;
```

（读作“charPtr 指向一个常量字符。”）当然，这并不意味着变量 `c`（即 `charPtr` 所指向的变量）不能更改该值。但是，这意味着后续语句不会更改它，例如：

点击此处查看代码图片

```
*charPtr = 'Y'; // not valid
```

这会导致 GNU C 编译器发出类似这样的消息：

点击此处查看代码图片

```
foo.c:11: warning: assignment of read-only location
```

在指针变量及其指向的位置都不会通过指针更改的情况下，可以使用以下声明：

点击此处查看代码图片

```
const char * const charPtr = &c;
```

第一个 const 表示指针引用的位置的内容不会更改。第二个 const 表示指针本身不会更改。诚然，这看起来有点令人困惑，但在文本的这一点上值得注意。³

3. const 关键字并非在每个可以使用它的程序示例中都使用；仅在选定的示例中使用。在你熟悉阅读此前所示的表达式之前，这可能会使理解示例更加困难。

## 指针和函数

指针和函数配合得很好。也就是说，你可以以通常的方式将指针作为参数传递给函数，也可以让函数将指针作为结果返回。

之前提到的第一种情况，即传递指针参数，足够简单：指针只是以通常的方式包含在函数的参数列表中。因此，要将前一个程序中的指针 list_pointer 传递给名为 print_list() 的函数，可以写

```
print_list (list_pointer);
```

在 print_list() 例程中，形式参数必须声明为指向适当类型的指针：

![](img/53cbcce157d8fbfeb3d05bfec667ca97_299_0.png)

```
void print_list (struct entry *pointer)
{
    ...
}
```

然后可以像使用普通指针变量一样使用该形式参数指针。处理作为参数发送到函数的指针时，值得记住的一件事是：调用函数时，指针的值会被复制到形式参数中。因此，函数对形式参数所做的任何更改都不会影响传递给函数的指针。但这里有个诀窍：虽然函数不能更改指针，但指针引用的数据元素可以更改！程序 10.8 有助于澄清这一点。

### 程序 10.8 使用指针和函数

![](img/53cbcce157d8fbfeb3d05bfec667ca97_299_1.png)

// Program to illustrate using pointers and functions

```
#include <stdio.h>

void test (int *int_pointer)
{
    *int_pointer = 100;
}

int main (void)
{
    void test (int *int_pointer);
    int i = 50, *p = &i;

    printf ("Before the call to test i = %i\n", i);

    test (p);
    printf ("After the call to test i = %i\n", i);

    return 0;
}
```

### 程序 10.8 输出

点击此处查看代码图片

```
Before the call to test i = 50
After the call to test i = 100
```

函数 test() 被定义为接受指向整数的指针作为其参数。在函数内部，执行一条语句将 int_pointer 所指向的整数设置为值 100。

main() 例程定义了一个初始值为 50 的整数变量 i 和一个名为 p 的指向整数的指针，该指针设置为指向 i。然后程序显示 i 的值并调用 test() 函数，将指针 p 作为参数传递。正如你从程序输出的第二行可以看到的那样，test() 函数确实将 i 的值更改为 100。

现在考虑程序 10.9。

### 程序 10.9 使用指针交换值

点击此处查看代码图片

// More on pointers and functions

#include <stdio.h>

void exchange (int * const pint1, int * const pint2)
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (void)
{
    void exchange (int * const pint1, int * const pint2);
    int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

    printf ("i1 = %i, i2 = %i\n", i1, i2);

    exchange (p1, p2);
    printf ("i1 = %i, i2 = %i\n", i1, i2);

    exchange (&i1, &i2);
    printf ("i1 = %i, i2 = %i\n", i1, i2);

    return 0;
}
```

### 程序 10.9 输出

[点击此处查看代码图片](#)

```
i1 = -5, i2 = 66
i1 = 66, i2 = -5
i1 = -5, i2 = 66
```

`exchange()` 函数的目的是交换其两个参数所指向的两个整数值。函数头

[点击此处查看代码图片](#)

```
void exchange (int * const pint1, int * const pint2)
```

说明 `exchange()` 函数接受两个整数指针作为参数，并且指针不会被函数更改（使用关键字 `const`）。

局部整数变量 `temp` 用于在交换过程中保存一个整数值。其值设置为等于 `pint1` 所指向的整数。然后将 `pint2` 所指向的整数复制到 `pint1` 所指向的整数，并将 `temp` 的值存储在 `pint2` 所指向的整数中，从而完成交换。

`main()` 例程定义了值为 -5 和 66 的整数 `i1` 和 `i2`，

