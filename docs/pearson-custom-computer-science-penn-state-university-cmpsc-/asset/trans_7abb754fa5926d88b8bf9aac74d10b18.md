

因此，表达式

```
*stPtr->testScores
```

与

```
(*stPtr).testScores
```

相同。最后这个表达式的笨拙性表明了 -> 运算符的必要性。表 3 列出了一些使用 *、-> 和 . 运算符的表达式，并描述了每个表达式引用的内容。

| Expression | Description |
|---|---|
| s->m | s 是结构指针，m 是成员。此表达式访问 s 指向的结构的 m 成员。 |
| *a.p | a 是结构变量，p 是指针成员。此表达式解引用 p 指向的值。 |
| (*s).m | s 是结构指针，m 是成员。* 运算符解引用 s，使表达式访问 s 指向的结构的 m 成员。此表达式与 s->m 相同。 |
| *s->p | s 是结构指针，p 是 s 指向的结构的指针成员。此表达式访问 p 指向的值。（-> 运算符解引用 s，* 运算符解引用 p。） |
| *(*s).p | s 是结构指针，p 是 s 指向的结构的指针成员。此表达式访问 p 指向的值。(*s) 解引用 s，最外层的 * 运算符解引用 p。表达式 *s->p 等效。 |

## 检查点

假设问题 11–15 存在以下结构声明：

```
struct Rectangle
{
 int length;
 int width;
};
```

- 11. 编写一个函数，接受一个 Rectangle 结构作为其参数，并在屏幕上显示结构的内容。

- 12. 编写一个函数，使用 Rectangle 结构引用变量作为其参数，并将用户的输入存储在结构的成员中。

- 13. 编写一个返回 Rectangle 结构的函数。该函数应在返回结构之前将用户的输入存储在结构的成员中。

- 14. 编写指向 Rectangle 结构的指针的定义。

- 15. 假设 rptr 是指向 Rectangle 结构的指针。以下表达式中，A、B 或 C 哪个与下列表达式等价：
  rptr->width
  A) *rptr.width
  B) (*rptr).width
  C) rptr.(*width)

## 11 联合体

概念：联合体类似于结构，区别在于所有成员占据相同的内存区域。

在几乎所有方面，联合体都与结构相似。区别在于联合体的所有成员使用相同的内存区域，因此同一时间只能使用一个成员。联合体可能用于这样的应用程序：程序需要处理两个或多个值（不同数据类型），但同一时间只需要使用其中一个值。联合体通过将所有成员存储在相同的内存位置来节省内存。

联合体的声明与结构类似，只是使用关键字 union 而不是 struct。以下是一个示例：

```
union PaySource
{
    short hours;
    float sales;
};
```

然后可以定义上述数据类型的联合体变量，如下所示：

```
PaySource employee1;
```

此处定义的 PaySource 联合体变量有两个成员：hours（short 类型）和 sales（float 类型）。整个变量只占用与最大成员（在此例中为 float）相同大小的内存。该变量在典型 PC 上的存储方式如图 5 所示。

图 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_631_0.png)

如图 5 所示，联合体在典型 PC 上占用四个字节。它可以存储 short 或 float，具体取决于使用哪个成员。当向 sales 成员存储值时，需要全部四个字节来保存数据。然而，当向 hours 成员存储值时，只使用前两个字节。显然，两个成员不能同时保存值。程序 9 演示了此联合体。

## 程序 9

```
// This program demonstrates a union.
#include <iostream>
#include <iomanip>
using namespace std;

union PaySource
{
   int hours;     // Hours worked
   float sales;   // Amount of sales
};

int main()
{
   PaySource employee1;   // Define a union variable
   char payType;          // To hold the pay type
   float payRate;         // Hourly pay rate
   float grossPay;        // Gross pay

   cout << fixed << showpoint << setprecision(2);
   cout << "This program calculates either hourly wages or\n";
   cout << "sales commission.\n";

   // Get the pay type, hourly or commission.
   cout << "Enter H for hourly wages or C for commission: ";
   cin >> payType;

   // Determine the gross pay, depending on the pay type.
   if (payType == 'H' || payType == 'h')
   {
      // This is an hourly paid employee. Get the
      // pay rate and hours worked.
      cout << "What is the hourly pay rate? ";
      cin >> payRate;
      cout << "How many hours were worked? ";
      cin >> employee1.hours;

      // Calculate and display the gross pay.
      grossPay = employee1.hours * payRate;
      cout << "Gross pay: $" << grossPay << endl;
   }
   else if (payType == 'C' || payType == 'c')
   {
      // This is a commission-paid employee. Get the
      // amount of sales.
      cout << "What are the total sales for this employee? ";
      cin >> employee1.sales;

      // Calculate and display the gross pay.
      grossPay = employee1.sales * 0.10;
      cout << "Gross pay: $" << grossPay << endl;
   }
}
```

（程序继续）

## 程序 9（续）

```
52	else
53	{
54		// The user made an invalid selection.
55		cout << payType << " is not a valid selection.\n";
56	}
57	}
```

### 程序输出（示例输入以粗体显示）

此程序计算时薪或销售佣金。
输入 H 表示时薪或 C 表示佣金：C [Enter]
该员工的总销售额是多少？5000 [Enter]
总工资：$500.00

### 程序输出（不同示例输入以粗体显示）

此程序计算时薪或销售佣金。
输入 H 表示时薪或 C 表示佣金：H [Enter]
时薪是多少？20 [Enter]
工作了多少小时？40 [Enter]
总工资：$800.00

您已了解的关于结构的其他所有内容也都适用于联合体。例如，可以定义联合体数组。联合体可以作为参数传递给函数，也可以从函数返回。可以定义指向联合体的指针，并可以使用 -> 运算符访问指针引用的联合体成员。

### 匿名联合体

匿名联合体的成员有名称，但联合体本身没有名称。以下是匿名联合体声明的一般格式：

```
union
{
	member declaration;
	...
};
```

匿名联合体声明实际上在内存中创建成员变量，因此无需单独定义联合体变量。匿名联合体使用简单，因为成员可以不使用点运算符来访问。程序 10 是程序 9 的修改版，演示了匿名联合体的用法。

## 程序 10

```
1	// This program demonstrates an anonymous union.
2	#include <iostream>
3	#include <iomanip>
4	using namespace std;

int main()
{
    union
    { // Anonymous union
        int hours;
        float sales;
    };
    char payType; // To hold the pay type
    float payRate; // Hourly pay rate
    float grossPay; // Gross pay
    cout << fixed << showpoint << setprecision(2);
    cout << "This program calculates either hourly wages or\n";
    cout << "sales commission.\n";
    // Get the pay type, hourly or commission.
    cout << "Enter H for hourly wages or C for commission: ";
    cin >> payType;
    // Determine the gross pay, depending on the pay type.
    if (payType == 'H' || payType == 'h')
    {
        // This is an hourly paid employee. Get the
        // pay rate and hours worked.
        cout << "What is the hourly pay rate? ";
        cin >> payRate;
        cout << "How many hours were worked? ";
        cin >> hours; // Anonymous union member
        // Calculate and display the gross pay.
        grossPay = hours * payRate;
        cout << "Gross pay: $ " << grossPay << endl;
    }
    else if (payType == 'C' || payType == 'c')
    {
        // This is a commission-paid employee. Get the
        // amount of sales.
        cout << "What are the total sales for this employee? ";
        cin >> sales; // Anonymous union member
        // Calculate and display the gross pay.
        grossPay = sales * 0.10;
        cout << "Gross pay: $ " << grossPay << endl;
    }
    else
    {
        // The user made an invalid selection.
        cout << payType << " is not a valid selection.\n";
    }
    return 0;
}
```

（程序输出继续）

