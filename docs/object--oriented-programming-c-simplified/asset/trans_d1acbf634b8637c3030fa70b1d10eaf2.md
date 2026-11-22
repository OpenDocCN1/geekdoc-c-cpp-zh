

```cpp
void show_tt()
{
    show_f();
    show_s();
    cout << "Hello from third" << endl;
};

void main()
{
    clrscr();
    third t;
    t.show_tt();
    getch()
}

OUTPUT :
Hello from first
Hello from second
Hello from third
```

![](img/c847567204fa5bd1eb37c1263c328704_441_0.png)

图 9.9. 程序 9.20 的输出屏幕

说明：上述程序演示了 2 级继承。类 first 是类 second（子类）的基类（父类），类 second 是类 third（子类）的基类（父类）。同样，类 first 是类 third（孙子类）的祖父。在类 third 的 show_tt 函数中，show_s 直接从类 second 继承，而 show_f 通过类 second 间接从类 first 继承。

```cpp
/*PROG 9.21 FINDING MAXIMUM OF THREE CLASS'S DATA */

#include <iostream.h>
#include <conio.h>

class first
{
protected :
    int fa;
public :
    void input_f()
    {
        cout << "Enter the value for fa :=";
        cin >> fa;
    }
}
class second : public first
{
protected :
    int sa;
public :
    void input_s()
    {
        input_f() ;
        cout << "Enter the value for sa :=";
        cin >> sa;
    }
}
class third : public second
{
protected :
    int ta;
public :
    void input_t()
    {
        input_s() ;
        cout << "Enter the value for ta :=";
        cin >> ta;
    }
    void show()
    {
        cout << "Data of class first fa : =" << fa << endl;
        cout << "Data of class second sa : =" << sa << endl;
        cout << "Data of class third ta : =" << ta << endl;
    }
    int max()
    {
        int t1, t2;
        t1 = fa > sa ? fa : sa;
        t2 = ta > t1 ? ta : t1;
        return t2;
    }
};
void main()
{
    clrscr();
    third t;
    t.input_t();
    t.show();
    cout << "Max is " << t.max() << endl;
    getch();
}
```

**输出：**
Enter the value for fa := 123
Enter the value for sa := 567
Enter the value for ta := -234
Data of class first fa := 123
Data of class second sa := 567
Data of class third ta := -234
Max is 567

**说明：** 在所有三个类中，数据成员都是 protected。在 main 中，当对象 t 调用类 third 的 `input_t` 时，它首先调用类 second 的函数 `input_s`。函数 `input_s` 反过来调用类 first 的函数 `input_f`。因为 second 是类 `third` 的基类，first 是 second 的基类，数据成员 `fa` 和 `sa` 可以在类 `third` 的成员函数中使用。虽然在类 `third` 中我们显示这些数据成员。类 third 的函数 `max` 使用三元运算符找出这三个数据成员的最大值并返回最大值，该值在 main 中显示。

## 9.4 多重继承

多重继承在本章开头已有说明。回顾在多重继承图中，派生类可能有多个直接基类。

![](img/c847567204fa5bd1eb37c1263c328704_444_0.png)

图中的图显示了一个类，名为 collectible String。它类似于 Collectible（可以包含在集合中的东西）。它也类似于 String。多重继承是解决这类问题（即派生类具有多个类的属性）的好方法，因为可以轻松形成 Collectible Customer、Collectible Windows 等等。如果特定应用不需要某个类的属性，则可以单独使用该类或与其他类组合使用。因此，以图中所示的层次结构为基础，你可以形成非集合字符串和不是字符串的 collectible。使用单继承无法实现这种灵活性。我们举几个例子以便更好地理解这一观点。

```cpp
/*PROG 9.22 FINDING POWER FROM BASE AND EXPONENT*/
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class base
{
protected :
    int ba;
public:
    void input_base()
    {
        cout << "Enter the base : =";
        cin >> ba;
    }
    void show_base()
    {
        cout << "base := " << ba << endl;
    }
};
class exponent
{
protected :
    int exp;
public:
    void input_exp()
    {
        cout << "Enter the exponent : =";
        cin >> exp;
    }
    void show_exp()
    {
        cout << "exponent = " << exp << endl;
    }
};
class power : public base, public exponent
{
    int po;
public :
    void input()
    {
        input_base();
        input_exp();
    };
    void show()
    {
        show_base();
        show_exp();
        int i;
        po = 1;
        for(i = 1; i <= exp; i++)
            po = po * ba;
        cout << "power = " << po << endl;
    }
};

void main()
{
    clrscr();
    power o1;
    o1.input();
    o1.show();
    getch();
}
```

输出：
Enter the base := -5
Enter the exponent := -3
base := -5
exponent = -3
power = -125

说明：该程序很简单。在基类中有一个表示 base 的数据成员 ba，在类 exponent 中有一个表示 exponent 的数据成员 exp。这两个类被类 power 继承，类 power 有两个函数 input 和 show。在这个类的 input 中调用了 base 和 exponent。在 show 函数中，我们使用 for 循环计算幂并显示结果。

```cpp
/*PROG 9.23 FINDING TOTAL MARKS FROM INTERNAL AND EXTERNAL MARKS */
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class Internal
{
protected :
    int i_marks;
public :
    void input_im()
    {
        cout << "Enter internal marks : -";
        cin >> i_marks;
        if ((i_marks > 0 && i_marks < 60))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_im()
    {
        cout << "Internal marks :- " << i_marks << endl;
    }
};
class External
{
protected :
    int e_marks;
public :
    void input_em()
    {
        cout << "Enter external marks : -";
        cin >> e_marks;
        if ((e_marks > 0 && e_marks < 60))
        {
            cout << "Invalid Marks";
            exit(0);
        }
    }
    void show_em()
    {
        cout << "External marks :- " << e_marks << endl;
    }
};
class Total : public Internal, public External
{
    int total_marks;
public :
    void input()
    {
        input_im();
        input_em();
    }
    void show()
    {
        show_im();
        show_em();
        total_marks = i_marks + e_marks;
        cout << "Total Marks :- " << total_marks << endl;
    }
};

void main()
{
    clrscr();
    Total tm;
    tm.input();
    tm.show();
    getch();
}
```

**输出：**

```
Enter internal marks : - 56
Enter external marks : - 35
Internal marks : - 56
External marks : - 35
Total Marks : - 91
```

说明：对于学生的内部成绩，我们有一个类 Internal；对于学生的外部成绩，我们有一个类 External。内部成绩必须在 0 到 60 之间，外部成绩必须在 0 到 40 之间。这两个类被类 total 继承，类 total 计算总成绩并显示所有三个成绩：

- (a) Internal
- (b) External 和
- (c) Total

请注意，i_marks 和 e_marks 是 protected 的，因此可以在 total 类中使用。它们可以被类 total 修改。因此，理想情况下 i_marks 和 e_marks。尝试利用这一点，自己创建一个新程序。

### 消除歧义

在多重继承中，当两个基类的函数和数据同名时，在派生类中使用它们会产生歧义。例如，考虑两个类 A 和 B，它们都有名为 show 的函数，函数签名相同，如 void show()。这两个类都被第三个类 C 继承。现在，类 C 如何分别使用类 A 的 show 和类 B 的 show。直接在类 C 中访问 show 函数会产生混淆，不知道我们想引用哪个 show；是类 A 的 show 还是类 B 的 show。在这种情况下，我们可以使用带有类名或函数的作用域解析运算符来访问单个类的函数。因此，在类 C 的成员函数内部，我们可以将类 A 的 show 访问为 A :: show()，将类 B 的 show 访问为 B :: show()。如果函数 show 也在类 C 中定义，且所有 show 都是 public，那么它们可以在 main 中使用 C 类的对象访问，如下所示：

- C o1;
- o1.A::show( ) ; //调用类 A 的 show
- o1.B::show( ) ; //调用类 B 的 show
- o1.show( ) ; // 调用类 C 的 show

请参见下面的示例：

```cpp
/*PROG 9.24 RESOLVING AMBIGUITY IN MULTIPLE INHERITANCE */

#include <iostream.h>
#include <conio.h>

class A
{
protected :
    int num;
public :
    void show()
    {
        cout << "show of A\n";
        cout << "num of A=" << num << endl;
    }
};
```

