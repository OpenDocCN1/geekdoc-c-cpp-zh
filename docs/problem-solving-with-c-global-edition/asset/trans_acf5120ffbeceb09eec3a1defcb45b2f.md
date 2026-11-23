

获取输入的函数应将一个或多个变量的值设置为从键盘输入的值，因此函数调用应有一个或多个变量作为参数，并且应更改这些参数变量的值。与我们迄今使用的按值调用形式参数不同，函数调用中的参数可以是变量，但函数只获取变量的值，且不会以任何方式更改该变量。使用按值调用形式参数时，只有参数的值会替换形式参数。对于输入函数，我们希望变量（而非变量的值）替换形式参数。按引用调用机制的工作方式正是如此。使用按引用调用形式参数（也称为引用参数）时，函数调用中的对应参数必须是变量，并且该参数变量会替换形式参数。就好像参数变量被原样复制到函数定义体中以替代形式参数一样。参数替换后，函数体中的代码将被执行，并且该代码可以更改参数变量的值。

按引用调用参数必须以某种方式标记，以便编译器能将其与按值调用参数区分开。指示按引用调用参数的方法是，在函数声明和函数定义头部的形式参数列表中，将 & 符号附加到类型名称的末尾。例如，以下函数定义具有一个形式参数 f_variable，且该形式参数是按引用调用参数：

```cpp
void get_input (double& f_variable)
{
    using namespace std;
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_variable;
}
```

在包含此函数定义的程序中，以下函数调用将变量 f_temperature 设置为从键盘读取的值：

```
get_input(f_temperature);
```

使用此函数定义，我们可以轻松重写 Display 5.2 中所示的程序，以便通过此函数调用完成读取输入的子任务。但是，与其重写旧程序，不如让我们看看一个全新的程序。

Display 5.4 演示了按引用调用参数。该程序功能不多。它只是读取两个数字，然后以相反的顺序写出相同的数字。函数 get_numbers 和 swap_values 中的参数是按引用调用参数。输入由以下函数调用执行：

```
get_numbers(first_num, second_num);
```

## DISPLAY 5.4 按引用调用参数

```cpp
//Program to demonstrate call-by-reference parameters.
#include <iostream>
void get_numbers(int& input1, int& input2);
//Reads two integers from the keyboard.
void swap_values(int& variable1, int& variable2);
//Interchanges the values of variable1 and variable2.
void show_results(int output1, int output2);
//Shows the values of variable1 and variable2, in that order.
int main( )
{
    int first_num = 0, second_num = 0;

    get_numbers(first_num, second_num);
    swap_values(first_num, second_num);
    show_results(first_num, second_num);

    return 0;
}

//Uses iostream:
void get_numbers (int& input1, int& input2)
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> input1
        >> input2;
}

void swap_values(int& variable1, int& variable2)
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}

//Uses iostream:
void show_results(int output1, int output2)
{
    using namespace std;
    cout << "In reverse order the numbers are: "
        << output1 << " " << output2 << endl;
}
```

### 示例对话

```
Enter two integers: 5 10
In reverse order the numbers are: 10 5
```

变量 first_num 和 second_num 的值由此函数调用设置。之后，以下函数调用会反转两个变量 first_num 和 second_num 中的值：

```
swap_values(first_num, second_num);
```

在接下来的几个小节中，我们将更详细地描述按引用调用机制，并解释 Display 5.4 中使用的特定函数。

## 按引用调用详解

在大多数情况下，按引用调用机制的工作方式就好像作为函数参数给出的变量名称被原样替换为按引用调用形式参数一样。然而，这个过程比这要微妙一些。在某些情况下，这种微妙之处很重要，因此我们需要更详细地研究这个按引用调用替换过程。

请记住，程序变量被实现为内存位置。编译器为每个变量分配一个内存位置。例如，在编译 Display 5.4 中的程序时，变量 first_num 可能被分配到位置 1010，变量 second_num 可能被分配到 1012。为了本示例的目的，请考虑这些变量存储在这些内存位置。换句话说，在执行以下行后

```
int first_num = 0, second_num = 0;
```

值 0 将存储在内存位置 1010 和 1012。下图中的箭头指向变量引用的内存位置。

| 内存位置 | 值 |
|---|---|
| ... | |
| 1008 | |
| 1010 | 0 |
| 1012 | 0 |
| 1014 | |
| ... | |

接下来，请考虑 Display 5.4 中的以下函数声明：

```
void get_numbers(int& input1, int& input2);
```

按引用调用形式参数 input1 和 input2 是函数调用中实际参数的占位符。

### 按引用调用

要使形式参数成为按引用调用参数，请将 & 符号附加到其类型名称。然后，函数调用中的对应参数应为变量，而非常量或其他表达式。调用函数时，对应的变量参数（而非其值）将替换形式参数。对函数体中形式参数所做的任何更改，在调用函数时都会应用到参数变量。替换机制的确切细节在本章正文中给出。

### 示例（函数声明中的按引用调用参数）：

```
void get_data(int& first_in, double& second_in);
```

现在请考虑同一显示中的以下函数调用：

```
get_numbers(first_num, second_num);
```

执行函数调用时，函数获得的不是存储在 first_num 和 second_num 中的值。相反，它获得的是与每个名称关联的内存位置。在本示例中，这些位置是

- 1010
- 1012

它们分别是分配给参数变量 first_num 和 second_num 的位置，顺序如上。正是这些内存位置与形式参数相关联。第一个内存位置与第一个形式参数相关联，第二个内存位置与第二个形式参数相关联，以此类推。在我们的示例中，input1 是第一个参数，因此它获得与 first_num 相同的内存位置。第二个参数是 input2，它获得与 second_num 相同的内存位置。在图示中，对应关系如下

| 内存位置 | 值 |
|---|---|
| ... | |
| 1008 | |
| 1010 | 0 |
| 1012 | 0 |
| 1014 | |
| ... | |

执行函数语句时，函数体对形式参数所说要做的任何事情，实际上都是对与该形式参数关联的内存位置中的变量所做的。在此示例中，函数 get_numbers 体中的指令表示应使用 cin 语句将值存储在形式参数 input1 中，因此该值被存储在内存位置 1010 中的变量（恰好是变量 first_num 所在的位置）中。同样，函数 get_numbers 体中的指令表示随后应使用 cin 语句将值存储在形式参数 input2 中，因此该值被存储在内存位置 1012 中的变量（恰好是变量 second_num 所在的位置）中。因此，函数指示计算机对 input1 和 input2 所做的任何事情，实际上都是对变量 first_num 和 second_num 所做的。例如，如果用户像在 Display 5.4 中那样输入 5 和 10，那么结果是

| 内存位置 | 值 |
|---|---|
| ... | |
| 1008 | |
| 1010 | 5 |
| 1012 | 10 |
| 1014 | |
| ... | |

当函数 get_numbers 退出时，变量 input1 和 input2 将超出作用域并丢失。这意味着我们无法再通过变量 input1 和 input2 检索 1010 和 1012 处的数据值。但是，数据仍然存在于内存位置 1010 和 1012 中，并且可以在 main 函数的作用域内通过变量 first_num 和 second_num 访问。关于按引用调用机制在此次对 get_numbers 的函数调用中如何工作的这些细节，在 Display 5.5 中有所描述。

这似乎是一个额外的细节层次，或者至少是一个额外的啰嗦层次。如果 first_num 是具有内存位置 1010 的变量，为什么我们坚持说“内存位置 1010 处的变量”而不是简单地说“first_num”呢？如果参数和形式参数中存在一些令人困惑的名称巧合，则需要这种额外的细节层次。例如，函数 get_numbers 具有名为 input1 和 input2 的形式参数。假设你想更改 Display 5.4 中的程序，使其使用参数也名为 input1 和 input2 的函数 get_numbers，并且假设你想做一些不那么明显的事情。假设你希望输入的第一个数字存储在名为 input2 的变量中，而第二个

