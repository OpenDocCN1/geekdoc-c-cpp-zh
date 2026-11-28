
## Do... While 循环

do... while 循环与 for 循环甚至 while 循环略有不同。for 和 while 都在循环开始处（或循环顶部，如果您愿意）设置并检查条件的状态。然而，do... while 循环与 while 循环类似，但它是在循环底部检查条件。

### DO 循环

do... while 循环的好处在于它保证至少运行一次。它的结构是：do，后跟语句，while 条件为真。其工作原理如下。

- **步骤 1** 首先新建一个空白 C++ 文件并输入标准头文件：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_129_0.png)

- **步骤 2** 从简单的数字计数开始：

```
{
int num = 1;
do
{
cout << "Number: " << num << endl;
num = num + 1;
}
while (num < 30 );
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_129_2.png)

- **步骤 3** 现在，让我们来看看 do... while 循环的结构。首先创建一个名为 num 的整数，值为 1。现在 do... while 循环开始。循环体内的代码至少执行一次，然后检查条件是真还是假。

![](img/b81521b57a17d06e8550659ac0dc5b51_129_1.png)

- **步骤 4** 如果条件为真，则执行循环。此过程持续到条件为假。当条件表达为假时，循环终止，代码继续。这意味着您可以创建一个循环，其中代码会一直运行，直到用户输入某个字符。

![](img/b81521b57a17d06e8550659ac0dc5b51_129_3.png)

- **步骤 5** 如果您希望代码累加用户输入的数字，直到用户输入零：

```
{
float number, sum = 0.0;
cout << "***** Program to execute a Do... While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n---------------------------------------\n" << endl;

do {
cout<<"\nPlease enter a number: ";
cin>>number;
sum += number;
}
while(number != 0.0);

cout<<"Total sum of all numbers: " << sum;
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_130_0.png)

- **步骤 6** 步骤 5 中的代码工作原理如下：分配了两个浮点变量 number 和 sum，值均为 0.0。为用户提供了一组简短说明，然后 do... while 循环开始。

```
float number, sum = 0.0;
cout << "***** Program to execute a Do... While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n---------------------------------------\n" << endl;
```

- **步骤 7** 在这里，do... while 循环要求用户输入一个数字，并将其分配给浮点变量 number。计算步骤使用第二个浮点变量 sum，每次用户输入新值时都会将 number 的值加到 sum 中。

```
do {
cout << "\nPlease enter a number: ";
cin >> number;
sum += number;
```

- **步骤 8** 最后，while 语句检查变量 number 的条件。如果用户输入了零，则循环终止；否则循环将无限继续。当用户最终输入零时，将显示 sum 的值，即用户所有输入的总值。然后循环和程序结束。

![](img/b81521b57a17d06e8550659ac0dc5b51_130_1.png)

- **步骤 9** 使用之前使用过的倒计时和“发射！”代码，do... while 循环将如下所示：

```
int a = 10;
do
{
cout << a << endl;
a = a - 1;
}
while ( a != 0 );

cout << "\nBlast Off!" << endl;
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_130_2.png)

- **步骤 10** 使用 do... while 循环的主要优势在于它是退出条件循环；而 while 循环是入口控制循环。因此，如果您的代码需要一个至少执行一次的循环（例如，检查游戏中的生命值），那么 do... while 循环是完美的。

![](img/b81521b57a17d06e8550659ac0dc5b51_130_3.png)

## If 语句

决策语句 'if' 可能是任何编程语言中最常用的语句之一，无论是 C++、Python、BASIC 还是其他语言。它代表代码中的一个分支点：如果某个条件为真，则执行此操作；如果为假，则执行那操作。

### 仅 IF

if 在其语句中使用布尔表达式。如果布尔表达式为真，则执行语句中的代码。否则，则执行语句后的代码。

- **步骤 1** 首先，像往常一样创建一个新的 C++ 文件并输入相关的标准头文件：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

- **步骤 2** 使用基于数字的条件时，对 if 的解释最为清晰：

```
{
int num = 1;
if ( num < 30 )
{
cout << "The number is less than 30." << endl;
}
cout << "Value of number is: " << num << endl;
return 0;
}
```

- **步骤 3** 这里发生了什么？首先，创建了一个名为 num 的整数并赋值为 1。接下来是 if 语句，在此示例中，我们指示代码：如果条件（即 num 的值）小于 30，则应执行花括号内的代码。

```
int num = 1; // Create integer called num with value of 1
if ( num < 30 ) // IF value of num is less than 30...
cout << "The number is less than 30." << endl; // Then this output is displayed
```

- **步骤 4** 第二个 cout 语句显示 num 的当前值，程序安全终止。如果将 num 的初始值从 1 改为 31，很容易看出 if 语句的工作原理。

```
#include <iostream>
using namespace std;
int main ()
{
int num = 1; // Create integer called num with value of 1
if ( num < 30 ) // IF value of num is less than 30...
{
cout << "The number is less than 30." << endl; // Then this output is displayed
}
cout << "Value of number is: " << num << endl; // This line displays the current value of num
return 0;
}
```

```
#include <iostream>
using namespace std;
int main ()
{
int num = 31; // Change the value of num
if ( num < 30 ) // IF value of num is less than 30...
{
cout << "The number is less than 30." << endl; // Then this output is displayed
}
cout << "Value of number is: " << num << endl; // This line displays the current value of num
return 0;
}
```

- **步骤 5** 当将值更改为 30 以上的任何值，然后构建并运行代码时，您可以看到输出到屏幕的唯一一行是第二个 cout 语句，显示 num 的当前值。这是因为初始 if 语句为假，因此它忽略了花括号内的代码。

![](img/b81521b57a17d06e8550659ac0dc5b51_132_0.png)

- **步骤 6** 您可以在 do... while 循环中包含 if 语句。例如：

```
{
    float temp;

    do
    {
        cout << "\nEnter the temperature (or -10000 to exit): " << endl;
        cin >> temp;
        if (temp <= 0 )
        {
            cout << "\nBrrrr, it's really cold!" << endl;
        }
        if (temp > 0 )
        {
            cout << "\nAt least it's not freezing!" << endl;
        }
    } while ( temp != -10000 );

    cout << "\nGood bye\n" << endl;

    return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_132_1.png)

- **步骤 7** 步骤 6 中的代码简单但有效。首先我们创建了一个名为 temp 的浮点数，然后是一个 do... while 循环，要求用户输入当前温度。

![](img/b81521b57a17d06e8550659ac0dc5b51_132_2.png)

- **步骤 8** 第一个 if 语句检查用户输入的值是否小于或等于零。如果是，则输出 'Brrrr, 真的很冷！'。否则，如果输入大于零，代码将输出 '至少还没结冰！'。

![](img/b81521b57a17d06e8550659ac0dc5b51_132_3.png)

- **步骤 9** 最后，如果用户输入 -10000，这是一个不可能的低温，因此是不现实的值，do... while 循环终止，屏幕上会显示友好的 '再见'。

![](img/b81521b57a17d06e8550659ac0dc5b51_132_4.png)

- **步骤 10** 正确使用 if 非常强大。只需记住，如果条件为真，则代码执行花括号内的内容。否则，它会继续执行。看看您还可以使用 if 和循环组合想出什么。

![](img/b81521b57a17d06e8550659ac0dc5b51_132_5.png)
