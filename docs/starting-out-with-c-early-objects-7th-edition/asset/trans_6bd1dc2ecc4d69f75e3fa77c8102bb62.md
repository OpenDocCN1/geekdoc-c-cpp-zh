
重复。你能看出这个函数有什么问题吗？无法停止递归调用。这个函数就像一个无限循环，因为没有代码来停止它

要使递归函数有用，它必须有一种控制递归调用次数的方法。以下是对 message 函数的修改。它传递一个整数参数来保存函数调用自身的次数。

```cpp
void message(int times)
{
    if (times > 0)
    {
        cout << "This is a recursive function.\n";
        message(times - 1);
    }
}
```

这个函数包含一个控制递归的 if 语句。只要 times 参数大于零，它就会显示一条消息，然后调用自身。每次调用自身时，它都会将 times - 1 作为参数传递。例如，假设程序包含以下语句：

```cpp
message(3);
```

参数 3 会导致函数被调用四次。第一次调用函数时，if 语句会显示消息，并以 2 作为参数调用自身。图 14-1 说明了这一点。

图 14-1

![](img/c9f24889fd2f47832bbfd58a740f2229_1406_0.png)

图 14-3 中的图示说明了对 message 函数的两次独立调用。每次调用函数时，内存中都会创建 times 参数的一个新实例。当函数第二次调用自身时，times 的值设置为 3。当函数调用自身时，会创建一个新的 times 实例。这个循环重复，直到将零传递给函数。图 14-2 说明了这一点。

从图 14-3 可以看出，函数将被调用四次，因此递归深度为四。每次函数调用自身时，第四次调用时，times 参数将被设置为 0。此时，if 语句将停止递归调用链，并且

图 14-2

![](img/c9f24889fd2f47832bbfd58a740f2229_1407_0.png)

函数的第四个实例将返回。程序控制权将从函数的第三个实例返回到第三个实例中紧随递归函数调用之后的位置。

```cpp
if (times > 0)
{
cout << "This is a recursive function.\n";
message(times - 1);
}
Control returns here.
```

因为函数调用后没有更多语句要执行，函数的第三个实例将控制权返回给程序，回到第二个实例。这个过程持续进行，直到所有函数实例都返回。程序 14-1 演示了递归 message 函数，对其进行了修改以显示每次调用中参数的值。

### 程序 14-1

```cpp
// This program demonstrates a simple recursive function.
#include <iostream>
using namespace std;

// Function prototype
void message(int);

int main()
{
   int times; // To hold the number of times
   message(3); // the message is displayed.
   return 0;
}

//**************************************************************
// Definition of function message. If the value in times *
// is greater than 0, the message is displayed and the *
// function is recursively called with the argument *
// times - 1. *
//**************************************************************

void message(int times)
{
   if (times > 0)
   {
      cout << "Message " << times << endl;
      message(times - 1);
   }
}
```

**程序输出**

```
Message 1
Message 2
Message 3
```

为了进一步说明这个递归函数的内部工作原理，让我们来看看程序的另一个版本。在程序 14-2 中，用户输入一个字符串并将其传递给函数，在函数返回之前会显示另一条消息。

递归函数通过将复杂问题分解为同类型的子问题来工作。如果其中一个子问题无法轻松解决，它可以分解为该类型的子问题。这称为递归步骤。例如，在前面示例的递归 message 函数中，基本情况是参数 times 为 0 时。

### 程序 14-2

```cpp
// This program demonstrates a simple recursive function.
#include <iostream>
using namespace std;

// Function prototype
void message(int);

int main()
{
   message(3);
   return 0;
}

//**************************************************************
// Definition of function message. If the value in times *
// is greater than 0, the message is displayed and the *
// function is recursively called with the argument *
// times - 1. *
//**************************************************************

void message(int times)
{
   if (times > 0)
   {
      cout << "This is a recursive ";
      cout << "function.\n";
      message(times - 1);
   }
   cout << "This is returning.\n";
}
```

**程序输出**

```
Message 3.
Message 2.
Message 1.
Message 0.
Message 1 is returning.
Message 2 is returning.
Message 3 is returning.
```

当存在一种方法可以用同类型的更简单或更小问题的解来表达问题的解时，应考虑使用递归。例如，可以设想将一个长姓名列表分成两个子列表，并分配给两个人分别排序；一旦两个子列表排序完成，就可以通过合适的整理过程将它们合并为原始列表的一个排序版本。在这种情况下，排序长列表的问题可以归约为同类型的问题，基本情况发生在子列表只包含一个姓名时。

让我们看看一个执行有用任务的简单递归示例。函数 strrindex 计算特定字符在字符串中出现的次数。

```cpp
int strrindex(char ch, char str[], int subscript)
{
    if (subscript == -1) /* base case */
        return 0;
    if (str[subscript] == ch)
        return 1 + strrindex(ch, str, subscript-1);
    else
        return strrindex(ch, str, subscript-1);
}
```

该函数的参数如下：

- *ch*: 要搜索和计数的字符。
- *str*: 包含要搜索的字符串的数组。
- *subscript*: 搜索的起始下标。

第一个 if 语句确定是否已到达基本情况，即字符串的末尾。

```cpp
if (subscript == -1)
```

如果已到达字符串末尾，函数返回 0，表示没有更多字符可计数。否则，将执行以下 if 语句：

```cpp
if (str[subscript] == ch)
    return 1 + strrindex(ch, str, subscript-1);
else
    return strrindex(ch, str, subscript-1);
```

如果 str[subscript] 包含搜索字符，函数执行递归调用。返回语句返回 1 加上搜索字符从 subscript + 1 开始在字符串中出现的次数。如果 str[subscript] 不包含搜索字符，对 strrindex 的递归调用将检查字符串的其余部分。程序 14-3 演示了该程序。

### 程序 14-3

```python
# This program demonstrates a recursive function for
# counting the number of times a character appears
# in a string.
#
def main():
    # Get a string from the user.
    myString = input('Enter a string: ')
#
    # Get the character to search for.
    myChar = input('Enter a character to search for: ')
#
    # Count the occurrences of the character.
    count = countChar(myString, myChar)
#
    # Display the results.
    print(f'The character {myChar} appears {count} times.')
#
def countChar(str, sub):
    # Base case
    if len(str) == 0:
        return 0
    elif str[0] == sub:
        return 1 + countChar(str[1:], sub)
    else:
        return countChar(str[1:], sub)
#
# Call the main function.
main()
```

**程序输出**

字母 d 出现 4 次。

## 直接递归和间接递归

迄今为止我们讨论的示例显示直接调用自身的递归函数。这称为直接递归。函数 A 也可以调用函数 B，而函数 B 反过来调用函数 A。循环中甚至可以有多个函数。例如，函数 A 可以调用函数 B，函数 B 可以调用函数 C，而函数 C 调用函数 A。

### 检查点

- 14.1 递归函数的基本情况是什么？
- 14.2 如果递归函数不能正确处理基本情况，会发生什么？
- 14.3 以下程序会显示什么？

```cpp
#include <iostream>
using namespace std;

// Function prototype
void showInt(int);

int main()
{
   int num = 0;
   showInt(num);
   return 0;
}

void showInt(int num)
{
   if (num > 10)
      return;
   else
   {
      cout << num << endl;
      showInt(++num);
   }
}
```

- 14.4 直接递归和间接递归有什么区别？

## 14.2 递归阶乘函数

概念：递归阶乘函数接受一个参数并计算其阶乘。其基本情况是参数为 0 时。
