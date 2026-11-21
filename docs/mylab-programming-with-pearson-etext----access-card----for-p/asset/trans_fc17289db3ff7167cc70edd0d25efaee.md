

按引用传递的参数不仅限于 void 函数。你也可以在返回值的函数中使用它们。因此，带有按引用传递参数的函数既可以改变作为实参传入的变量的值，也可以返回一个值。

## 编程提示 应使用哪种参数

![](img/5a11fc34633840a56950175c34ea4b9c_299_0.png)

显示 5.6 说明了编译器对待按值传递和按引用传递形式参数的差异。参数 par1_value 和 par2_ref 都在函数定义体内被赋值。但由于它们是不同种类的参数，两种情况下的效果不同。

par1_value 是按值传递的参数，因此它是一个局部变量。当函数按以下方式调用时：

```
do_stuff(n1, n2);
```

局部变量 par1_value 被初始化为 n1 的值。也就是说，局部变量 par1_value 被初始化为 1，随后变量 n1 被函数忽略。如示例对话所示，形式参数 par1_value（即局部变量）在函数体中被设置为 111，该值输出到屏幕。然而，实参 n1 的值未被更改。如示例对话所示，n1 保留了其值 1。

## 显示 5.6 比较参数传递机制（第 1 部分，共 2 部分）

```
1 //Illustrates the difference between a call-by-value
2 //parameter and a call-by-reference parameter.
3 #include <iostream>
4
5 void do_stuff(int par1_value, int& par2_ref);
6 //par1_value is a call-by-value formal parameter and
7 //par2_ref is a call-by-reference formal parameter.
8
9 int main( )
10 {
11     using namespace std;
12     int n1, n2;
13
14     n1 = 1;
15     n2 = 2;
16     do_stuff(n1, n2);
17     cout << "n1 after function call = " << n1 << endl;
18     cout << "n2 after function call = " << n2 << endl;
19     return 0;
20 }
21 void do_stuff(int par1_value, int& par2_ref)
22 {
23     using namespace std;
```

## 显示 5.6 比较参数传递机制（第 2 部分，共 2 部分）

```
24     par1_value = 111;
25     cout << "par1_value in function call = "
26         << par1_value << endl;
27     par2_ref = 222;
28     cout << "par2_ref in function call = "
29         << par2_ref << endl;
30  }
```

## 示例对话

```
par1_value in function call = 111
par2_ref in function call = 222
n1 after function call = 1
n2 after function call = 222
```

另一方面，par2_ref 是按引用传递的参数。当函数被调用时，变量实参 n2（而不仅仅是它的值）被替换为形式参数 par2_ref。因此，当执行以下代码时：
par2_ref = 222;
这与执行以下代码相同：
n2 = 222;

因此，当函数体执行时，变量 n2 的值被更改，正如对话所示，函数调用将 n2 的值从 2 更改为 222。

如果牢记显示 5.6 的教训，决定使用哪种参数传递机制就很容易。如果你希望函数改变变量的值，那么相应的形式参数必须是按引用传递的形式参数，并且必须用与符号 & 标记。在所有其他情况下，你可以使用按值传递的形式参数。

## 陷阱 无意的局部变量

如果你希望函数改变变量的值，相应的形式参数必须是按引用传递的参数，并且其类型后必须附加与符号 &。如果你粗心地省略了与符号，函数将拥有一个按值传递的参数，而你本意是拥有一个按引用传递的参数，当程序运行时，你会发现函数调用没有改变相应实参的值。这是因为按值传递的形式参数是一个局部变量，因此如果在函数中更改了它的值，那么与任何局部变量一样，该更改在函数体外没有效果。这是一个逻辑错误，可能非常难以发现，因为它看起来是正确的。

例如，显示 5.7 中的程序与显示 5.4 中的程序相同，只是函数 swap_values 中错误地省略了与符号。结果，形式参数 variable1 和 variable2 是局部变量。实参变量 first_num 和 second_num 永远不会被替换为 variable1 和 variable2；相反，variable1 和 variable2 被初始化为 first_num 和 second_num 的值。然后，variable1 和 variable2 的值被互换，但 first_num 和 second_num 的值保持不变。省略两个与符号使程序完全错误，但它看起来几乎与正确程序相同，并且会在没有任何错误消息的情况下编译和运行。

## 显示 5.7 无意的局部变量

```cpp
//Program to demonstrate call-by-reference parameters.
#include <iostream>
void get_numbers(int& input1, int& input2);
//Reads two integers from the keyboard.
void swap_values(int variable1, int variable2); //forgot the & here
//Interchanges the values of variable1 and variable2.
void show_results(int output1, int output2);
//Shows the values of variable1 and variable2, in that order.
int main( )
{
    int first_num, second_num;
    get_numbers(first_num, second_num);
    swap_values(first_num, second_num);
    show_results(first_num, second_num);
    return 0;
}
void swap_values(int variable1, int variable2) //forgot the & here
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
//The definitions of get_numbers and
//show_results are the same as in Display 5.4.
```

> **示例对话**
> 输入两个整数：5 10
> 逆序输出数字为：5 10

## 自测练习

- 7. 以下程序的输出是什么？

```
#include <iostream>
void Figure_me_out(int& x, int y, int& z);
int main()
{
    using namespace std;
    int a, b, c;
    a = 10;
    b = 20;
    c = 30;
    Figure_me_out(a, b, c);
    cout << "a = " << a << " b = " << b << " c = " << c << endl;
    return 0;
}

void Figure_me_out(int& x, int y, int& z)
{
    using namespace std;
    cout << x << " " << y << " " << z << endl;
    x = 1;
    y = 2;
    z = 3;
    cout << x << " " << y << " " << z << endl;
}
```

- 8. 如果从 swap_values 的函数声明和函数头的第一个参数中省略与符号 &，显示 5.4 中程序的输出会是什么？第二个参数的与符号未被移除。

- 9. 如果将函数 do_stuff 的函数声明更改为以下内容，并相应更改函数头，使形式参数 par2_ref 更改为按值传递参数，那么显示 5.6 中程序的输出会是什么：
void do_stuff(int par1_value, int par2_ref);

- 10. 编写一个名为 zero_both 的 void 函数定义，该函数有两个引用参数，均为 int 类型的变量，并将两个变量的值都设置为 0。

- 11. 编写一个名为 add_tax 的 void 函数定义。函数 add_tax 有两个形式参数：tax_rate，即以百分比表示的销售税金额；cost，即税前商品成本。该函数更改 cost 的值，使其包含销售税。

- 12. 返回值的函数可以有按引用传递的参数吗？函数可以同时拥有按值传递和按引用传递的参数吗？

## 5.3 使用过程抽象

> > 我的记忆力很差，以至于很多时候我都忘记自己的名字！
> > 米格尔·德·塞万提斯·萨维德拉，《唐吉诃德》

回顾一下，过程抽象原则指出，函数应设计为可以作为黑盒使用。为了有效地使用函数，程序员只需要知道函数声明以及说明函数功能的随附注释。程序员不需要知道函数体中包含的任何细节。在本节中，我们将更详细地讨论若干与此原则相关的主题。

### 函数调用函数

函数体可能包含对另一个函数的调用。这类函数调用的情况与调用出现在程序的 main 函数中时完全相同；唯一的限制是函数声明应出现在函数被使用之前。如果你像我们一直做的那样设置程序，这将自动发生，因为所有函数声明都在 main 函数之前，所有函数定义都在 main 函数之后。虽然你可以在另一个函数的定义中包含函数调用，但不能将一个函数的定义放在另一个函数定义的函数体内。

显示 5.8 展示了显示 5.4 中所示程序的增强版本。显示 5.4 中的程序总是反转变量 first_num 和 second_num。显示 5.8 中的程序只在某些时候反转这些变量。显示 5.8 中的程序使用函数 order 来重新排序这些变量中的值，以确保

```
first_num <= second_num
```

如果此条件已经为真，则不对变量 first_num 和 second_num 进行任何操作。但是，如果 first_num 大于 second_num，则会调用函数 swap_values 来互换这两个变量的值。这种顺序测试和变量值交换都在函数 order 的函数体内进行。因此，函数 swap_values 在函数 order 的函数体内被调用。这不会带来特殊问题。使用过程抽象原则，我们将函数 swap_values 视为执行一个动作（即互换两个变量的值）；无论在哪里发生，这个动作都是相同的。

