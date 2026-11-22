

```cpp
cout << "Enter the number for" << "Object" << ++count << "\n";
cin >> num;
}
void operator +(demo_sum temp)
{
int x;
x = num + temp.num;
cout << "Sum of two is " << x << endl;
}
void show()
{
cout << "The num is " << num << endl;
}
};
int demo_sum::count;
void main()
{
clrscr();
demo_sum d1,d2;
d1.input();
d1.show();
d2.input();
d2.show();
d1 + d2;
getch();
}
```

输出：
Enter the number forObject1
23
The num is23
Enter the number forObject2
45
The num is45
Sum of two is 68

## 解释：该函数

```cpp
void operator + (demo_sum temp)
{
    int x;
    x= num + temp.num;
    cout << "sum of two is " << x << endl;
}
```

重载二元 + 运算符，并接受 demo_sum 类类型的参数。在 main 中，语句 d1+d2; 在内部被解释为 d1.operator + (d2)，即 d1 调用该函数并将 d2 作为参数传递给这个重载的二元 + 运算符函数。在函数内部，num 属于对象 d1（调用函数的对象的成员可以在函数内部直接使用，无需使用对象名加点运算符，涉及 this 指针的其他语法将在后面讨论），而 d2 被复制到 temp 对象，因此 temp.num 是 d2.num 的副本。该函数计算和并显示它。

### 程序 8.3 使用类对象作为参数重载二元 + 运算符 版本 2

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum
{
    private :
        int num;
        static int count;
    public :
        void input( )
        {
            cout << "Enter the number for object" << ++count << "\n";
            cin >> num;
        }
    int operator + (demo_sum temp)
    {
        return (num + temp.num);
    }
    void show( )
    {
        cout << "The num is " << num << endl;
    }
};
int demo_sum::count;
```

```cpp
void main()
{
 clrscr();
 demo_sum d1,d2;
 d1.input();
 d2.input();
 d1.show();
 d2.show();
 int sum=d1+d2;
 cout<<"The sum of two object's num is "<<sum<<endl;
 getch();
}
```

输出：
Enter the number for object1
23
Enter the number for object2
56
The num is 23
The num is 56
The sum of two object's num is 79

## 解释：该程序与前一个程序类似，但不同之处在于，我们没有在运算符函数内部显示和，而是从函数返回和。该函数

```cpp
int operator + (demo_sum temp)
{
 return (num + temp.num);
}
```

重载二元 + 运算符，并接受 demo_sum 类型的参数。在函数中，它计算两个对象 num 的和并返回它，这就是为什么该函数的返回类型是 int。

### 程序 8.4 使用类对象作为参数并返回对象重载二元 + 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum
{
 private :
 int num;
 static int count;
public :
void input()
{
cout<< " Enter the number for object"<< ++count << endl;
cin >> num;
}
demo_sum operator +(demo_sum temp)
{
demo_sum t;
t.num = num + temp.num;
return t;
}
void show()
{
cout << "The num is " << num << endl;
}
};
int demo_sum::count;
void main()
{
clrscr();
demo_sum d1,d2,d3,d4;
d1.input();
d2.input();
d3.input();
d1.show();
d2.show();
d3.show();
d4=d1+d2+d3;
d4.show();
getch();
}
```

输出：
Enter the number for object1
15
Enter the number for object2
16
Enter the number for object3
18
The num is 15
The num is 16
The num is 18
The num is 49

## 解释：该函数

```cpp
demo_sum operator + (demo_sum temp)
{
    demo_sum t;
    t.num = num+temp.num;
    return t;
}
```

重载二元 + 运算符，它接受一个 demo_sum 类型的参数并返回一个 demo_sum 类型的对象。从重载运算符函数返回对象允许我们编写类似 d4 = d1 + d2 + d3 + d4 的表达式。看看这个表达式是如何求值的。在确定先求值哪个子表达式时，遵循通常的优先级和结合性规则。这里只有 + 运算符，因此求值将从左到右进行。

最初 d1+d2 将被求值，在内部被解释为 d1.operator + (d2)。在函数中，创建一个新的临时对象 t，其数据成员 num 包含对象 d1 和 d2 的 num 之和，即 31。对象 t 将被返回，假设它是 obj（假设的名称），当返回时，表达式 d4 = d1 + d2 + d3 变为 d4 = obj + d3，这意味着 obj 调用运算符函数 + 并将 d3 作为参数传递。在函数内部，再次计算对象 obj 和 d3 的 num 之和，结果为 31+18，并存储在临时对象 t 的 num 中。最后，该对象将被返回，我们的表达式 d4 = obj + d3 变为 d4 = t，这将 num 复制到 d4 的 num 中。

### 程序 8.5 在同一程序中重载 + 和 – 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class demo_sum_sub
{
    private :
    int num;
    static int count1,count2;
    public :
    void input()
    {
    cout << "Enter the number for object" << ++count1 << endl;
    cin >> num;
    }
demo_sum_sub operator +(demo_sum_sub temp)
{
    demo_sum_sub t;
    t.num=num+temp.num;
    return t;
}
demo_sum_sub operator -(demo_sum_sub temp)
{
    demo_sum_sub t;
    t.num=num-temp.num;
    return t;
}
void show( )
{
    cout << "The num for object" << ++count2 << "is" << num << endl;
}
};
int demo_sum_sub::count1;
int demo_sum_sub::count2;
void main()
{
    clrscr();
    demo_sum_sub d1,d2,d3,d4;
    d1.input();
    d2.input();
    d3.input();
    d1.show();
    d2.show();
    d3.show();
    d4=d1+d2 - d3;
    d4.show();
    getch();
}
```

**输出：**
Enter the number for object1
30
Enter the number for object2
40
Enter the number for object3
35
The num for object1is30
The num for object2is40
The num for object3is35
The num for object4is35

## 解释：该程序与前一个程序类似，但我们同时重载了二元 – 运算符和二元 + 运算符。由于 + 和 – 的优先级相同，它们从左到右求值。因此首先求值 d1+d2，其中 d1 调用重载的 + 运算符函数并将 d2 作为参数传递。假设返回的对象是 temp，然后求值 temp – d3，其中 temp 调用重载的二元 – 运算符函数并将 d3 作为参数传递。最终返回的对象；再次假设 obj 被赋值给 d4。

### 程序 8.6 在一个程序中重载 +、-、* 和 / 运算符

```cpp
#include <iostream.h>
#include <conio.h>
#include <stdlib.h>
class demo_exp
{
    private :
        float num;
        static int count1, count2;
    public :
        void input( )
        {
            cout << "Enter the number for object" << ++count1 << endl;
            cin >> num;
        }
demo_exp operator *(demo_exp temp)
{
    demo_exp t;
    t.num = num*temp.num;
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
void show()
{
cout << "The sum for object" << ++count2 << "is" << num << endl;
}
};
int demo_exp::count1;
int demo_exp::count2;
void main()
{
clrscr();
demo_exp d1,d2,d3,d4,d5;
d1.input();
d2.input();
d3.input();
d4.input();
d1.show();
d2.show();
d3.show();
d4.show();
d5=d1+d2*d3/d1-d4;
d5.show();
getch();
}
```

输出：
Enter the number for object1
12
Enter the number for object2
13
Enter the number for object3
14
Enter the number for object4
15
The sum for object1is12
The sum for object2is13
The sum for object3is14
The sum for object4is15
The sum for object5is12.166668

## 解释：我们重载了所有 4 个二元运算，即 +、-、* 和 / 。你可以检查，所有重载运算函数的代码都相同，只是运算符符号不同。在除法运算符函数中，我们检查了分母是否非零。请注意，重载运算符不会改变其继承的含义、优先级和结合性。因此，表达式 d5 = d1 + d2 * d3 / d1 - d4 ; 的求值方式为（假设对象的 num 值如程序输出所示）：
由于 * 和 / 的优先级高于 + 和 -，并且在相同优先级下 * 和 / 从左到右求值，因此首先求值 d2 * d3，如前所述，它在内部被解释为 d2.operator * (d3)。假设返回的对象为 temp1，其 num 值为 96（因为 8 * 12 = 96），表达式变为 d5 = d1 + temp1 / d1 - d4。现在将求值 temp1 / d1，其中 temp1 调用函数 operator / 并将 d1 作为参数发送。假设返回的对象为 temp2，其 num 值为 19.2（因为 96 / 5 = 19.2），表达式变为 d5 = d1 + temp2 - d4。由于 + 和 - 的优先级相同，表达式将从左到右求值，因此接下来求值 d1 + temp2，其中 d1 调用运算符函数 + 并将 temp2 作为参数发送。假设返回的对象为 temp3，其 num 值为 24.2（因为 19.2 + 5 = 24.2），表达式变为 d5 = temp3 - d4 。现在 temp3 调用运算符函数 – 并将 d4 作为参数发送。假设返回的对象为 temp4，其 num 值为 15.2（因为 24.2 - 9），表达式变为 d5 = temp4，num 的值将被赋给对象 d5 的 num。

### 程序 8.7 重载 > 运算符

```cpp
#include <iostream.h>
#include <conio.h>
class emp
{
private :
int sal;
```

