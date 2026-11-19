

这会导致 A10000 处的堆内存发生变化，如表 7.1(b) 所示。

```
arr2[2] = 74;
```

这会更改 A10000 处的堆内存，如表 7.1(c) 所示。程序执行这一行时会发生以下情况：

- 1. 将 arr2 的值作为地址。在此示例中，该值为 A10000。
- 2. 索引为 2，因此 sizeof(int) x 2 = 4 x 2 = 8 被加到 A10000，新地址为 A10008。
- 3. 这位于赋值语句的左侧，该地址处的值被更改为 74。

以下示例创建一个长度由 argc 决定的数组。程序使用 strtol 将命令行参数（argv 的元素）转换为整数。这是必要的，因为 argv 的每个元素都是字符串。然后，程序将整数的值相加并打印总和。

```
// CH07:malloc.c
// create an array whose size is specified at run time. The array's
// elements are the command line arguments. The program adds the
// elements and prints the sum.
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char * argv[])
{
    int * arr2;
    int iter;
    int sum = 0;
    if (argc < 2)
    {
        printf("Need to provide some integers.\n");
        return EXIT_FAILURE;
    }
    arr2 = malloc(argc * sizeof(int));
    if (arr2 == NULL)
    {
        printf("malloc fails.\n");
        return EXIT_FAILURE;
    }
    // iter starts at 1 because argv[0] is the program's name
    for (iter = 1; iter < argc; iter ++)
    {
        arr2[iter] = (int) strtol(argv[iter], NULL, 10); }
    printf("The sum of ");
    for (iter = 1; iter < argc; iter ++)
    {
        printf("%d ", arr2[iter]);
        sum += arr2[iter];
    }
    printf("is %d\n", sum);
    free (arr2);
    return EXIT_SUCCESS;
}
```

程序使用 strtol 将字符串转换为整数。一些书籍建议使用 atoi，但 strtol 更受青睐，原因有二：(i) strtol 更通用，因为它不限于十进制基数。例如，strtol 可用于转换二进制数或十六进制（基数 16）数。(ii) 更重要的是，strtol 允许调用程序检查转换是否失败。当字符串不包含数字时，转换失败。相比之下，atoi 不提供有关转换是否失败的任何信息。使用 gcc 将程序转换为名为 malloc 的可执行文件：

```
$ gcc -Wall -Wshadow malloc.c -o malloc
```

以下显示运行此程序的示例。如果参数不是整数（第二示例中的 "hello" 和 "C"），则该参数的值为零。

```
$ ./malloc 5 8 -11 4 3 27
The sum of 5 8 -11 4 3 27 is 36.
$ ./malloc 7 9 hello 1 6 C 2 4 8
The sum of 7 9 0 1 6 0 2 4 8 is 37.
$ ./malloc 7 9 123hello 1 6 C 2 4 8
The sum of 7 9 123 1 6 0 2 4 8 is 160.
```

在第二个示例中，"hello" 和 "C" 不是有效数字。因此，strtol 将它们转换为零。在第三个示例中，"123hello" 被转换为 123。

## 7.3 返回堆地址的函数

函数可以返回堆内存的地址。例如，

```
1 int * f1(int n)
2 {
3   int * ptr;
4   ptr = malloc (n * sizeof(int));
5   return ptr;
6 }
7 void f2(void)
8 {
9   int * arr;
10  arr = f1(6);
11 // RL
12 arr[4] = 7;
13 free (arr);
14 }
```

让我们考虑 `f1` 返回 `ptr` 之前的调用栈：

| 符号 | 地址 | 值 | 地址 | 值 |
|---|---|---|---|---|
| n | 132 | 6 | | |
| ptr | 124 | A10000 | 10020 | ? |
| 值地址 | 116 | A100 | 10016 | ? |
| 返回位置 | 108 | RL | 10012 | ? |
| arr | 100 | ? | 10008 | ? |
| | | | 10004 | ? |
| | | | 10000 | ? |

`f1` 返回后，地址 `A10000` 被写入 `arr` 的值。分配的堆内存仍然可用，因为程序尚未调用 `free`。第 3 行声明的栈变量 `ptr` 在 `f1` 返回时被销毁，因为 `ptr` 在栈上。但是，分配的堆内存在被释放之前仍然可用。这是栈内存和堆内存之间的根本区别。堆内存更灵活。语句，

```
arr[4] = 7;
```

更改数组中的一个元素。现在栈和堆内存如下所示：

| 符号 | 地址 | 值 | 地址 | 值 |
|---|---|---|---|---|
| arr | 100 | A10000 | 10020 | ? |
| | | | 10016 | 7 |
| | | | 10012 | ? |
| | | | 10008 | ? |
| | | | 10004 | ? |
| | | | 10000 | ? |

在 `f2` 结束之前，它必须调用 `free`。否则，程序会泄漏内存。此示例显示，由 `malloc` 分配的内存可以在函数之间传递。我们已将 `A10000` 用作 `malloc` 返回的内存地址。在真实计算机中，地址每次程序运行时都可能改变，且该地址可能是一个非常大的数字。

请注意本程序与第 40 页程序之间的区别。第 40 页的程序旨在返回调用栈上变量的地址。本程序返回堆内存中的地址。

## 7.4 C 中的二维数组

我们已经见过二维数组了。在第 6.3 节中，`argv` 是一个字符串数组。每个字符串是一个字符数组。因此，`argv` 是一个二维数组。字符串的大小可能不同。每个字符串中的字符是连续存储的，字符串指针也是连续存储的。C 程序可以以以下方式创建固定大小的二维数组：

```
int arr2d[8][3]; // an array with 8 rows and 3 columns
arr2d[0][2] = 4; // assign 4 to the 3rd column of the 1st row
arr2d[3][1] = 6; // assign 6 to the 2nd column of the 4th row
```

二维数组类似于矩阵。元素按行和列组织。在此示例中，第一个维度有八行，索引在零到七之间（包含两端）。第二个维度有三列，索引在零到二之间。如前所述，数组中的元素占据连续内存。因此，arr2d[0][1] 和 arr2d[0][2] 在内存中相邻。

创建一个大小仅在运行时才知道的二维数组更复杂。要创建此数组，我们将一次分配一个维度的内存。首先，想象一个名为 one_d_array 的新类型。二维数组将是这种新类型 one_d_array 的数组。要创建此二维数组，使用 malloc：

```
one_d_array * arr2d;
arr2d = malloc(numrow * sizeof(one_d_array));
```

![](img/53ef1200f60fbd6d474acc5e9724d107_115_0.png)

这分配了图 7.1 所示的第一个维度：arr2d[0]、arr2d[1] 等。这为 arr2d[1] 分配空间，每个元素都是一个指针。目前还没有为整数分配空间。有必要分配可存储整数的第二个维度（列）的内存。每一行都是一个数组；因此，每个元素 arr2d[1] 是指向整数的指针，即 int *。接下来，让我们检查类型 one_d_array。如果每个元素（例如 arr2d[0]）的类型是 int *，那么 one_d_array 的类型是什么？它是 int *。我们可以用 int * 替换 one_d_array，arr2d 的类型是 int **。这是分配第一个维度内存的方法：

```
int * arr2d;
arr2d = malloc(numrow * sizeof(int *));
```

请注意 sizeof 内的 int *。分配第一个维度后，我们可以为每一行分配内存：

```
for (row = 0; row < NUMROW; row ++)
{
 arr2d[row] = malloc(NUMCOLUMN * sizeof( int)); }
// no * inside sizeof()
```

请注意 sizeof 内的 int。程序稍后必须释放这些数组。调用 free 必须遵循 malloc 的逆序。

```
for (row = 0; row < NUMROW; row ++)
{ free(arr2d[row]); }
free(arr2d); // must be after free(arr2d[row])
```

如果在释放各个行之前释放了 arr2d，那么尝试释放行将是一个错误。因此，malloc 和 free 始终是逆序：先分配的内存后释放。这是使用二维数组的示例：

```
// CH07:twodarray.c
// purpose: show how to create a two-dimensional array. The size of
// the array is 8 rows x 3 columns
#include <stdio.h>
#include <stdlib.h>
#define NUMROW 8
#define NUMCOLUMN 3
int main(int argc, char * argv[])
{
	int ** arr2d;
	int row;
	// step 1: create an array of integer pointers
	arr2d = malloc(NUMROW * sizeof (int *));
	for (row = 0; row < NUMROW; row ++) {
		// step 2: for each row, create an integer array
		arr2d[row] = malloc(NUMCOLUMN * sizeof (int));
	}
	// now, the two-dimensional array can be used
	arr2d[4][1] = 6; // first index can be 0 to 7 (inclusive)
	arr2d[6][0] = 19; // second index can be 0 to 2 (inclusive)
	// memory must be released in the reverse order of malloc
	for (row = 0; row < NUMROW; row ++) {
		free (arr2d[row]); // release the memory for each row
	}
	free (arr2d); // release the array of integer pointers
	return EXIT_SUCCESS;
}
```

创建二维数组后，元素可以作为整数使用（如第 20 行和第 21 行所示）。程序结束前，必须按分配的逆序释放已分配的内存。

在上述示例中，值得注意的是，每行的已分配数据不保证连续分配。也就是说，每行的 malloc() 不保证在内存中相邻。事实上，两个 malloc() 调用返回的地址不保证按内存地址以任何可预测的方式排序。

在许多应用程序中，理想情况下应连续分配底层数组数据，这也可以提高缓存性能。也就是说，二维数组的所有数据都作为维度为 NUMROW * NUMCOLUMN 的一维数组分配。然后，我们初始化每一行以指向一维数组中的相应偏移量。这些偏移量确保每一行从上一行结束的内存地址开始。以下显示如何对前一个示例进行轻微修改，以便它可以容纳按行主序组织的连续数据：

