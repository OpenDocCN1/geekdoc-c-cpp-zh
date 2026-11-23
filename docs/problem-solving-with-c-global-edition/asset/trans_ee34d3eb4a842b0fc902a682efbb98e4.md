

请注意，常量后面跟着一个冒号。还要注意，你不能有两个带有相同常量值的case出现，因为那将是一条歧义指令。

break语句由关键字break后跟一个分号组成。当计算机执行case标签后面的语句时，它会一直执行直到遇到break语句。当计算机遇到break语句时，switch语句结束。如果你省略了break语句，那么在执行完一个case的代码后，计算机将继续执行下一个case的代码。

请注意，你可以为同一段代码设置两个case标签。在显示3.6中的switch语句中，值'D'和'F'采取相同的操作。此技术也可用于同时允许大写和小写字母。例如，要在显示3.6的程序中同时允许小写'a'和大写'A'，你可以将

```
case 'A':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

替换为以下内容：

```
case 'A':
case 'a':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

当然，其他所有字母都可以这样做。

如果没有任何case标签的常量与控制表达式的值匹配，则执行default标签后面的语句。你不需要有default部分。如果没有default部分，并且未找到控制表达式值的匹配项，则执行switch语句时什么也不会发生。但是，始终设置default部分是最安全的。如果你认为你的case标签列出了所有可能的结果，则可以在default部分放置一条错误消息。我们在显示3.6中就是这样做的。

![](img/c90b04008604404dac5baf37159858ca_162_0.png)

```
case Constant_2:
    Statement_Sequence_2
    break;
.
.
.
case Constant_n:
    Statement_Sequence_n
    break;
default:
    Default_Statement_Sequence
}
```

## 示例

```
int vehicle_class;
cout << "Enter vehicle class: ";
cin >> vehicle_class;

switch (vehicle_class)
{
    case 1:
        cout << "Passenger car. ";
        toll = 0.50;    // If you forget this break,
                        // then passenger cars will
                        // pay $1.50.
        break;
    case 2:
        cout << "Bus. ";
        toll = 1.50;
        break;
    case 3:
        cout << "Truck. ";
        toll = 2.00;
        break;
    default:
        cout << "Unknown vehicle class!";
}
```

## 陷阱：在switch语句中忘记break

如果你在switch语句中忘记了break，编译器不会发出错误消息。你会写出一个语法正确的switch语句，但它不会按你的预期运行。考虑标题为“switch语句”的方框中的switch语句。如果省略了break语句，如箭头所示，那么当变量vehicle_class的值为1时，标记为case 1:的case将按预期执行，但随后计算机将继续执行下一个case。这将产生令人困惑的输出，先说车辆是乘用车，随后又说它是公共汽车；此外，toll的最终值将是1.50，而不是应有的0.50。当计算机开始执行一个case时，它不会停止，直到遇到break或switch语句的结束。

## 使用switch语句实现菜单

多分支if-else语句比switch语句更通用，你可以在任何可以使用switch语句的地方使用多分支if-else语句。但是，有时switch语句更清晰。例如，switch语句非常适合实现菜单。

## 显示3.7 菜单（第1部分，共2部分）

```cpp
//Program to give out homework assignment information.
#include <iostream>
using namespace std;

int main( )
{
   int choice;

   do
   {
      cout << endl
           << "Choose 1 to see the next homework assignment.\n"
           << "Choose 2 for your grade on the last assignment.\n"
           << "Choose 3 for assignment hints.\n"
           << "Choose 4 to exit this program.\n"
           << "Enter your choice and press Return: ";
      cin >> choice;

   switch(choice)
   {
      case 1:
         //code to display the next assignment on screen would go here.
         break;
      case 2:
         //code to ask for a student number and give the corresponding
         //grade would go here.
         break;
      case 3:
         //code to display a hint for the current assignment would go
//here.
break;
case 4:
    cout << "End of Program.\n";
    break;
default:
    cout << "Not a valid choice.\n"
         << "Choose again.\n";
}
} while (choice != 4);

return 0;
}
```

## 示例对话

选择1以查看下一个作业。
选择2以查看上次作业的成绩。
选择3以获取作业提示。
选择4以退出本程序。
输入你的选择并按回车键：3

作业提示：
分析问题。
用伪代码编写算法。
将伪代码翻译成C++程序。

选择1以查看下一个作业。
选择2以查看上次作业的成绩。
选择3以获取作业提示。
选择4以退出本程序。
输入你的选择并按回车键：4
程序结束。

确切的输出将取决于插入到switch语句中的代码。

餐厅里的菜单为顾客提供一系列可供选择的选项。计算机程序中的菜单也是如此：它在屏幕上显示一系列可供用户选择的选项。显示3.7展示了一个旨在向学生提供作业信息的程序的轮廓。该程序使用菜单让学生选择想要查看的信息。实现菜单操作的一种更易读的方法是通过函数。函数将在第4章中讨论。

## 块

switch语句或if-else语句的每个分支都是一个独立的子任务。如前面的编程提示所示，通常最好将每个分支的操作设为函数调用。这样，每个分支的子任务可以单独设计、编写和测试。另一方面，有时一个分支的操作非常简单，你可以直接将其设为复合语句。偶尔，你可能希望为这个复合语句提供自己的局部变量。例如，考虑显示3.8中的程序。它计算指定数量商品在给定价格下的最终账单。如果销售是批发交易，则不收取销售税（可能是因为税款将在商品转售给零售买家时支付）。但是，如果销售是零售交易，则必须添加销售税。使用if-else语句为批发和零售购买生成不同的计算。对于零售购买，计算使用一个名为subtotal的临时变量，因此该变量在if-else语句的该分支的复合语句中声明。

如显示3.8所示，变量subtotal在复合语句中声明。如果我们愿意，可以在声明它的复合语句之外使用变量名subtotal做其他用途。在复合语句内声明的变量是该复合语句的局部变量。局部变量在复合语句执行时创建，在复合语句完成时销毁。换句话说，局部变量仅存在于声明它们的复合语句内。在复合语句内，你可以使用在复合语句外声明的所有变量，以及在复合语句内声明的局部变量。

## 显示3.8 带有局部变量的块（第1部分，共2部分）

```
1 //Program to compute bill for either a wholesale or a retail purchase.
2 #include <iostream>
3 using namespace std;
4
5
6 int main()
7 {
8    const double TAX_RATE = 0.05; //5% sales tax
9    char sale_type;
10   int number;
11   double price, total;
12
13   cout << "Enter price $";
14   cin >> price;
```

