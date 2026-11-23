

## DISPLAY 5.5 按引用传递参数的行为（第 2 部分，共 2 部分）

```
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> first_num
    >> second_num;
}
```

当执行 cin 语句时，变量 first_num 和 second_num 的值将被设置为从键盘输入的值。（如果对话如 Display 5.4 所示，则 first_num 的值被设置为 5，second_num 的值被设置为 10。）

当函数调用结束时，变量 first_num 和 second_num 保留由函数体中的 cin 语句赋予它们的值。（如果对话如 Display 5.4 所示，则在函数调用结束时，first_num 的值为 5，second_num 的值为 10。）

输入的数字将存储在名为 input1 的变量中——也许是因为第二个数字会先被处理，或者因为它是更重要的数字。现在，假设你的程序主体中声明的变量 input1 和 input2 已被分配了内存位置 1014 和 1016。函数调用可能如下所示：

```
int input1, input2;
get_numbers(input2, input1);
```

在这种情况下，如果你说“input1”，我们不知道你是指你的程序主体中声明的名为 input1 的变量，还是指形式参数 input1。但是，如果你的程序主体中声明的变量 input1 被分配了内存位置 1014，那么短语“内存位置 1014 处的变量”就是明确的。让我们在此情况下详细了解替换机制。

在此次调用中，对应形式参数 input1 的实参是变量 input2，对应形式参数 input2 的实参是变量 input1。这对我们来说可能令人困惑，但对计算机来说完全没有问题，因为计算机从不实际“用 input2 替换 input1”或“用 input1 替换 input2”。计算机仅处理内存位置。计算机用“内存位置 1016 处的变量”替换形式参数 input1，用“内存位置 1014 处的变量”替换形式参数 input2。

## 编程示例 swap_values 函数

Display 5.4 中定义的函数 swap_values 交换两个变量中存储的值。该函数的描述由以下函数声明及其伴随注释给出：

```
void swap_values(int& variable1, int& variable2);
//Interchanges the values of variable1 and variable2.
```

为了了解该函数的工作原理，假设变量 first_num 的值为 5，变量 second_num 的值为 10，并考虑以下函数调用：

```
swap_values(first_num, second_num);
```

此次函数调用后，first_num 的值将为 10，second_num 的值将为 5。

如 Display 5.4 所示，函数 swap_values 的定义使用了一个名为 temp 的局部变量。需要这个局部变量。你可能会想函数定义可以简化为以下形式：

```
void swap_values(int& variable1, int& variable2)
{
    variable1 = variable2;
    variable2 = variable1;    This does not work!
}
```

为了看出这种替代定义无法工作，请考虑使用此定义和以下函数调用会发生什么：

```
swap_values(first_num, second_num);
```

变量 first_num 和 second_num 被替换为形式参数 variable1 和 variable2，因此，使用这个错误的函数定义时，函数调用等效于以下内容：

```
first_num = second_num;
second_num = first_num;
```

这段代码无法产生所需的结果。first_num 的值被设置为等于 second_num 的值，这本应如此。但随后，second_num 的值被设置为等于已更改的 first_num 的值，而该值现在是 second_num 的原始值。因此，second_num 的值根本没有改变。（如果这不清楚，请使用 first_num 和 second_num 的具体值逐步演示。）该函数需要做的是保存 first_num 的原始值，以免该值丢失。正确函数定义中的局部变量 temp 正是为此而使用。那个正确的定义就是 Display 5.4 中的定义。当使用该正确版本并以 first_num 和 second_num 作为实参调用函数时，函数调用等效于以下能正确工作的代码：

```
temp = first_num;
first_num = second_num;
second_num = temp;
```

## 参数和实参

与参数和实参相关的所有不同术语都可能令人困惑。但是，如果你牢记几个简单的要点，就能轻松处理这些术语。

- 1. 函数的**形式参数**列在函数声明中，并在函数定义的函数体中使用。形式参数（任何类型）都是一种空白或占位符，在调用函数时会用某个内容填充它。

- 2. **实参**是用于填充形式参数的内容。当你编写函数调用时，实参列在函数名后面的括号中。执行函数调用时，实参会“代入”形式参数。

- 3. 术语**按值传递**和**按引用传递**是指“代入”过程中使用的机制。在**按值传递**方法中，只使用实参的值。在这种按值传递机制中，形式参数是一个局部变量，初始化为对应实参的值。在**按引用传递**机制中，实参是一个变量，并且使用整个变量。在按引用传递机制中，实参变量替换形式参数，因此对形式参数所做的任何更改实际上都是对实参变量的更改。

## 混合参数列表

形式参数是按值传递参数还是按引用传递参数，取决于其类型说明中是否带有 & 符号。如果存在 & 符号，则形式参数是按引用传递参数。如果形式参数没有关联的 & 符号，则它是按值传递参数。

在同一个函数中混合使用按值传递和按引用传递的形式参数是完全合法的。例如，以下函数声明中的第一个和最后一个形式参数是按引用传递形式参数，中间的一个是按值传递参数：

```
void good_stuff(int& par1, int par2, double& par3);
```

混合使用按引用传递和按值传递

按引用传递参数不仅限于 void 函数。你也可以在返回值的函数中使用它们。因此，带有按引用传递参数的函数既可以更改作为实参给出的变量的值，也可以返回一个值。

## 编程提示 使用哪种参数

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_296_0.png)

Display 5.6 说明了编译器如何处理按值传递和按引用传递形式参数之间的区别。参数 par1_value 和 par2_ref 都在函数定义的函数体中被赋值。但由于它们是不同类型的参数，两种情况下的效果不同。

par1_value 是一个按值传递参数，因此它是一个局部变量。当按以下方式调用函数时

```
do_stuff(n1, n2);
```

局部变量 par1_value 被初始化为 n1 的值。也就是说，局部变量 par1_value 被初始化为 1，然后变量 n1 被函数忽略。从示例对话中可以看到，形式参数 par1_value（即局部变量）在函数体中被设置为 111，并且该值被输出到屏幕。但是，实参 n1 的值没有改变。如示例对话所示，n1 保留了其值 1。

## DISPLAY 5.6 比较实参机制（第 1 部分，共 2 部分）

```
1 //Illustrates the difference between a call-by-value
2 //parameter and a call-by-reference parameter.
3 #include <iostream>
4 void do_stuff(int par1_value, int& par2_ref);
5 //par1_value is a call-by-value formal parameter and
6 //par2_ref is a call-by-reference formal parameter.
7 int main( )
8 {
9 using namespace std;
10 int n1, n2;
11
12 n1 = 1;
13 n2 = 2;
14 do_stuff(n1, n2);
15 cout << "n1 after function call1 = " << n1 << endl;
16 cout << "n2 after function call1 = " << n2 << endl;
17 return 0;
18 }
19 void do_stuff(int par1_value, int& par2_ref)
20 {
21 using namespace std;
```

