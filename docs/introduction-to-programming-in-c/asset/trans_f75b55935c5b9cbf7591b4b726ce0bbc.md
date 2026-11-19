

```cpp
cout << "When finished, hit <EOF> followed by <Enter>"
     << "twice" << endl;
while (cin >> x, !cin.eof() && cin.good())
{
    sum += x;
    cout << "Current sum " << sum << endl;
}
cout << "The sum is " << sum << endl;
return EXIT_SUCCESS;
}
```

请输入您的整数，每个后按 <Enter> 键。
0
完成后，先按 <EOF>，再按 <Enter> 两次
123
当前和 123
234
当前和 357
345
当前和 702
^Z
^Z
总和是 702

下面的程序展示了移除围栏输出 cout 语句后的更新源代码，并给出了预期的输出结果。围栏输出 cout 语句不必删除，就像本例中所做的那样。它们本可以被注释掉，或者包含在条件编译代码中。（条件编译代码是 C 语言的一个特性，并被 C++ 继承。它在第 12.7 节中作为程序抽象的工具进行了讨论。）

```cpp
// This program finds the sum of the user's input list of numbers.
#include <iostream>
#include <cstdlib>
using namespace std;

int main() {
    int x, sum = 0; // initialize value of factorial
    cout << "Please enter your integer numbers "
         << "and hit the <Enter> button after each."
         << endl;
    while (cin >> x, !cin.eof() && cin.good())
    sum += x;
    cout << "The sum is " << sum << endl;
    return EXIT_SUCCESS;
}
```

请输入您的整数，每个后按 <Enter> 键
123
234
345
^Z
^Z
总和是 702

## C.2.2 第二个算术错误

下面的程序展示了另一个在乘法中产生 0（零）乘积的错误。我们注意到，其中一个项——变量 factorial——被初始化为 1，这对于需要保留累积乘积的变量来说是合适的。然而，输出的 factorial 乘积值为 0。

```cpp
// This program finds the factorial of the user's non-negative integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( )
{
    int x;
    int factorial = 1; // initialize value of factorial
    cout << "Please enter a non-negative integer: ";
    cin >> x;
    if ( (cin.eof() ) && cin.good() ) && x > 0 )
    {
        (for (int i = 0; i <= x; ++i)
        factorial = i;
        cout << "Value of Factorial is " << factorial << endl;
    }
    else
    {
        if (cin.good() )
        cout << "Invalid input value";
        return EXIT_SUCCESS;
    }
}
```

请输入一个非负整数：5
Factorial 的值为 0

下面的程序版本在 for 循环内输出乘法前后的 factorial 值。在第一次乘法之前，该值恰好等于 1。此后，它始终等于 0，这显然是错误的。

```cpp
// This program finds the factorial of the user's input  non-negative
// integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
   int x;
   int factorial = 1;  // initialize value of factorial
   cout << "Please enter a non-negative integer: ";
   cin >> x;
   if (cin.eof ( ) && cin.good ( ) && x > 0)
      {for (int i = 0; i <= x; ++i)
         { cout << "Current factorial = " << factorial
            << endl;
            factorial *= i;
            cout << "Factorial after multiplication = "
            << factorial << endl;
         }
      cout << "Value of Factorial is " << factorial << endl;
      }
   else
      if (!cin.good ( ))
         cout << "Invalid input value";

   return EXIT_SUCCESS;
}
```

请输入一个非负整数：5
当前 factorial = 1
乘法后的 factorial = 0
当前 factorial = 0
乘法后的 factorial = 0
当前 factorial = 0
乘法后的 factorial = 0
当前 factorial = 0
乘法后的 factorial = 0
当前 factorial = 0
乘法后的 factorial = 0
当前 factorial = 0
乘法后的 factorial = 0
Factorial 的值为 0

查看程序代码中 for 语句的头部，我们意识到已将乘数变量 i 的初始值设为 0。第一次进行乘法时，乘积被设为 0，此后始终保持为 0。将乘数变量 i 的初始值改为 1 即可解决问题，如下面程序的更新版本所示。

```cpp
// This program finds the factorial of the user's input non-negative
// integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( ) {
  int x;
  int factorial = 1; // initialize value of factorial
  cout << "Please enter a non-negative integer: ";
  cin >> x;
  if ((cin.eof ( ) && cin.good ( ))
  {for (int i = 1; i <= x; ++i)
  { cout << "Current factorial = " << factorial
    << endl;
    factorial *= i;
    cout << "Factorial after multiplication = "
    << factorial << endl;
  }
  cout << "Value of Factorial is " << factorial << endl;
  }
  else
  if (!cin.good ( ))
    cout << "Invalid input value";
  return EXIT_SUCCESS;
}
```

请输入一个非负整数：5
当前 factorial = 1
乘法后的 factorial = 1
当前 factorial = 1
乘法后的 factorial = 2
当前 factorial = 2
乘法后的 factorial = 6
当前 factorial = 6
乘法后的 factorial = 24
当前 factorial = 24
乘法后的 factorial = 120
Factorial 的值为 120

下面给出的程序更新版本展示了移除围栏输出语法后的结果。

```cpp
// This program finds the factorial of the user's input non-negative
// integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main () {
  int x;
  int factorial = 1; // initialize value of factorial
  cout << "Please enter a non-negative integer: ";
  cin >> x;
  if (!cin.eof () && cin.good ())
    {
      for (int i = 1; i <= x; ++i)
        factorial *= i;
      cout << "Value of Factorial is " << factorial << endl;
    }
  else
    if (!cin.good ())
      cout << "Invalid input value";
  return EXIT_SUCCESS;
}
```

请输入一个非负整数：5
Factorial 的值为 120

## C.3 数组索引错误示例

在 C++ 语言中，数组索引有一个不寻常的特性：数组的第一个元素通过索引值 0 来访问。初学者经常忽略这一事实，常常会导致奇怪的后果。此外，C++ 语言不对数组索引进行边界检查。换句话说，C++ 编译器和运行时系统不会在使用索引访问数组元素之前，测试数组的索引值是否在声明的边界范围内。因此，如果一个数组被定义为包含九个元素，这些元素将由 0 到 8 的值索引。如果索引变量包含小于 0 或大于 8 的值，则该索引越界，并无效地索引了数组范围之外的数据值。这意味着数组索引的边界检查是 C++ 程序员的责任。

下面的程序声称要对数组 a 的九个元素求和。在程序源代码中，我们看到了数组的定义和初始化。随后，for 循环计算数组元素 1 到 9 的和。输出结果是一个荒谬的巨大整数，如下所示。哪里出了问题？

```cpp
// Using an array this program adds the first nine
// positive integers and displays their sum.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( )
{
   int a[9] = {1,2,3,4,5,6,7,8,9};
   int x, sum = 0;
   cout << x << " " << sum << endl;
   for (x = 1; x <= 9; ++x)
   sum += a[x];
   cout << "The sum of the first nine integers is "
   << sum << endl;
   return EXIT_SUCCESS;
}
```

前九个整数的和是 1245164

为了调查这个问题，在 for 循环的作用域中引入了两条 cout 语句——一条在累加和的语句之前，另一条在其之后。这两条 cout 语句在运行时揭示，要求和的第一个数组元素实际上是数组的第二个元素，而最后要求和的元素包含一个奇怪的值。正确计数数组元素后发现，这个最终值来自数组末尾之后的第一个元素。如果没有适当的初始化，我们无法知道这个额外元素的值应该是什么。然而，程序不应初始化这个元素，因为我们知道它超出了数组的范围。

```cpp
// Using an array this program adds the first nine
// positive integers and displays their sum.
#include <iostream>
#include <cstdlib>
using namespace std;
int main() {
   int a[9] = {1,2,3,4,5,6,7,8,9};
   int x, sum = 0;
   for (x = 1; x <= 9; ++x)
      { cout << "x = " << x << " " << a[ x ] << "] = "
      << a[x] << " sum = " << sum << " before"
      << endl;
   sum += a[x];
   cout << "x = " << x << " " << a[ x ] << "] = "
      << " sum = " << sum << " after" << endl; }
cout << "The sum of the first nine integers is "
<< sum << endl;
```

