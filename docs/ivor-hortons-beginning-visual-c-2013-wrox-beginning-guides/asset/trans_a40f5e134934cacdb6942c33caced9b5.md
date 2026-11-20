

## 尝试一下：传递 const

你可以修改之前的程序，以展示 const 修饰符如何改变情况：

```cpp
// Ex5_08.cpp
// Using a reference to modify caller arguments
#include <iostream>
using std::cout;
using std::endl;

int incr10(const int& num);      // Function prototype

int main()
{
   const int num {3};            // Declared const to test for temporary creation
   int value {6};

   int result {incr10(num)};
   cout << endl << "incr10(num) = " << result
        << endl << "num = " << num;

   result = incr10(value);
   cout << endl << "incr10(value) = " << result;
   cout << endl << "value = " << value;

   cout << endl;
   return 0;
}

// Function to increment a variable by 10
int incr10(const int& num)       // Function with const reference argument
{
   cout << endl << "Value received = " << num;
   // num += 10;                 // this statement would now be illegal
   return num+10;                // Return the incremented value
}
```

执行此程序时的输出如下：

```
Value received = 3
incr10(num) = 13
num = 3
Value received = 6
incr10(value) = 16
value = 6
```

## 工作原理

你在 main() 中将变量 num 声明为 const，以展示当函数 incr10() 的参数声明为 const 时，传递 const 对象不再会收到编译器消息。同时，有必要将函数 incr10() 中递增 num 的语句注释掉。如果你取消注释这一行，你会发现程序不再编译，因为编译器不允许 num 出现在赋值语句的左侧。当你在函数头和原型中将 num 指定为 const 时，你承诺不修改它，因此编译器会检查你是否信守承诺。一切照常运作，只是 main() 中的变量不再被函数修改。

通过使用左值引用参数，你现在可以两全其美。一方面，你可以编写一个函数来直接访问调用者的参数，并避免按值传递机制中隐式的拷贝。另一方面，在你不打算修改参数的地方，你可以通过将 const 修饰符与左值引用类型一起使用，获得防止意外修改所需的所有保护。

## 右值引用参数

我将简要说明右值引用类型的参数与左值引用类型的参数有何不同。请记住，这并不是右值引用的预期用法。你将在本书后面学习相关内容。让我们看一个与 Ex5_07.cpp 类似的示例。

## 尝试一下：使用右值引用参数

以下是此示例的代码：

```cpp
// Ex5_09.cpp
// Using an rvalue reference parameter
#include <iostream>
using std::cout;
using std::endl;

int incr10(int& num);   // Function prototype

int main()
{
   int num{3};
   int value{6};
   int result {};

   result = incr10(num);       // Increment num
   cout << endl << "*incr10(num) = " << result
       << endl << " num = " << num;

   result = incr10(value);     // Increment value
   cout << endl << "*incr10(value) = " << result
       << endl << " value = " << value;

   /*   result = incr10(value+num);   // Increment an expression
   cout << endl << "*incr10(value+num) = " << result
   << endl << "value = " << value;
   result = incr10(5);
   cout << endl << "incr10(5) = " << result // Increment a literal
   << endl << "5 = " << 5;
   cout << endl;
   return 0;
   }

// Function to increment a variable by 10
int incr10(int&& num) // Function with rvalue reference argument
{
   cout << endl << "Value received = " << num;
   num += 10;
   return num; // Return the incremented value
}
```

编译并执行此程序会产生以下输出：

```
Value received = 9
incr10(value+num) = 19
Value = 6
Value received = 5
incr10(5) = 15
5 = 5
```

## 工作原理

incr10() 函数现在具有右值引用参数类型。在 main() 中，你使用表达式 value+num 作为参数调用该函数。输出显示，该函数返回表达式递增 10 后的值。当然，你之前已经看到，如果你尝试将表达式作为左值引用参数的参数传递，编译器将不允许这样做。

接下来，你将字面量 5 作为参数传递，同样，返回的值显示递增正常工作。输出还显示字面量 5 未被更改，但为什么呢？在这种情况下，参数是仅由字面量 5 组成的表达式。该表达式在求值时具有值 5，并将其存储在由函数参数引用的临时位置中。

如果你取消注释 main() 开头的语句，代码将无法编译。具有右值引用参数的函数只能使用右值作为参数进行调用。因为 num 和 value 是左值，编译器会将这些作为参数传递给 incr10() 的语句标记为错误。

虽然此示例表明你可以将表达式作为对应右值引用的参数传递，并且在函数内部可以访问和更改保存表达式值的临时位置，但在此上下文中这没有任何作用。当我们深入研究定义类时，你会看到在某些情况下，右值引用参数提供显著优势。

> 注意 一个需要牢记的重要点是，即使右值引用参数可能引用右值（即临时表达式的结果），右值引用参数本身也不是右值，而是左值。在某些情况下，你会希望将右值引用参数从左值转换为右值。你将在第 8 章中看到这种情况如何产生，以及如何使用 std::move() 库函数将左值转换为右值。

## main() 的参数

你可以定义不带参数的 `main()`，也可以指定一个参数列表，允许 `main()` 函数从程序执行命令的命令行获取值。作为参数从命令行传递给 `main()` 的值始终被解释为字符串。如果你想从命令行将数据传入 `main()`，必须像下面这样定义它：

```
int main(int argc, char *argv[])
{
    // Code for main()...
}
```

第一个参数是命令行上找到的字符串数量（包括程序名），第二个参数是包含指向这些字符串的指针的数组，此外还有一个额外的 `null` 元素。因此，`argc` 总是至少为 1，因为你至少必须输入程序名。接收到的参数数量取决于你在命令行上输入的内容以执行程序。例如，假设你使用命令执行 `DoThat` 程序：

```
DoThat.exe
```

只有程序的 `.exe` 文件名，因此 `argc` 为 1，`argv` 数组包含两个元素——`argv[0]` 指向字符串 `"DoThat.exe"`，`argv[1]` 包含 `nullptr`。

假设你在命令行上输入以下内容：

```
DoThat or else "my friend" 999.9
```

现在 `argc` 为 5，`argv` 包含六个元素，最后一个元素是 `nullptr`，前五个元素分别指向字符串：

```
"DoThat" "or" "else" "my friend" "999.9"
```

你可以从中看出，如果你想将包含空格的字符串作为单个字符串接收，必须将其放在双引号之间。你也可以看出，数值被读作字符串，因此如果你想转换为数值，那由你来处理。

让我们看看它是如何工作的。

## 尝试一下：接收命令行参数

此程序只是列出它从命令行接收到的参数：

```cpp
// Ex5_10.cpp
// Reading command line arguments
#include <iostream>
using std::cout;
using std::endl;

int main(int argc, char* argv[])
{
   cout << endl << "argc = " << argc << endl;
   cout << "Command line arguments received are: " << endl;
   for (int i {} ; i < argc; i++)
      cout << "argument " << (i+1) << ": " << argv[i] << endl;

   return 0;
}
```

你有两种方式来输入命令行参数。构建示例后，你可以在包含 .exe 文件的文件夹中打开命令窗口，然后输入程序名后跟命令行参数。或者，你可以在执行程序之前在 IDE 中指定命令行参数。只需从主菜单选择“项目”➤“属性”打开项目属性窗口，然后单击左侧窗格中的箭头展开“配置属性”树。单击“调试”文件夹，并输入要作为“命令行参数”属性值传递给应用程序的项目。

我在包含程序 .exe 文件的当前目录的命令窗口中输入以下内容：

```
Ex5_10 trying multiple "argument values" 4.5 0.0
```

以下是我输入产生的输出：

```
argc = 6
Command line arguments received are:
argument 1: Ex5_10
argument 2: trying
argument 3: multiple
argument 4: argument values
argument 5: 4.5
argument 6: 0.0
```

## 工作原理

程序首先输出 argc 的值，然后在 for 循环中输出 argv 数组中每个参数的值。你可以从输出中看到，第一个参数值是程序名。由于双引号的包围，“argument values”被视为单个参数。

