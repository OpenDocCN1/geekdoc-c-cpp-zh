
输出：
请输入对象1的数字
23
数字是 23
请输入对象2的数字
45
数字是 45
两数之和是 68

![](img/c847567204fa5bd1eb37c1263c328704_692_0.png)

图 15.3. 程序输出屏幕。

## 解释

函数

```cpp
void operator + (demo_sum temp)
{
    int x;
    x = num + temp.num;
    cout << "sum of two is " << x << endl;
}
```

重载二元 + 运算符，并接受 demo_sum 类类型的参数。在 main 中，语句 d1+d2; 在内部被解释为 d1.operator +(d2)，即 d1 调用该函数并将 d2 作为参数传递给这个重载的二元 + 运算符函数。在函数内部，num 属于对象 d1（调用函数的对象的成员可以在函数内部直接使用，无需通过对象名和点运算符，其他使用 this 指针的语法将在后面讨论），而 d2 被复制到 temp 对象，因此 temp.num 是 d2.num 的副本。该函数计算和并显示它。

/*程序：在同一程序中重载 + 和 - */
#include <iostream.h>
#include <conio.h>
class demo_sum_sub

```cpp
{
  private :
  int num;
  static int count1, count2;
  public :
  void input( )
  {
  cout << "Enter the number for object" << ++count1 << endl;
  cin >> num;
  }
demo_sum_sub operator +(demo_sum_sub temp)
{
  demo_sum_sub t;
  t.num = num + temp.num;
  return t;
}
demo_sum_sub operator -(demo_sum_sub temp)
{
  demo_sum_sub t;
  t.num = num - temp.num;
  return t;
}
void show( )
{
  cout << "The num for object" << ++count2 << " is " << num << endl;
  };
int demo_sum_sub :: count1;
int demo_sum_sub :: count2;
void main( )
{
  clrscr( );
  demo_sum_sub d1, d2, d3, d4;
  d1.input( );
  d2.input( );
  d3.input( );
  d1.show( );
  d2.show( );
  d3.show( );
  d4 = d1 + d2 - d3;
  d4.show();
  getch();
}
```

输出：
请输入对象1的数字
30
请输入对象2的数字
40
请输入对象3的数字
35
对象1的数字是 30
对象2的数字是 40
对象3的数字是 35
对象4的数字是 35

![](img/c847567204fa5bd1eb37c1263c328704_694_0.png)

图 15.4. 程序输出屏幕。

## 解释

该程序与前一个类似，但我们一起重载了二元 - 运算符和二元 + 运算符。由于 + 和 - 的优先级相同，它们从左到右求值。因此首先求值 d1+d2，其中 d1 调用重载的 + 运算符函数并将 d2 作为参数传递。假设返回的对象为 temp，然后求值 temp-d3，其中 temp 调用重载的二元 - 运算符函数并将 d3 作为参数传递。最终返回的对象；再次假设该对象被赋值给 d4。

/*程序：在一个程序中重载 +、-、* 和 / */

#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class demo_exp

```cpp
{
    private :
    float num;
    static int count1, count2;
    public :
    void input()
    {
    cout << "Enter the number for object" << ++count1 << endl;
    cin >> num;
    }
    demo_exp operator *(demo_exp temp)
    {
    demo_exp t;
    t.num = num * temp.num;
    return t;
    }
    demo_exp operator +(demo_exp temp)
    {
    demo_exp t;
    t.num = num + temp.num;
    return t;
    }
    demo_exp operator -(demo_exp temp)
    {
    demo_exp t;
    t.num = num - temp.num;
    return t;
    }
    demo_exp operator /(demo_exp temp)
    {
    demo_exp t;
    if(temp.num)
    t.num = num / temp.num;
    else
    {
    cout << "Division by zero is not allowed" << endl;
    exit(0);
    }
    return t;
    }
}

void show()
{
    cout << "The sum for object" << ++count2 << " is " << num << endl;
};
int demo_exp :: count1;
int demo_exp :: count2;
void main()
{
    clrscr();
    demo_exp d1, d2, d3, d4, d5;
    d1.input();
    d2.input();
    d3.input();
    d4.input();
    d1.show();
    d2.show();
    d3.show();
    d4.show();
    d5 = d1 + d2 * d3 / d1 - d4;
    d5.show();
    getch();
}
```

输出：
请输入对象1的数字
12
请输入对象2的数字
13
请输入对象3的数字
14
请输入对象4的数字
15
对象1的和是 12
对象2的和是 13
对象3的和是 14
对象4的和是 15
对象5的和是 12.166668

![](img/c847567204fa5bd1eb37c1263c328704_697_0.png)

图 15.5. 程序输出屏幕。

## 解释

我们已重载所有四个二元运算，即 +、-、* 和 /。你可以检查，所有重载运算函数的代码都相同，仅运算符符号不同。在除法运算函数中，我们检查了分母是否非零。请注意，运算符重载不会改变其继承的含义、优先级和结合性。因此，表达式 d5 = d1 + d2 / d3 / d1 - d4; 的求值过程如下（假设对象的 num 值如程序输出所示）：

由于 * 和 / 的优先级高于 + 和 -，且在同一优先级上 * 和 / 从左到右求值，因此首先求值 d2 * d3，这在内部被解释为 d2.operator * (d3)，如前所述。假设返回的对象为 temp1，其 num 值为 96（因为 8 * 12 = 96），则表达式变为 d5 = d1 + temp1 / d1 - d4。现在将求值 temp1 / d1，其中 temp1 调用函数 operator / 并将 d1 作为参数发送。假设返回的对象为 temp2，其 num 值为 19.2（因为 96 / 5 = 19.2），则表达式变为 d5 = d1 + temp2 - d4。由于 + 和 - 的优先级相同，表达式将从左到右求值，因此接下来求值 d1 + temp2，其中 d1 调用运算符函数 + 并将 temp2 作为参数发送。假设返回的对象为 temp3，其 num 值为 24.2（因为 19.2 + 5 = 24.2），则表达式变为 d5 = temp3 - d4。现在 temp3 调用运算符函数 – 并将 d4 作为参数发送。假设返回的对象为 temp4，其 num 值为 15.2（因为 24.2 - 9），则表达式变为 d5 = temp4，且 num 值将被赋给对象 d5 的 num。

/*程序：在同一程序中重载前置 ++ 和后置 ++ */
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo() {}
demo(int x)
{
    num = x;
}
demo operator++(int)
{
    demo temp;
    temp.num = num;
    num ++;
    return temp;
}
demo operator++()
{
    demo temp;
    num ++;
    temp.num = num;
    return temp;
}
void show(char *s)
{
    cout << "NUM OF OBJECT" << s << " = " << num << endl;
}
};
void main ()
{
    clrscr ();
    demo d1(30), d2, d3;
    d2 = d1++;
    d3 = ++d1;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
```

输出：
对象 d1 的 NUM = 32
对象 d2 的 NUM = 30
对象 d3 的 NUM = 32

![](img/c847567204fa5bd1eb37c1263c328704_699_0.png)

图 15.6. 程序输出屏幕。

## 解释

为了区分重载的前置 ++ 和后置 ++，一个 int 类型参数被传递给重载的后置 ++ 运算符函数。这个 int 参数除了在该运算符函数被隐式调用时帮助编译器区分前置和后置 ++ 运算符函数外，不服务于任何目的。在 main 中，当 d2 = d1++ 执行时，将调用后置 ++ 运算符函数；而在 d3 = ++d1; 的情况下，将调用前置 ++ 运算符函数。

/*程序：重载一元 - 运算符 */
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
 public :
 demo(int x)
 {
 num = x;
 }
 void operator -()
 {
 num = -num;
 }
 void show()
 {
 cout << "num = " << num << endl;
 }
};
void main()
{
 clrscr();
 demo d1(10);
 cout << "Before" << endl;
 d1.show();
 -d1;
 cout << "After" << endl;
 d1.show();
 getch();
}
输出：
之前
num = 10
之后
num = 10

![](img/c847567204fa5bd1eb37c1263c328704_700_0.png)

图 15.7. 程序输出屏幕。

## 解释

在 main 中，语句 -d1 等价于 d1.operator - ( )。对象 d1 的 num 初始值为 10。当 -d1 执行时，它会调用重载的 - 运算符函数，该函数会反转 num 的符号。这就是一元减运算符的工作方式。请注意，没有参数传递给该函数。该函数仅由对象 d1 调用。

/*程序：重载一元 + 运算符 */
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo(int x)
{
num = x;
}
void operator +()
{
num = num > 0 ? num : -num;
}
void show()

