

```
return EXIT_SUCCESS;
}
```

```
x = 1 a[ 1] = 2 sum = 0 before
x = 1 a[ 1] = 2 sum = 2 after
x = 2 a[ 2] = 3 sum = 2 before
x = 2 a[ 2] = 3 sum = 5 after
x = 3 a[ 3] = 4 sum = 5 before
x = 3 a[ 3] = 4 sum = 9 after
x = 4 a[ 4] = 5 sum = 9 before
x = 4 a[ 4] = 5 sum = 14 after
x = 5 a[ 5] = 6 sum = 14 before
x = 5 a[ 5] = 6 sum = 20 after
x = 6 a[ 6] = 7 sum = 20 before
x = 6 a[ 6] = 7 sum = 27 before
x = 7 a[ 7] = 8 sum = 27 before
x = 7 a[ 7] = 8 sum = 35 after
x = 8 a[ 8] = 9 sum = 35 before
x = 8 a[ 8] = 9 sum = 44 after
x = 9 a[ 9] = 1245120 sum = 44 before
x = 9 a[ 9] = 1245120 sum = 1245164 after
The sum of the first nine integers is 1245164
```

检查上述运行时输出中数组索引的流程表明，从 1 到 9 的元素范围不正确，应当从 0 到 8。

因此，需要修改程序，使 for 循环中索引变量 x 的范围从初始值 0 到最终值 8（即小于 9 的最大整数）。修改后的程序产生了预期的答案，如下面的程序清单所示。

```
// Using an array this program adds the first nine
// positive integers and displays their sum.
#include <iostream>
#include <cstdlib>
using namespace std;
int main () {
int a[9] = {1,2,3,4,5,6,7,8,9};
int x, sum = 0;
for (x = 0; x < 9; ++x)
    sum += a[x];
cout << "The sum of the first nine integers is "
    << sum << endl;
return EXIT_SUCCESS;
}
```

前九个整数的和是 45

## C.4 说明引用（即指针）错误

指针错误是编程环境中最难处理的一类错误，因为它们通常比其他编程错误更难以调查。与其他涉及程序应用数据无效形式的错误不同，指针错误通常还涉及程序中使用无效或不正确的指针或地址值。这意味着指针错误可能存在于两个层级之一。一方面，它可能直接涉及错误的用户数据。在这种情况下，它可以归结为前两节中所说明的那些错误。另一方面，该错误可能涉及使用无效或不正确的指针来访问用户数据。主要的复杂性在于确定指针错误存在于哪个层级，从而可以在适当的层级上解决该错误。

在接下来的两个示例中，我们将考虑说明指针级别发生的错误的程序。第一个示例将考虑尝试使用未分配给程序的动态堆内存的问题。第二个示例将尝试将 NULL 或无效的指针值当作活动指针值来使用。

### C.4.1 最初的指针错误

指针错误通常最难找到。这是因为指针或引用的使用涉及两个层级的数据：（1）指针本身的值，以及（2）指针所引用的数据的值。

下面的程序说明了一个简单得不能再简单的指针错误。该程序打算将指针变量 A 初始化为 NULL（即指针版本的零）。接下来，程序将值 9 赋给指针变量 A 引用的位置。然后，程序显示指针 A 引用的值。看起来足够简单。我们期望将值 9 赋给变量 A 所指向的位置也会以某种方式给指针变量赋值。尽管如此，程序仍然失败。

```
// This program uses a pointer variable to access a memory
// location within the program.
#include <iostream>
#include <cstdlib>
using namespace std;

int main( )
{
   int* A = NULL;
   *A = 9;
   cout << "Memory location pointed to by pointer variable A contains "
        << *A << endl;
   return EXIT_SUCCESS;
}
```

以下输出来自在 Microsoft Windows 版本上运行该程序的结果。

此输出将继续要求您通过 Internet 将程序转储发送给 Microsoft。我们不应该这样做，因为我们需要先确定问题是否是由我们自己的编程引起的。但是，我们应该注意，来自 Windows 的以下消息关于解决此问题毫无帮助。

此程序遇到问题，需要关闭。

如果我们在 UNIX 系统上运行该程序，将会收到显示以下内容的输出：

NULL 指针赋值

这个答案晦涩难懂，但确实提供了一些信息。它的意思是，我们的指针变量 A 包含一个 NULL 值，即指针值为零。可以通过修改程序来在运行时以十六进制数显示变量 A 的内容来证明这一点，如下所示。

```
// This program uses a pointer variable to access a memory
// location within the program.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
    int* A = NULL;
    cout << "A = " << A << endl;
    *A = 9;
    cout << "Memory location pointed to by pointer variable A" <<
    "contains " << A << endl;
    return EXIT_SUCCESS;
}
```

指针变量 A 所指向的内存位置包含 00000000

此程序遇到问题，需要关闭。

这个特定问题对新程序员来说可能令人困惑，因为我们期望在定义变量后就可以随意对变量进行赋值。在此例中，我们试图将值赋给指针变量 A 所引用的内存位置。然而，变量 A 引用的是位置 00000000，这不是程序内存中的有效位置。这意味着我们必须将指针变量 A 分配给一个有效地址。在 C++ 中，这通常通过使用 new 运算符在程序的堆空间中获取动态堆内存来完成，如下面所示的程序新版本所示。我们注意到，new 运算符提供一个以十六进制格式显示在用户终端上的地址。在下一条语句中，该地址被赋值为 9，并在下面的程序中通过两条 cout 语句显示。

```
// This program uses a pointer variable to access a memory
// location within the program.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
    int* A;
    A = (int*) new (int);
    cout << "A = " << A << endl;
    *A = 9;
    cout << "*A = " << *A << endl;
    cout << "Memory location pointed to by pointer variable A "
    << "contains " << *A << endl;
    return EXIT_SUCCESS;
}
```

A = 00481E60
*A = 9
指针变量 A 所指向的内存位置包含 9

这个例子表明，在运行时获取堆内存的所有访问都必须使用 C++ new 运算符。在 C++ 语言中，这一要求不能被忽略，因为 C++ 要求对指针变量管理的位置进行显式内存管理。由于许多其他语言在程序员视野之外完成内存管理，因此它们没有这一要求。

### C.4.2 另一个指针错误

下面的程序声明了一个包含四个 char 指针的数组。随后，它声明了三个字符串变量，包括要访问的三个字符串。然后，程序使用 for 循环将指针数组的所有元素设置为 NULL，之后，它将每个字符串的指针赋给数组的元素。之后，它尝试使用另一个 for 循环将这些字符串的内容显示在用户的显示器上。然而，如程序的运行输出所示，程序失败了。与前一个示例一样，此失败是由于指针问题引起的。

```
// This program uses a pointer array to access memory
// locations within the program.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
char* cptr_array[4];
char* s1 = "Mary's little lamb";
char* s2 = "The Great White Whale";
char* s3 = "The quick brown fox";
int i;

for (i = 0; i < 4; cptr_array[i++] = NULL);
cptr_array [1] = s1;
cptr_array [2] = s2;
cptr_array [3] = s3;

for (i = 0; i < 4; ++i)
    cout << cptr_array[i] << endl;
```

