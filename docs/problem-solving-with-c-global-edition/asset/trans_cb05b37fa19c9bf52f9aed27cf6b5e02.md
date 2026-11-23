

按引用传递的参数不仅限于 `void` 函数。你也可以在返回值的函数中使用它们。因此，带有按引用传递参数的函数既可以改变作为参数传入的变量的值，也可以返回一个值。

### 编程提示 应使用哪种参数

显示 5.6 说明了编译器对待按值传递和按引用传递形式参数的差异。参数 `par1_value` 和 `par2_ref` 都在函数定义体内被赋值。但由于它们是不同种类的参数，两种情况下的效果不同。

`par1_value` 是按值传递参数，因此它是一个局部变量。当函数如下调用时：`do_stuff(n1, n2);` 局部变量 `par1_value` 被初始化为 `n1` 的值。也就是说，局部变量 `par1_value` 被初始化为 1，随后变量 `n1` 被函数忽略。如示例对话所示，形式参数 `par1_value`（即局部变量）在函数体中被设置为 111，该值被输出到屏幕。然而，参数 `n1` 的值未被更改。如示例对话所示，`n1` 保留了其值 1。

### 显示 5.6 比较参数传递机制（第 1 部分，共 2 部分）

```
//Illustrates the difference between a call-by-value
//parameter and a call-by-reference parameter.
#include <iostream>
void do_stuff(int par1_value, int& par2_ref);
//par1_value is a call-by-value formal parameter and
//par2_ref is a call-by-reference formal parameter.
int main()
{
    using namespace std;
    int n1, n2;
    n1 = 1;
    n2 = 2;
    do_stuff(n1, n2);
    cout << "n1 after function call = " << n1 << endl;
    cout << "n2 after function call = " << n2 << endl;
    return 0;
}
void do_stuff(int par1_value, int& par2_ref)
{
    using namespace std;
```

### 显示 5.6 比较参数传递机制（第 2 部分，共 2 部分）

```
22	par1_value = 111;
23	cout << "par1_value in function call = "
24		<< par1_value << endl;
25	par2_ref = 222;
26	cout << "par2_ref in function call = "
27		<< par2_ref << endl;
28	}
```

### 示例对话

```
par1_value in function call = 111
par2_ref in function call = 222
n1 after function call = 1
n2 after function call = 222
```

另一方面，`par2_ref` 是按引用传递参数。当函数被调用时，变量参数 `n2`（而非仅其值）被替换为形式参数 `par2_ref`。因此，当执行以下代码时：

```
par2_ref = 222;
```

这等同于执行以下代码：

```
n2 = 222;
```

因此，当函数体执行时，变量 `n2` 的值被更改，正如对话所示，函数调用将 `n2` 的值从 2 更改为 222。

如果牢记显示 5.6 的教训，决定使用哪种参数机制就很容易。如果你希望函数改变变量的值，则相应的形式参数必须是按引用传递的形式参数，并且必须用与符号 `&` 标记。在所有其他情况下，你可以使用按值传递的形式参数。

### 陷阱 无意的局部变量

如果你希望函数改变变量的值，则相应的形式参数必须是按引用传递参数，并且其类型必须附加与符号 `&`。如果你粗心地省略了与符号，函数将拥有一个按值传递参数，而你本意是拥有一个按引用传递参数，当程序运行时，你会发现函数调用没有改变相应参数的值。这是因为按值传递的形式参数是一个局部变量，因此如果在函数中更改了它的值，那么与任何局部变量一样，该更改在函数体外无效。这是一个逻辑错误，可能非常难以发现，因为它看起来是正确的。

例如，显示 5.7 中的程序与显示 5.4 中的程序相同，只是函数 `swap_values` 中错误地省略了与符号。结果，形式参数 `variable1` 和 `variable2` 是局部变量。参数变量 `first_num` 和 `second_num` 永远不会替换 `variable1` 和 `variable2`；相反，`variable1` 和 `variable2` 被初始化为 `first_num` 和 `second_num` 的值。然后，`variable1` 和 `variable2` 的值被互换，但 `first_num` 和 `second_num` 的值保持不变。省略两个与符号使程序完全错误，但它看起来几乎与正确程序相同，并且可以在没有任何错误消息的情况下编译和运行。

### 显示 5.7 无意的局部变量

```
1 //Program to demonstrate call-by-reference parameters.
2 #include <iostream>
3 void get_numbers(int& input1, int& input2);
4 //Reads two integers from the keyboard. forgot the & here
5 void swap_values(int variable1, int variable2);
6 //Interchanges the values of variable1 and variable2.
7 void show_results(int output1, int output2);
8 //Shows the values of variable1 and variable2, in that order.
9 int main()
10 {
11 int first_num, second_num;
12 get_numbers(first_num, second_num);
13 swap_values(first_num, second_num);
14 show_results(first_num, second_num);
15 return 0;
16 }
17 void swap_values(int variable1, int variable2) // forgot the & here
18 {
19 int temp;
20 temp = variable1; // inadvertent local variables
21 variable1 = variable2;
22 variable2 = temp;
23 }
24 //The definitions of get_numbers and show_results are the same as in Display 5.4.
```

### 示例对话

```
Enter two integers: 5 10
In reverse order the numbers are: 5 10
```

## 自我测试练习

- 7. 以下程序的输出是什么？

```
#include <iostream>
void figure_me_out(int& x, int y, int& z);
int main()
{
    using namespace std;
    int a, b, c;
    a = 10;
    b = 20;
    c = 30;
    figure_me_out(a, b, c);
    cout << a << " " << b << " " << c;
    return 0;
}

void figure_me_out(int& x, int y, int& z)
{
    using namespace std;
    cout << x << " " << y << " " << z << endl;
    x = 1;
    y = 2;
    z = 3;
    cout << x << " " << y << " " << z << endl;
}
```

- 8. 如果从 `swap_values` 的函数声明和函数定义头中省略第一个参数的与符号 `&`，显示 5.4 中程序的输出会是什么？第二个参数的与符号未被移除。

- 9. 如果将函数 `do_stuff` 的函数声明更改为以下内容，并相应更改函数定义头，使形式参数 `par2_ref` 更改为按值传递参数，显示 5.6 中程序的输出会是什么：

`void do_stuff(int par1_value, int par2_ref);`

- 10. 编写一个名为 `zero_both` 的 `void` 函数定义，该函数有两个引用参数，均为 `int` 类型变量，并将两个变量的值都设置为 0。

- 11. 编写一个名为 `add_tax` 的 `void` 函数定义。函数 `add_tax` 有两个形式参数：`tax_rate`，即以百分比表示的销售税金额；以及 `cost`，即税前商品成本。该函数更改 `cost` 的值，使其包含销售税。

- 12. 返回值的函数可以有按引用传递参数吗？函数可以同时拥有按值传递和按引用传递参数吗？

## 5.3 使用过程抽象

> _“我的记忆力非常糟糕，以至于很多时候我都会忘记自己的名字！”_
> 米格尔·德·塞万提斯·萨维德拉，《唐·吉诃德》

回顾一下，过程抽象原则指出，函数应设计为可以作为黑盒使用。为了有效地使用函数，程序员只需要知道函数声明和说明函数功能的随附注释。程序员不需要知道函数体中包含的任何细节。在本节中，我们将详细讨论若干涉及这一原则的主题。

### 函数调用函数

函数体可以包含对另一个函数的调用。此类函数调用的情况与调用发生在程序主函数中时完全相同；唯一的限制是函数声明应出现在函数使用之前。如果你像我们一直做的那样设置程序，这将自动发生，因为所有函数声明都在主函数之前，所有函数定义都在主函数之后。虽然你可以在另一个函数的定义中包含函数调用，但不能将一个函数的定义放在另一个函数定义的函数体内。

显示 5.8 展示了显示 5.4 中所示程序的增强版本。显示 5.4 中的程序始终反转变量 `first_num` 和 `second_num` 的值。显示 5.8 中的程序仅在某些时候反转这些变量。显示 5.8 中的程序使用函数 `order` 重新排序这些变量中的值，以确保

```
first_num <= second_num
```

如果此条件已经为真，则不对变量 `first_num` 和 `second_num` 执行任何操作。但是，如果 `first_num` 大于 `second_num`，则会调用函数 `swap_values` 来互换这两个变量的值。这种顺序测试和变量值交换都在函数 `order` 的函数体内进行。因此，函数 `swap_values` 在函数 `order` 的函数体内被调用。这不会带来特殊问题。使用过程抽象原则，我们将函数 `swap_values` 视为执行一个动作（即互换两个变量的值）；无论在哪里发生，这个动作都是相同的。

