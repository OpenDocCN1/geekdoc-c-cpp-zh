

#include <iostream.h>

class integer
{
    private:
        int x;
    public:
        void get();
        void display();
        integer sum(integer&);
};

void integer :: get()
{
    cin >> x;
}

void integer :: display()
{
    cout << x << "\n";
}

integer integer :: sum(integer& b)
{
    integer t;
    t.x = x + b.x;
    return t;
}

int main(void)
{
    integer a, b;
    cout << "Enter the value of a \n";
    a.get();
    cout << "Enter the value of b \n";
    b.get();
    cout << "The Value of a =";
    a.display();
    cout << "The Value of b =";
    b.display();

    integer s;
    s = a.sum(b);
    cout << " Sum =";
    s.display();

    return 0;
}

### 输入-输出

输入 a 的值
4
输入 b 的值
5
a 的值 =4
b 的值 =5
和 =9

### 解释

在程序 13.6 中，函数原型 `integer sum(integer&);` 表示函数 `sum()` 将 `integer` 类型的引用作为其参数，并且也返回 `integer` 类型的对象。该函数的目的是求两个 `integer` 类型对象的成员数据之和，并返回一个以和为其成员数据值的对象。

函数定义如下：

```cpp
integer integer :: sum(integer& b)
{
   integer t;
   t.x = x + b.x;
   return t;
}
```

在函数体中，t 被声明为 `integer` 类型的对象。参数 b 的成员数据与调用该函数的对象的成员数据之和被赋值给 t.x。然后将对象 t 返回给调用程序。请注意，我们使用了一个局部对象以便从函数返回对象。另请注意，此处未更改调用该函数的对象的成员数据。

在 `main()` 中，a 和 b 被声明为 `integer` 类型的对象。两个对象的成员数据通过函数调用 `a.get()` 和 `b.get()` 接收。a 和 b 的成员数据值通过函数调用 `a.display()` 和 `b.display()` 显示。a 和 b 的和通过函数调用 `s = a.sum(b)` 求出并赋值给对象。此处显示对象 s 中收集的和。

## 程序 13.7 求两个度量之和

```cpp
#include <iostream.h>
class measure
{
   private:
      int feet;
      float inches;
   public:
      void get();
      void display();
      measure sum(measure&);
};
```

```cpp
void measure :: get()
{
    cin >> feet >> inches;
}
void measure :: display()
{
    cout << feet << "--" << inches << "\n";
}
```

```cpp
measure measure :: sum(measure& m)
{
    measure t;

    t.feet = feet + m.feet;
    t.inches = inches + m.inches;
    if (t.inches >= 12)
    {
        t.feet++;
        t.inches -= 12;
    }
    return t;
}
```

```cpp
int main(void)
{
    measure m1, m2;

    cout << "Enter feet and inches of m1 \n";
    m1.get();
    cout << "Enter feet and inches of m2 \n";
    m2.get();

    measure s;
    s = m1.sum(m2);
    cout << "Sum =";
    s.display();

    return 0;
}
```

### 输入-输出

输入 m1 的英尺和英寸
3
4
输入 m2 的英尺和英寸
5
6
和 =8-10

### 解释

在程序 13.7 中，函数原型 `measure sum(measure&);` 表示函数 `sum()` 将 `measure` 类型的引用作为其参数，并且也返回 `measure` 类型的对象。该函数的目的是求两个 `measure` 类型对象的成员数据之和，并返回一个以和为其成员数据值的对象。

函数定义如下：

```cpp
measure measure :: sum(measure& m)
{
   measure t;
   t.feet = feet + m.feet;
   t.inches = inches + m.inches;
   if (t.inches >= 12)
   {
      t.feet++;
      t.inches -= 12;
   }
   return t;
}
```

在函数体中，t 被声明为 `measure` 类型的对象。与之前的情况一样，两个度量的和被求出并赋值给对象 t。然后将对象 t 返回给调用程序。请注意，我们使用了一个局部对象以便从函数返回对象。同样请注意，此处未更改调用该函数的对象的成员数据。

在 `main()` 中，m1 和 m2 被声明为 `measure` 类型的对象。两个度量通过函数调用 `m1.get()` 和 `m2.get()` 接收到对象中。度量通过函数调用 `m1.display()` 和 `m2.display()` 显示。m1 和 m2 的和被求出，并通过函数调用 `s = m1.sum(m2)` 赋值给对象 s。此处显示对象 s 中收集的和。

## 13.5 对象数组

我们知道，数组是一组共享共同名称的同类型变量，并且我们也了解数组在进行集体操作时提供的灵活性。我们已经处理过基本类型的数组和结构体的数组。同样，我们可以考虑拥有某个类类型的对象数组。声明对象数组的语法与基本类型和结构体的语法无不同。类类型替换了数据类型。

```
class_type array_name[size];
```

此处 class_type 是所考虑的类的标签名；array_name 是任何有效的 C++ 标识符，size 是一个整数值。

## 程序 13.8 求整数列表之和

```cpp
#include <iostream.h>
class integer
{
   private:
   int x;
   public:
   void get();
   void display();
   void sum(integer&);
};

void integer :: get()
{
   cin >> x;
}

void integer :: display()
{
   cout << x << "\n";
}

void integer :: sum(integer& b)
{
   x += b.x;
}

int main(void)
{
   integer a[10], s;
   int n, i;

   cout << "Enter the number of objects \n";
   cin >> n;
   cout << "Enter" << n << " Integers" << "\n";
   for(i = 0; i < n; i++)
      a[i].get();

   // Finding the sum begins

   s = a[0];
   for(i = 1; i < n; i++)
      s.sum(a[i]);

   cout << "Sum =";
   s.display();

   return 0;
}
```

### 输入-输出

输入对象的数量
5
输入 5 个整数
1
3
5
6
8
和 =23

### 解释

在程序 13.8 中，a 被声明为大小为 10 的 integer 类型数组。因此，数组 a 可以容纳 10 个 integer 类型的对象。int 类型变量 n 和 i 分别用于收集要处理的对象数量 [1-10] 以及遍历数组中的对象。该程序的目的是求 n 个对象的和，并由对象 s 收集。

在将对象数量接受到变量 n 后，通过以下片段输入 n 个对象的值：

```cpp
for(i = 0; i < n; i++)
    a[i].get();
```

以下片段完成求和过程：

```cpp
s = a[0];
for(i = 1; i < n; i++)
    s.sum(a[i]);
```

请注意，对象 a 被赋值为对象 a[0]，即列表中的第一个对象。成员函数 sum() 通过传递数组 a 中剩余的对象，由对象 s 调用。循环完成后，对象 s 将收集数组中 n 个对象的成员数据之和，并显示出来。

## 程序 13.9 求度量列表之和

```cpp
#include <iostream.h>
class measure
{
    private:
    int feet;
    float inches;
    public:
    void get();
    void display();
    void sum(measure&);
};
void measure :: get()
{
    cin >> feet >> inches;
}
```

```cpp
void measure :: display()
{
    cout << feet << "-" << inches << "\n";
}

void measure :: sum(measure& m)
{
    feet += m.feet;
    inches += m.inches;
    if (inches >= 12)
    {
        feet++;
        inches -= 12;
    }
}

int main(void)
{
    measure m[10], s;
    int n, i;

    cout << "\n Enter the number of measurements \n";
    cin >> n;
    cout << "Enter" << n << "measurements \n";
    for(i = 0; i < n; i++)
        m[i].get();

    // Summation begins
    s = m[0];
    for(i = 1; i < n; i++)
        s.sum(m[i]);
    // Summation ends

    cout << "Sum of the measurements \n";
    s.display();

    return 0;
}
```

### 输入-输出

输入度量的数量
3
输入 3 个度量
2 3
4 5
6 7
度量之和
13-3

