

## 显示 5.2 void 函数（第 1 部分，共 2 部分）

```cpp
// Program to convert a Fahrenheit temperature to a Celsius temperature.
#include <iostream>

void initialize_screen( );
// Separates current output from
// the output of the previously run program.

double celsius(double fahrenheit);
// Converts a Fahrenheit temperature
// to a Celsius temperature.

void show_results(double f_degrees, double c_degrees);
// Displays output. Assumes that c_degrees
// Celsius is equivalent to f_degrees Fahrenheit.

int main( )
{
    using namespace std;
    double f_temperature, c_temperature;

    initialize_screen( );
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_temperature;

    c_temperature = celsius(f_temperature);

    show_results(f_temperature, c_temperature);
    return 0;
}

// Definition uses iostream:
void initialize_screen( )
{
    using namespace std;
    cout << endl;
    return; // This return is optional.
}

double celsius(double fahrenheit)
{
    return ((5.0/9.0)*(fahrenheit - 32));
}

// Definition uses iostream:
void show_results(double f_degrees, double c_degrees)
```

## 显示 5.2 void 函数（第 2 部分，共 2 部分）

```cpp
using namespace std;
cout.setf(ios::fixed);
cout.setf(ios::showpoint);
cout.precision(1);
cout << f_degrees
     << " degrees Fahrenheit is equivalent to\n"
     << c_degrees << " degrees Celsius.\n";
return;  // This return is optional.
```

### 示例对话

我将把华氏温度转换为摄氏温度。
请输入华氏温度：32.5
32.5 华氏度等于
0.3 摄氏度。

## 显示 5.3 void 函数中 return 的用法

### 函数声明

```cpp
void ice_cream_division(int number, double total_weight);
// Outputs instructions for dividing total_weight ounces of
// ice cream among number customers.
// If number is 0, nothing is done.
```

### 函数定义

```cpp
// Definition uses iostream:
void ice_cream_division(int number, double total_weight)
{
    using namespace std;
    double portion;
    if (number == 0)
        return;  // If number is 0, then the
                 // function execution ends here.
    portion = total_weight/number;
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "Each one receives "
         << portion << " ounces of ice cream." << endl;
}
```

## 自测练习

- 1. 以下程序的输出是什么？

```cpp
#include <iostream>
void friendly();
void shy(int audience_count);
int main()
{
    using namespace std;
    friendly();
    shy(6);
    cout << "One more time.\n";
    shy(2);
    friendly();
    cout << "End of program.\n";
    return 0;
}

void friendly()
{
    using namespace std;
    cout << "Hello\n";
}

void shy(int audience_count)
{
    using namespace std;
    if (audience_count < 5)
        return;
    cout << "Goodbye\n";
}
```

- 2. 在 void 函数定义中是否必须包含 return 语句？

- 3. 假设你省略了显示 5.2 中 initialize_screen 函数定义里的 return 语句。这对程序有什么影响？程序能编译吗？能运行吗？程序的行为会有任何不同吗？那么同一程序中 show_results 函数定义里的 return 语句呢？

1 C++ 标准规定可以省略 main 函数中的 return 0，但许多编译器仍然要求它。

show_results 函数在同一程序中的定义呢？如果你省略了 show_results 定义中的 return 语句，这对程序有什么影响？那么同一程序中 celsius 函数定义里的 return 语句呢？如果你省略了 celsius 定义中的 return 语句，这对程序有什么影响？

- 4. 编写一个 void 函数的定义，该函数有三个 int 类型的参数，并在屏幕上输出这三个参数的乘积。将定义放入一个完整的程序中，该程序读取三个数字，然后调用此函数。

- 5. 你的编译器是否允许 void main() 和 int main()？如果你使用 int main() 但不提供 return 0; 语句，会发出什么警告？要找出答案，请编写几个小型测试程序，并可以咨询你的教师或当地专家。

- 6. 对 void 函数的调用是作为语句使用，还是作为表达式使用？

## 5.2 按引用传递参数

调用函数时，其实参会替换函数定义中的形参，或者不那么正式地说，实参会“代入”形参。这种替换过程使用不同的机制。我们在第 4 章以及本章迄今所使用的机制称为按值传递机制。替换实参的第二种主要机制称为按引用传递机制。

### 按引用传递的初步认识

我们迄今使用的按值传递机制对于某些子任务不够用。例如，一个常见的子任务是从用户那里获取一个或多个输入值。回顾显示 5.2 中的程序。其任务分为四个子任务：初始化屏幕、获取华氏温度、计算对应的摄氏温度以及输出结果。这四个子任务中有三个分别实现为函数 initialize_screen、celsius 和 show_results。然而，获取输入的子任务是通过以下四行代码实现的（而不是作为函数调用）：

```cpp
cout << "I will convert a Fahrenheit temperature"
     << " to Celsius.\n"
     << "Enter a temperature in Fahrenheit: ";
cin >> f_temperature;
```

获取输入的子任务应通过函数调用来完成。要以这种方式使用函数调用，我们将使用按引用传递参数。

用于获取输入的函数应将一个或多个变量的值设置为从键盘输入的值，因此函数调用应以一个或多个变量作为实参，并应改变这些实参变量的值。与我们迄今使用的按值传递形参不同，函数调用中的实参可以是变量，但函数只获取变量的值，而不会以任何方式改变该变量。使用按值传递形参时，只有实参的值会替换形参。对于输入函数，我们希望变量（而非变量的值）替换形参。按引用传递机制的工作方式正是如此。使用按引用传递形参（也简称为引用参数）时，函数调用中的对应实参必须是变量，并且该实参变量会替换形参。就好像实参变量被原样复制到函数定义体中，取代形参。实参替换后，函数体中的代码会被执行，并且该代码可以改变实参变量的值。

按引用传递参数必须以某种方式标记，以便编译器能将其与按值传递参数区分开。表示按引用传递参数的方法是在函数声明和函数定义头部的形参列表中，将 & 符号附加到类型名称的末尾。例如，以下函数定义有一个形参 f_variable，该形参是按引用传递参数：

```cpp
void get_input(double& f_variable)
{
    using namespace std;
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_variable;
}
```

在包含此函数定义的程序中，以下函数调用将变量 f_temperature 设置为从键盘读取的值：

```cpp
get_input(f_temperature);
```

使用此函数定义，我们可以轻松重写显示 5.2 中所示的程序，使读取输入的子任务通过此函数调用来完成。然而，与其重写旧程序，不如让我们来看一个全新的程序。

显示 5.4 演示了按引用传递参数。该程序功能不多。它只是读取两个数字，然后以相反的顺序输出相同的数字。函数 get_numbers 和 swap_values 中的参数是按引用传递参数。输入通过以下函数调用执行：

```cpp
get_numbers(first_num, second_num);
```

