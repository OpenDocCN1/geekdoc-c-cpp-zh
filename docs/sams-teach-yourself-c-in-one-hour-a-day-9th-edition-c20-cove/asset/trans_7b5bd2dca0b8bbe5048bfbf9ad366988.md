

```
VariableType VariableName = InitialValue;
```

VariableType 属性告诉编译器变量可以存储的数据性质，编译器会为其保留必要的空间。程序员选择的名称是内存中存储变量值的地址的友好替代。

> **提示**
> 
> 变量初始化是可选的，但这是良好的编程实践。

## 输入

## 清单 3.1 使用变量存储数字及其乘法结果

```
1: #include <iostream>
2: using namespace std;
3:
4: int main ()
5: {
6:   cout << "This program multiplies two numbers" << endl;
7:
8:   cout << "Enter the first number: ";
9:   int firstNumber = 0;
10:  cin >> firstNumber;
11:
12:  cout << "Enter the second number: ";
13:  int secondNumber = 0;
14:  cin >> secondNumber;
15:
16:  // Multiply two numbers, store result in a variable
17:  int multiplicationResult = firstNumber * secondNumber;
18:
19:  // Display result
20:  cout << firstNumber << " * " << secondNumber;
21:  cout << " = " << multiplicationResult << endl;
22:
23:  return 0;
24: }
```

## 输出

本程序将两个数字相乘

```
Enter the first number: 51
Enter the second number: 24
51 x 24 = 1224
```

## 分析

此应用程序要求用户输入两个数字。程序将这两个数字相乘并显示结果。要使用用户输入的数字，需要将其存储在内存中。在第 9 行和第 13 行声明的变量 firstNumber 和 secondNumber 负责暂时存储用户输入的值。你在第 10 行和第 14 行使用 std::cin 接受用户输入，并将其存储在两个整型变量中。第 17 行执行乘法运算并将结果存储在变量 multiplicationResult 中。第 21 行的 cout 语句用于在控制台上显示结果。

让我们进一步分析变量声明：

```
9: int firstNumber = 0;
```

此行声明一个名为 firstNumber 的 int 类型变量，int 表示整数。零作为初始值赋给该变量。

编译器负责将变量 firstNumber 映射到内存中的某个位置，并为你声明的所有变量处理相关的内存地址管理工作。因此，程序员使用人类友好的名称，而编译器管理内存寻址，并为微处理器执行与 RAM 交互时所需的指令创建指令。

## 提示

为变量起适当的名称对于编写良好、易懂且可维护的代码非常重要。

C++ 中的变量名可以是字母数字组合，但不能以数字开头。它们不能包含空格，且内部不能包含算术运算符（例如 +、- 等）。变量名也不能是保留关键字。例如，名为 return 的变量会导致编译失败。

变量名可以包含下划线字符 (_)，并且在描述性变量命名中很常用。

## 声明和初始化同一类型的多个变量

在清单 3.1 中，firstNumber、secondNumber 和 multiplicationResult 都是同一类型——整数——并且分三行单独声明。如果你愿意，可以将这三个变量的声明浓缩为一行代码，如下所示：

```
int firstNumber = 0, secondNumber = 0, multiplicationResult = 0;
```

## 注释

如你所见，C++ 使得一次性声明多个同类型变量以及在函数开头声明变量成为可能。但是，在首次需要变量时再声明通常更好，因为这能提高代码的可读性：当声明靠近变量首次使用的位置时，人们倾向于注意变量的类型。

## 注意

变量中存储的数据是存储在 RAM 中的数据。除非程序员显式将数据持久化到硬盘等存储介质，否则应用程序终止时这些数据将丢失。

将数据存储到磁盘上的文件中将在第 27 课“使用流进行输入和输出”中讨论。

## 理解变量的作用域

变量的作用域是可以使用该变量的代码区域。像我们迄今声明的普通变量，在其有效且可使用的明确定义的作用域内。当在其作用域之外使用时，编译器不会识别变量名，你的程序也无法编译。超出其作用域，变量是编译器一无所知的未识别实体。

为了更好地理解变量的作用域，清单 3.2 将清单 3.1 中的程序重新组织为一个名为 MultiplyNumbers() 的函数，该函数用于乘以两个数字并返回结果。

## 输入

## 清单 3.2 演示变量的作用域

```
1: #include <iostream>
2: using namespace std;
3:
4: void MultiplyNumbers ()
5: {
6:     cout << "Enter the first number: ";
7:     int firstNumber = 0;
8:     cin >> firstNumber;
9:
10:    cout << "Enter the second number: ";
11: int secondNumber = 0;
12: cin >> secondNumber;
13:
14:// Multiply two numbers, store result in a variable
15: int multiplicationResult = firstNumber * secondNumber;
16:
17:// Display result
18: cout << firstNumber << " x " << secondNumber;
19: cout << " = " << multiplicationResult << endl;
20: }
21: int main ()
22: {
23:cout << "This program multiplies two numbers" << endl;
24:
25:// Call the function that does all the work
26:MultiplyNumbers();
27:
28:// cout << firstNumber << " x " << secondNumber;
29:// cout << " = " << multiplicationResult << endl;
30:
31:return 0;
32: }
```

## 输出

```
This program multiplies two numbers
Enter the first number: 51
Enter the second number: 24
51 x 24 = 1224
```

## 分析

清单 3.2 执行的活动与清单 3.1 完全相同，并产生相同的输出。唯一的区别是，大部分工作被委托给一个名为 MultiplyNumbers() 的函数，该函数由 main() 调用。请注意，变量 firstNumber 和 secondNumber 不能在 MultiplyNumbers() 之外使用。如果你在 main() 中取消注释第 28 行或第 29 行，将遇到未声明标识符类型的编译失败。这是因为 firstNumber 和 secondNumber 等变量的作用域限于其声明所在的函数——在此例中为 MultiplyNumbers()。因此，此类变量称为局部变量，只能在该函数内使用。

指示函数结束的花括号 (}) 也限制了在左花括号之后声明的变量的作用域。当函数结束时，所有局部变量都会被销毁，它们占用的内存会被释放。

因此，在清单 3.2 中，MultiplyNumbers() 内声明的变量在函数结束时会消失。如果在 main() 中使用它们，编译将失败，因为这些变量在 main() 中未声明。

## 注意

如果你在 main() 中声明另一组同名变量，不能期望它们携带可能在 MultiplyNumbers() 中赋予的值。

即使 main() 中的变量与另一个函数中声明的变量共享名称，编译器也会将 main() 中的变量视为独立实体，因为相关的两个变量受其作用域限制。

## 全局变量

如果清单 3.2 中 MultiplyNumbers() 函数使用的变量是在 MultiplyNumbers() 函数作用域之外而非内部声明的，那么它们将可以在 main() 和 MultiplyNumbers() 中使用。清单 3.3 演示了全局变量，即程序中作用域最广的变量。

## 输入

## 清单 3.3 使用全局变量

```
1: #include <iostream>
2: using namespace std;
3:
4: // Declare three global integers
5: int firstNumber = 0;
6: int secondNumber = 0;
7: int multiplicationResult = 0;
8:
9: void MultiplyNumbers ()
10: {
11:     cout << "Enter the first number: ";
12:     cin >> firstNumber;
13:
14:     cout << "Enter the second number: ";
15:     cin >> secondNumber;
16:
17:     // Multiply two numbers, store result in a variable
18:     multiplicationResult = firstNumber * secondNumber;
19:
20:     // Display multiplicationResult
21:     cout << "Displaying from MultiplyNumbers(): ";
22:     cout << firstNumber << " x " << secondNumber;
23:     cout << " = " << multiplicationResult << endl;
24: }
```

