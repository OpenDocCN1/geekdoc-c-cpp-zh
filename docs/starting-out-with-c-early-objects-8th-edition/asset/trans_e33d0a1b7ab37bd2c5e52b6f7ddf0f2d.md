

### 图 14-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_927_0.png)

函数的第四个实例将返回。程序控制权将从函数的第四个实例返回到第三个实例中递归函数调用之后的位置：

```
if (times > 0)
{
    cout << "This is a recursive function.\n";
    message(times - 1);
}
```

控制权在此返回。

由于函数调用后没有更多语句需要执行，函数的第三个实例将程序控制权返回给第二个实例。此过程重复，直到所有函数实例都返回。程序 14-1 演示了递归消息函数，该函数已修改为显示每次调用的参数值。

### 程序 14-1

```
1 // This program demonstrates a simple recursive function.
2 #include <iostream>
3 using namespace std;
4
```

### 程序 14-1（续）

```
5 // Function prototype
6 void message(int);
7
8 int main()
9 {
10 message(3);
11 return 0;
12 }
13
14 //**************************************************************
15 // Definition of function message. If the value in times *
16 // is greater than 0, the message is displayed and the *
17 // function is recursively called with the argument *
18 // times - 1. *
19 //**************************************************************
20 void message(int times)
21 {
22 if (times > 0)
23 {
24 cout << "Message " << times << "\n";
25 message(times - 1);
26 }
27 }
```

### 程序输出

```
Message 3
Message 2
Message 1
```

为了进一步说明此递归函数的内部工作原理，让我们来看程序的另一个版本。在程序 14-2 中，每次进入函数时都会显示一条消息，在函数返回之前还会显示另一条消息。

递归函数通过将复杂问题分解为同类型的子问题来工作。这种分解过程在到达基本情况时停止，即足够简单可以直接求解的子问题。例如，在前面示例的递归消息函数中，基本情况是参数 times 为 0 时。

### 程序 14-2

```
1 // This program demonstrates a simple recursive function.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype
6 void message(int);
```

### 程序 14-2（续）

```
7
8 int main()
9 {
10 message(3);
11 return 0;
12 }
13
14 //**********************************************************************
15 // Definition of function message. If the value in times *
16 // is greater than 0, the message is displayed and the *
17 // function is recursively called with the argument *
18 // times - 1. *
19 //**********************************************************************
20 void message(int times)
21 {
22 cout << "Message " << times << ".\n";
23 if (times > 0)
24 {
25 message(times - 1);
26 }
27 cout << "Message " << times << " is returning.\n";
28 }
```

### 程序输出

```
Message 3.
Message 2.
Message 1.
Message 0.
Message 0 is returning.
Message 1 is returning.
Message 2 is returning.
Message 3 is returning.
```

当存在一种方法可以用同类型的更简单或更小的问题的解来表达问题的解时，应考虑使用递归。例如，可以设想将一长串名称拆分为两个子列表，并分配给两个人分别排序。子列表排序完成后，可以通过合适的整理过程将它们合并为原列表的排序版本。在这种情况下，排序子列表的问题是同类型的更简单问题，基本情况发生在子列表仅包含一个名称时。

让我们来看一个执行有用任务的简单递归示例。函数 frequency 统计特定字符在字符串中出现的次数。

```
int frequency(char ch, string inputString, int position)
{
    if (position == inputString.length()) //base case
        return 0;
    if (inputString[position] == ch)
        return 1 + frequency(ch, inputString, position+1);
    else
        return frequency(ch, inputString, position+1);
}
```

函数的参数如下：

- ch: the character to be searched for and counted
- inputString: the string to be searched
- position: the starting subscript for the search

第一个 if 语句判断是否已到达基本情况，即字符串的末尾：

```
if (position == inputString.length())
    return 0;
```

如果已到达字符串末尾，函数返回 0，表示没有更多字符可计数。否则，将执行以下 if 语句：

```
if (inputString[position] == ch)
    return 1 + frequency(ch, inputString, position+1);
else
    return frequency(ch, inputString, position+1);
```

如果 inputString[position] 是搜索字符，函数执行递归调用。返回语句返回 1 加上从位置 + 1 开始搜索字符在字符串中出现的次数。如果 inputString[position] 不是搜索字符，则进行递归调用以搜索字符串的其余部分。程序 14-3 演示了该程序。

### 程序 14-3

```
// This program demonstrates a recursive function for
// counting the number of times a character appears
// in a string.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
int frequency(char ch, string inputString , int pos);

int main()
{
   string inputString = "abcdddef";
   cout << "The letter d appears "
        << frequency('d', inputString, 0) << " times.\n";
   return 0;
}
```

### 程序 14-3（续）

```
19
20 //********************************************************************
21 // Function frequency. This recursive function *
22 // counts the number of times the character *
23 // ch appears in inputString. The search begins *
24 // at index position in the string. *
25 //********************************************************************
26 int frequency(char ch, string inputString, int position)
27 {
28    if (position == inputString.length()) //base case
29       return 0;
30    if (inputString[position] == ch)
31       return 1 + frequency(ch, inputString, position+1);
32    else
33       return frequency(ch, inputString, position+1);
34 }
```

### 程序输出

The letter d appears 4 times.

## 直接递归和间接递归

迄今为止讨论的示例展示了直接调用自身的递归函数。这称为*直接递归*。程序中也有可能创建*间接递归*。这种情况发生在函数 A 调用函数 B，而函数 B 又调用函数 A 时。甚至可能有多个函数参与递归。例如，函数 A 可以调用函数 B，函数 B 可以调用函数 C，而函数 C 调用函数 A。

## 检查点

- 14.1 递归函数的基本情况是什么？
- 14.2 如果递归函数未正确处理基本情况，会发生什么？
- 14.3 以下程序会显示什么？

```
#include <iostream>
using namespace std;
// Function prototype
void showMe(int arg);
int main()
{
   int num = 0;
   showMe(num);
   return 0;
}
void showMe(int arg)
{
   if (arg < 10)
      showMe(++arg);
   else
      cout << arg << endl;
}
```

- 14.4 直接递归和间接递归有什么区别？

## 14.2 递归阶乘函数

概念：递归阶乘函数接受一个参数并计算其阶乘。其基本情况是参数为 0 时。

让我们用数学中的一个例子来考察递归的应用。在数学中，符号 n! 表示数字 n 的阶乘。整数 n 的阶乘定义为

```
n! = 1 x 2 x 3 x ... x n; if n > 0
   = 1; if n = 0
```

规则指出，当 n 大于 0 时，其阶乘是从 1 到 n 的所有正整数的乘积。例如，6! 可以计算为 1 x 2 x 3 x 4 x 5 x 6。规则还指定了基本情况：0 的阶乘是 1。

我们可以使用递归定义数字的阶乘，如下所示：

```
factorial(n) = n x factorial(n - 1) if n > 0
   = 1; if n = 0
```

此递归定义的 C++ 实现如下：

```
int factorial(int num)
{
   if (num == 0) // base case
      return 1;
   else
      return num * factorial(num - 1);
}
```

考虑一个使用以下语句显示 3! 值的程序：

```
cout << factorial(3) << endl;
```

第一次调用函数时，num 设置为 3。if 语句将执行以下行：

```
return num * factorial(num - 1);
```

尽管这是一条返回语句，但不会立即返回。在确定返回值之前，必须先确定 factorial(num - 1) 的值。函数会递归调用，直到第四次调用，此时 num 参数将设置为零。图 14-3 的图示说明了函数每次调用期间 num 的值和返回值。

