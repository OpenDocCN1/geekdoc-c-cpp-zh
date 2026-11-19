

```c
int number = strtoul(argv[1], NULL, 10);
int *arr;
arr = malloc(sizeof(int) * number);
if (arr == NULL) { return EXIT_FAILURE; }
int ind;
for (ind = 0; ind < number; ind++)
{ scanf("%d", &arr[ind]); } // read from keyboard, or a file by <
mysort(arr, number);
for (ind = 0; ind < number; ind++)
{ printf("%d\n", arr[ind]); }
free(arr);
return EXIT_SUCCESS;
}
```

这个程序使用选择排序。它从数组元素中选择最小值，然后将其放在数组的开头。接着，它选择第二小的值，并将其作为数组的第二个元素。此过程持续到到达数组末尾。

```c
// CH08:sort/mysort.c
#include <stdio.h>
#include <stdlib.h>
void swap(int *a, int *b)
{
// printf("swap called, %d %d\n", *a, *b);
int t = *a;
*a = *b;
*b = t;
}
void mysort(int *arr, int len) // use selection sort algorithm
{
// In each iteration, find the smallest value and put it at the
// beginning of the unsorted array
int ind1;
int ind2;
for (ind1 = 0; ind1 < len; ind1++)
{
int minind = ind1;
for (ind2 = ind1 + 1; ind2 < len; ind2++)
{
if (arr[minind] > arr[ind2])
{
minind = ind2; // index of the smallest value
}
}
if (minind != ind1)
{
// move the smallest value to the correct location
swap(&arr[ind1], &arr[minind]);
}
}
}
```

在 mysort 中，ind1 是每次迭代的计数器。当 ind1 为零时，最小元素被移动到数组的开头。当 ind1 为一时，第二小的元素被移动到数组的第二个位置。ind1 的值将数组分为两部分：ind1 之前的部分已排序，ind1 之后的部分未排序。要对第二部分进行排序，我们在这部分中选择最小值，并将其移动到第二部分的开头。随着 ind1 增加，第二部分会缩小。

第 18 行将 minind 初始化为 ind1。这存储了迄今在数组第二部分中看到的最小元素的索引。然后，第 19 到 25 行查找数组第二部分中最小元素的索引。第 26 到 30 行将最小值移动到数组中的正确位置。这是通过将最小值从当前位置交换到正确位置来实现的。比较次数（第 21 行）取决于元素的数量，与元素的实际值无关。该程序使用第 4.5 节中描述的相同 swap 函数。

swap 函数被标记为 static。静态函数只能由同一文件中的函数调用。静态函数在该文件外不可见。考虑以下示例：输入值为 1694、8137、609、7118、5614 和 8848。最小值是第三个元素（索引为 2）。ind1 的第一次迭代交换了第一个（索引为 0）和第三个元素，现在数组的元素为 609、8137、1694、7118、5614 和 8848。下表显示了每次迭代中调用 swap 之前数组的元素：

| ind1 | minind | 已排序 | 未排序 |
| :--- | :--- | :--- | :--- |
| 0 | 2 | | 1694 8137 609 7118 5614 8848 |
| 1 | 2 | 609 | 8137 1694 7118 5614 8848 |
| 2 | 4 | 609 1694 | 8137 7118 5614 8848 |
| 3 | 3 | 609 1694 5614 | 7118 8137 8848 |
| 4 | 4 | 609 1694 5614 7118 | 8137 8848 |
| 5 | 5 | 609 1694 5614 7118 8137 | 8848 |

这是排序后的数组：609 1694 5614 7118 8137 8848。

## 8.1.3 Makefile

该 Makefile 有一个用于测试的部分。它针对四个测试用例运行程序，并将输出与预期结果进行比较。

```makefile
# CH08:sort/Makefile
# build and test mysort program
GCC = gcc
CFLAGS = -g -Wall -Wshadow
VALGRIND = valgrind --tool=memcheck --leak-check=full
VALGRIND += --verbose --log-file=valog
OBJS = mysort.o main.o
HDRS = mysort.h
test: inputgen mysort
    ./mysort 16 < input16 > output16
    diff output16 expected16
inputgen:
    shuf -i 1-1000 -n 16 > input16
    sort -n input16 > expected16
mysort: $(OBJS) $(HDRS)
    $(GCC) $(CFLAGS) $(OBJS) -o $@
.c.o:
	$(GCC) $(CFLAGS) -c $*.c

memory: inputgen mysort
	$(VALGRIND) ./mysort 16 < input16 > output16
	grep "ERROR" valog

clean:
	/bin/rm -f mysort *.o *~ output16 input16 expected16 valog
```

该 Makefile 有几个部分：test、inputgen、mysort 和 clean。第 5.2.1 节已经解释了 clean 的用途。test 部分是文件中的第一个目标。因此，

```
$ make
```

等同于输入

```
$ make test
```

在执行操作之前，test 需要 inputgen 和 mysort。inputgen 部分使用 shuf 生成一个包含 1 到 1000 之间 16 个数字的文件。这是测试用例的输入。这些数字使用 sort -n 排序，结果即为预期输出。mysort 部分构建可执行文件。在 inputgen 和 mysort 部分完成后，test 部分执行程序并将结果与预期输出进行比较。这是终端的结果：

```
shuf -i 1-1000 -n 16 > input16
sort -n input16 > expected16
gcc -g -Wall -Wshadow -c mysort.c
gcc -g -Wall -Wshadow -c main.c
gcc -g -Wall -Wshadow mysort.o main.o -o mysort
./mysort 16 < input16 > output16
diff output16 expected16
```

程序的输出是正确的（与 expected16 中存储的内容匹配）；因此 diff 命令没有显示任何内容。

## 8.1.4 使用 valgrind 检测内存泄漏

如果程序调用 malloc 而不调用 free，则程序会泄漏内存。我们可以使用 valgrind 来检测内存泄漏。该 Makefile 有一个名为 memory 的部分，用于检查内存泄漏：如果我们删除：

```
free(arr);
```

在 main 末尾附近，那么程序会泄漏内存。valgrind 生成的日志文件会显示类似如下内容：

```
ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 2 from 2)
```

在底部。如果我们在日志文件中向上查看，会看到类似如下内容：

```
==4645== 64 bytes in 1 blocks are definitely lost in loss record 1 of 1
==4645==    by 0x1092EE: main (main.c:11)
==4645==
==4645==
==4645== LEAK SUMMARY:
==4645==    definitely lost: 64 bytes in 1 blocks
```

该程序泄漏了 64 字节的内存，且该内存在 main.c 的第 11 行分配。为什么程序会泄漏 64 字节？程序通过调用 malloc 为 16 个整数分配空间。每个整数占用 4 字节，因此程序泄漏了 64 字节。（即，sizeof(int) × 16 = 64。）如果我们把 free 语句放回去，valgrind 报告

```
All heap blocks were freed -- no leaks are possible
ERROR SUMMARY: 0 errors from 0 contexts
```

编写使用 malloc 和 free 的程序时，我们应始终检查 valgrind 的报告。请记住，如果 valgrind 报告问题，则程序有问题。如果 valgrind 未报告问题，程序可能仍有问题，但 valgrind 未能检测到，因为测试用例可能未触发这些问题。

## 8.1.5 使用 gcc -fsanitize 检测内存泄漏

接下来，考虑这个有内存泄漏的程序：

```c
// CH08:sort/memoryleak.c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[])
{
char *ptr;
ptr = malloc(sizeof(char) * 100);
if (ptr == NULL)
{
return EXIT_FAILURE;
}
// free (ptr); // leak memory
return EXIT_SUCCESS;
}
```

使用此 gcc 命令创建可执行文件：

```
$ gcc -g -fsanitize=address -static-libasan memoryleak.c
```

运行此程序会产生以下消息：

```
Direct leak of 100 byte(s) in 1 object(s) allocated from:
#1 0x56410937c67a in main memoryleak.c:7
SUMMARY: AddressSanitizer: 100 byte(s) leaked in 1 allocation(s).
```

它显示第 7 行分配了 100 字节的内存且未释放。如果在 return EXIT_SUCCESS; 之前添加 free(ptr);，则没有错误消息。

## 8.2 使用 qsort 进行排序

前一个问题要求你编写一个对整数数组进行排序的程序。该程序使用 `selection sort`。尽管它易于理解和实现，但对于大型数组效率低下。效率低下的原因是该算法没有使用整数的 `transitivity`。什么是 transitivity？考虑三个整数 `x`、`y` 和 `z`。如果 `x > y` 且 `y > z`，则 `x > z`。C 提供了一个名为 `qsort` 的函数，它使用 `quick sort` 算法。对于大型数组，它比选择排序快得多，因为 `qsort` 使用 transitivity 来减少比较次数。

## 8.2.1 qsort

qsort 函数由 C 提供，需要四个参数：

```
void qsort(void * base, size_t nmemb, size_t size,
int (* compar)(const void *, const void *));
```

四个参数如下

- `base`: 数组第一个元素的地址。如果我们想对名为 `arr` 的数组进行排序，这应该是 `&arr[0]`。`qsort` 函数可以接受任何类型的数组。类型 `void *` 表示该参数是一个指针（其值是内存地址）。
- `nmemb`: 数组中的元素个数。
- `size`: 每个元素的大小（以字节为单位）。`qsort` 正是通过这种方式处理不同数据类型的。
- `compar`: 告诉 `qsort` 如何比较数组中两个元素的函数。

在四个参数中，最后一个引入了一个新概念：将函数作为参数传递给另一个函数。让我们逐步理解这个参数。首先，`int (* compar)(const void *, const void *)` 表示该参数是一个函数名。之所以是函数，是因为 `(* compar)` 周围有括号。为什么有星号？因为函数名是指向函数的指针。其次，`(* compar)` 前面的 `int` 表示该函数必须返回一个整数。

qsort 的规范说明：“比较函数必须返回一个整数，如果第一个参数分别被视为小于、等于或大于第二个参数，则该整数分别小于、等于或大于零。”如果两个成员比较相等，它们在排序后的数组中的顺序是未定义的。”这里的“未定义”是什么意思？考虑一个包含两个相同值元素的数组。如果 `compar` 返回 0，则 `qsort` 可能会交换这两个元素，也可能不会。考虑这样一种情况：程序对学生记录进行排序。数组中的每个元素都是一条学生记录。这些学生记录可以按姓氏排序。如果比较函数比较姓氏，`qsort` 不保证名字的顺序。例如，假设两名学生的名字是“Amy Smith”和“Bob Smith”。比较函数在比较这两个名字时返回零，因为它们的姓氏相同。这两个名字会相邻出现，因为它们的姓氏相同。无法保证“Amy Smith”出现在“Bob Smith”之前还是之后。

比较函数接受两个输入参数。每个参数存储一个地址。同样，void * 表示地址可以是任何类型。第 6.2.1 节解释了 const 的含义：该函数可以读取值，但不能更改地址处存储的值。

