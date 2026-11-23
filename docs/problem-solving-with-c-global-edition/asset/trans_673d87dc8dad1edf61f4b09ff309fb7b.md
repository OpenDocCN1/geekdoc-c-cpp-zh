

## DISPLAY 5.5 按引用传递参数的行为（第 1 部分，共 2 部分）

### 来自显示 5.4 的函数调用解剖
### 使用按引用传递的参数

- 0 假设变量 first_num 和 second_num 已被编译器分配了以下内存地址：

```
first_num ------> 1010
second_num ------> 1012
```

> （我们不知道分配了什么地址，结果也不会取决于实际地址，但这会使过程非常具体，因此也许更容易跟进。）

- 1 在显示 5.4 的程序中，以下函数调用开始执行：

```
get_numbers(first_num, second_num);
```

- 2 函数被告知使用变量 first_num 的内存位置来代替形式参数 input1，并使用变量 second_num 的内存位置来代替形式参数 input2。其效果与将函数定义重写为以下内容相同（这不是合法的 C++ 代码，但对我们来说有明确的含义）：

```
void get_numbers(int& <the variable at memory location 1010>,
                 int& <the variable at memory location 1012>)
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> <the variable at memory location 1010>
         >> <the variable at memory location 1012>;
}
```

### 显示 5.4 中函数调用的解剖（结束）

由于位置 1010 和 1012 中的变量是 first_num 和 second_num，因此其效果与将函数定义重写为以下内容相同：

```
void get_numbers(int& first_num, int& second_num)
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> first_num
        >> second_num;
}
```

- 3 函数体被执行。其效果与执行以下内容相同：

```
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> first_num;
    cin >> second_num;
}
```

- 4 当 cin 语句执行时，变量 first_num 和 second_num 的值被设置为从键盘输入的值。（如果对话如显示 5.4 所示，则 first_num 的值被设置为 5，second_num 的值被设置为 10。）

- 5 当函数调用结束时，变量 first_num 和 second_num 保留函数体中 cin 语句给它们的值。（如果对话如显示 5.4 所示，则在函数调用结束时，first_num 的值为 5，second_num 的值为 10。）

要输入的数字将被存储在名为 input1 的变量中——也许是因为第二个数字会先被处理，或者因为它是更重要的数字。现在，让我们假设你的程序主体中声明的变量 input1 和 input2 已被分配了内存位置 1014 和 1016。函数调用可能如下所示：

```
int input1, input2;
get_numbers(input1, input1);
```

在这种情况下，如果你说 "input1"，我们不知道你是指你的程序主体中声明的名为 input1 的变量，还是形式参数 input1。但是，如果你的程序主体中声明的变量 input1 被分配了内存位置 1014，那么短语 "内存位置 1014 处的变量" 是明确的。让我们在此情况下详细了解替换机制。

在此次调用中，与形式参数 input1 对应的实参是变量 input2，与形式参数 input2 对应的实参是变量 input1。这对我们来说可能令人困惑，但对计算机来说完全没有问题，因为计算机从来不会实际 "将 input2 替换为 input1" 或 "将 input1 替换为 input2"。计算机仅处理内存位置。计算机将 "内存位置 1016 处的变量" 替换为形式参数 input1，将 "内存位置 1014 处的变量" 替换为形式参数 input2。

## 编程示例 swap_values 函数

显示 5.4 中定义的函数 swap_values 交换两个变量中存储的值。该函数的描述由以下函数声明及其伴随注释给出：

```
void swap_values(int& variable1, int& variable2);
//Interchanges the values of variable1 and variable2.
```

要了解该函数的工作原理，假设变量 first_num 的值为 5，变量 second_num 的值为 10，并考虑函数调用：

```
swap_values(first_num, second_num);
```

此次函数调用后，first_num 的值将为 10，second_num 的值将为 5。

如显示 5.4 所示，函数 swap_values 的定义使用了一个名为 temp 的局部变量。需要这个局部变量。你可能会想，函数定义可以简化为以下内容：

```
void swap_values(int& variable1, int& variable2)
{
    variable1 = variable2;
    variable2 = variable1;
}
```

要了解这种替代定义为什么行不通，请考虑使用此定义和函数调用时会发生什么

```
swap_values(first_num, second_num);
```

变量 first_num 和 second_num 被替换为形式参数 variable1 和 variable2，因此，使用这个错误的函数定义，函数调用等效于以下内容：

```
first_num = second_num;
second_num = first_num;
```

这段代码无法产生所需的结果。first_num 的值被设置为等于 second_num 的值，正如它应该做的那样。但是，随后 second_num 的值被设置为更改后的 first_num 的值，而该值现在是 second_num 的原始值。因此，second_num 的值根本没有改变。（如果这不清楚，请使用 first_num 和 second_num 的具体值逐步演示。）该函数需要做的是保存 first_num 的原始值，以免该值丢失。正确的函数定义中使用的局部变量 temp 正是为此目的。那个正确的定义就是显示 5.4 中的定义。当使用该正确版本并以 first_num 和 second_num 作为实参调用函数时，函数调用等效于以下代码，该代码可以正确工作：

```
temp = first_num;
first_num = second_num;
second_num = temp;
```

## 参数和实参

所有与参数和实参相关的不同术语可能令人困惑。但是，如果你牢记几个简单的要点，你就能轻松处理这些术语。

- 1. 函数的形式参数列在函数声明中，并在函数定义的函数体中使用。形式参数（任何类型）都是一种空白或占位符，在调用函数时会用某个内容填充它。

- 2. 实参是用于填充形式参数的内容。当你编写函数调用时，实参列在函数名后面的括号中。当函数调用执行时，实参会被“插入”到形式参数中。

- 3. 术语按值传递和按引用传递指的是“插入”过程中使用的机制。在按值传递方法中，只使用实参的值。在这种按值传递机制中，形式参数是一个局部变量，初始化为相应实参的值。在按引用传递机制中，实参是一个变量，并且使用整个变量。在按引用传递机制中，实参变量替换形式参数，因此对形式参数所做的任何更改实际上都是对实参变量所做的更改。

## 混合参数列表

形式参数是按值传递参数还是按引用传递参数，取决于其类型说明中是否带有 & 符号。如果存在 & 符号，则形式参数是按引用传递参数。如果形式参数没有关联的 & 符号，则它是按值传递参数。

### 混合按引用传递和按值传递

在同一个函数中混合按值传递和按引用传递的形式参数是完全合法的。例如，以下函数声明中的第一个和最后一个形式参数是按引用传递形式参数，中间的一个是按值传递参数。

```
void good_stuff(int& par1, int par2, double& par3);
```

