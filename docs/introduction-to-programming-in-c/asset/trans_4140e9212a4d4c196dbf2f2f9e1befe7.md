

在程序中不使用全局变量，从而避免全局变量的歧义和冲突用法。)

前三个术语——返回类型、函数名和形式参数列表——构成了所谓的 C++ 函数的 *签名*。

C++ 中有一条非常重要的规则：程序中使用的每个名称必须在使用之前定义。这既适用于函数名，也适用于变量名。在 C++ 发明之前，这条规则要求所有被调用的函数必须在其他函数中调用之前完全定义，并且调用函数的完整定义必须放在被调用函数定义之后。函数 **main()** 必须放在整个程序的底部。当结构化程序设计发展起来时，这种颠倒的组织方式被认为非常不方便。

结构化程序设计的倡导者坚持认为，函数 **main()** 应该定义在程序的顶部，所有从属函数都应该在程序的后续位置声明。这将使程序具有适当的结构化程序设计结构。然而，这将违反本段开头引用的规则，即所有术语必须在使用之前定义。为了同时满足这条规则和结构化程序设计运动，C 语言设计者创建了函数原型。这是函数的一行定义，可以放在 **main()** 函数之前，以定义函数名及其接口规范，而将完整的函数定义留在函数 **main()** 及调用序列中可能出现的其他函数定义之后指定。

函数原型的一般形式如下。

```
return-type function-name ( list of parameter types );
```

返回类型和函数名与完整函数定义相同。然而，参数列表的表述方式不同，如你所见，原型在参数列表闭合后以分号结束。这意味着函数原型是一条 C++ 语句，而不是实际的函数定义。形式参数列表由逗号分隔的参数类型列表组成，它仅说明调用程序需要提供哪些类型的参数。在这个版本的函数参数列表中可以提供变量名，但它们将没有效果，因为没有利用它们的支持代码。

## 9.3.2 函数定义与用法的两个示例

以下示例将说明一个 C++ 程序，其中包含一个非常简单的函数，用于测试两个整数输入并将较大值返回给调用函数。调用函数从程序用户处接受两个整数输入值，调用该函数，然后向用户显示较大的值。此示例展示了在 main() 定义之前定义函数原型，并在 main() 之后给出完整函数定义。

```
#include <iostream>
using namespace std;

int findLargerInt (int, int); // function prototype
int main ( ) {
int a, b;
cout << "Enter two integers following each by <Enter> " << endl;
cin >> a >> b;
if (!cin.eof() && cin.good())
cout << "The larger of the two integers is "
     << findLargerInt( a, b); // call the function
}
int findLargerInt (int x, int y) { // full function definition
return x > y ? x : y;
}
```

在调用函数的位置，即 cout << 语句中，期望返回类型为 int 的值，因为该函数的返回类型已在其原型中声明。此外，原型指示了通过调用传递给函数的参数形式。如我们所见，原型中声明的两个形式参数均为 int 类型。因此，实际函数调用参数列表中命名的两个变量也必须为 int 类型。调用参数列表中的这些变量称为实际参数。事实上，参数中的一个或两个都可以是整数字面量。例如，调用的其他出现可以写为 findLargerInt (1, a) 或 findLargerInt (b, 2)，其中的 1 或 2 是调用的实际参数。

在对函数 findLargerInt 的调用中，参数是按值从调用方传递给函数的。这意味着参数的副本被传递给函数，函数无法访问调用方中的原始变量或其值。（参见图 9.1。）然后，函数在作为形式参数传递给它的两个值的副本上执行其算法。随后，在其 return 语句中，函数将执行算法的单一结果返回给调用方。请注意，对函数调用的实际参数与完整函数定义的形式参数具有不同的变量名。变量名仅在变量所在的函数作用域内定义。数据传输完全根据所涉及参数的位置进行。因此，调用方中第一个参数的值被传递给函数的第一个参数变量，第二个传递给第二个，以此类推。

```
function A

Variable int x

Call function B ( x );
```

```
function B ( int a )

Copy of variable
int x
now known as
int a

Copy of int x is known only within function B. This copy is dismissed when returning from B.
```

图 9.1

到这时，你一定已经注意到，本书包含对 cin.eof() 和 cin.good() 调用的测试。为了减轻这种大量的测试工作，我们可以将这两个测试写入一个函数，该函数将返回一个值，指定其结果的净值。（我们绝不会消除这种测试，我认为这对程序键盘输入的完整性至关重要。）这样的函数的初稿可能具有 bool 返回类型，如果测试成功，则函数返回 true，否则返回 false。该函数的完整定义可能如下：

```
bool testCin () {
  if ((cin.eof()) && cin.good())
    return true;
  else
    return false;
}
```

由于布尔返回类型，这个函数有些过于强硬。该函数假设 cin.eof() 的 true 值表示出错，并且当用户在键盘上输入 Control-Z 时，调用函数会向用户显示错误消息。该函数将在上面的示例程序中被调用，如其更新后的源代码所示。

```
#include <iostream>
using namespace std;

bool testCin();
int findLargerInt (int, int); // function prototype

int main () {
  int a, b;
  cout << "Enter two integers following each by <Enter> " << endl;
  cin >> a >> b;
if (testCin())
    cout << "The larger of the two integers is "
    << findLargerInt( a, b ); // call the function
    cout << endl;
}
int findLargerInt( int x, int y ) { // full function definition
    return x > y ? x : y;
    return 0;
}
```

第二个示例说明了另一个包含名为 swap 的另一个简单函数的程序，该函数将两个整数值按升序排列。该程序从用户处接受两个整数值到 int 变量中，并使用这些变量的地址作为实际参数来调用该函数。这种参数传递类型称为按引用传递。（参见图 9.2。）

该函数将 int 数组中两个元素的指针作为输入参数。然后，通过解引用，它访问调用方地址空间中的两个元素。该函数测试它们彼此的相对值，如果有必要，它会交换它们。最后，该函数隐式返回到调用程序，该程序按升序显示两个整数。

```
#include <iostream>
using namespace std;
#include <cstdlib>
void testAndSwap( int*, int* ); // function prototype
int main ( )
{int x[2];
cout << "Enter two integers, hitting <Enter> after each." << endl;
cin >> x[0] >> x[1];
if ( !cin.eof() && cin.good() )
```

