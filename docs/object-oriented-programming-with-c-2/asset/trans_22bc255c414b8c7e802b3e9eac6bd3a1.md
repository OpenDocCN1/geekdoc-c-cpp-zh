

### 程序 13.2 说明类和对象的概念

```
#include <iostream.h>

class integer
{
    private:
    int x;
    public:
    void get()
    {
    cin >> x;
    }

    void display()
    {
    cout << x << "\n";
    }

    void increment()
    {
    x++;
    }
};

int main(void)
{
    integer a;

    cout << "Enter the value of a \n";
    a.get();
    cout << "The value of a =";
    a.display();
    a.increment();
    cout << "After incrementation \n";
    cout << "The value of a =";
    a.display();
    return 0;
}
```

### 输入-输出:

```
Enter the value of a
5
The value of a = 5
After incrementation
The value of a = 6
```

### 说明

在程序 13.2 中，类 integer 被定义为带有 int 类型的成员数据 x。函数 get()、display() 和 increment() 是作为类的一部分定义的三个成员函数。成员函数 get() 和 display() 的目的是分别接受和显示类型为 integer 的对象的成员数据。成员函数 increment() 用于将对象的成员数据值加一。

在 main() 中，a 被声明为类型 integer 的对象。函数调用 a.get(); 使我们能够接受一个值到对象 a 的成员数据中。对象的成员数据通过函数调用 a.display() 显示。函数调用 a.increment(); 将 a 的值加一，并通过再次使用对象 a 调用 display() 重新显示它。

在类中定义的成员函数默认是内联函数。还有另一种通常在类中使用的方法，即在类中声明成员函数，并在类定义之外定义它们。一旦成员函数在类之外定义，它们就被视为普通函数。

```
#include <iostream.h>

class integer
{
private:
int x;
public:
void get();
void display();
void increment();
};

void integer :: get()
{
cin >> x;
}

void integer :: display()
{
cout << x << "\n";
}

void integer :: increment()
{
x++;
}
```

请注意成员函数名前的 integer ::。这是为了向编译器指示这些函数是类 integer 的成员所必需的。我们将在全文中遵循这两种定义类的方法。

### 程序 13.3 说明类和对象的概念

```
#include <iostream.h>

class measure
{
private:
int feet;
float inches;
public:
    void get();
    void display();
};

void measure :: get()
{
    cin >> feet >> inches;
}
void measure :: display()
{
    cout << feet << "-" << inches << "\n";
}

int main(void)
{
    measure m;
    cout << "Enter feet and inches of m \n";
    m.get();
    m.display();
    return 0;
}
```

### 输入-输出:

```
Enter feet and inches of m
4
5
4-5
```

### 说明

在程序 13.3 中，类 measure 被定义为带有两个成员数据 feet 和 inches，类型分别为 int 和 float。类型为 measure 的对象表示以英尺和英寸为单位的测量值。成员函数 get() 用于接受成员数据的值，成员函数 display() 用于显示测量值。

在 main() 中，对象 m 被声明为类型 measure。英尺和英寸的值通过函数调用 m.get(); 接受，并通过函数调用 m.display(); 显示。

## 13.3 将对象作为参数传递

我们知道函数可以将结构作为参数。结构可以按值或按引用传递。同样，我们也可以考虑将某个类类型的对象作为参数传递给函数。如果函数将某个类类型的对象作为参数，则不仅需要在函数原型中指明，还需要在函数头中指明。我们采用按引用将对象传递给函数的方法。

### 程序 13.4 求两个整数的和

```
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
integer a, b;
cout << "Enter the value of a \n";
a.get();
cout << "Enter the value of b \n";
b.get();
cout << "The value of a =";
a.display();
cout << "The value of b =";
b.display();
a.sum(b);
cout << "The sum of a and b = ";
a.display();
return 0;
}
```

### 输入-输出:

```
Enter the value of a
4
Enter the value of b
5
The value of a = 4
The value of b = 5
The sum of a and b = 9
```

### 说明

在程序 13.4 中，类 `integer` 中的函数原型 `void sum(integer&);` 表示该函数接受一个参数，该参数是整数类型的引用，并且函数不会向其调用程序返回任何值。该函数的目的是求两个 `integer` 类对象的成员数据之和。这两个对象是：(a) 作为实际参数传递给函数的对象 (b) 调用函数的对象。

函数的定义如下：

```
void integer :: sum(integer& b)
{
    x += b.x;
}
```

对象 `b`（即形式参数）的成员数据与调用函数 `sum()` 的对象的成员数据相加。结果，调用成员函数的对象收集了作为实际参数传递给函数的对象的成员数据与其自身成员数据之和。

在 `main()` 中，`a` 和 `b` 被声明为类型 `integer` 的对象。两个对象的成员数据通过函数调用 `a.get()` 和 `b.get()` 接受。`a` 和 `b` 的成员数据值通过函数调用 `a.display()` 和 `b.display()` 显示。`a` 和 `b` 的和通过函数调用 `a.sum(b)` 求得。这里和被收集在对象 `a` 本身中并显示出来。

让我们再编写一个程序，处理将对象作为函数参数传递的问题。这次我们求两个测量值的和。

### 程序 13.5 求两个测量值的和

```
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
    measure m1, m2;

    cout << "Enter feet and inches of m1 \n";
    m1.get();
    cout << "Enter feet and inches of m2 \n";
    m2.get();

    m1.sum(m2);
    cout << "Sum =";
    m1.display();

    return 0;
}
```

### 输入-输出:

```
Enter feet and inches of m1
3
5
Enter feet and inches of m2
5
8
Sum = 9-1
```

### 说明

在程序 13.5 中，类 measure 中的函数原型 void sum(measure&) ; 表示该函数接受一个参数，该参数是 measure 类型的引用，并且函数不会向其调用程序返回任何值。该函数的目的是求两个 measure 类对象的成员数据之和。这两个对象是：(a) 作为实际参数传递给函数的对象 (b) 调用函数的对象。

函数的定义如下：

```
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
```

两个对象的英尺部分和英寸部分分别通过以下语句相加：

```
feet += m.feet;
inches += m.inches;
```

由于英寸部分求和后英寸可能超过 12，我们加入了以下代码段：

```
if (inches >= 12)
{
    feet++;
    inches -= 12;
}
```

如果英寸大于或等于 12，则英尺加一，英寸减 12。

在 main() 中，m1 和 m2 被声明为类型 measure 的对象，它们表示以英尺和英寸为单位的两个测量值。两个对象的成员数据通过函数调用 m1.get() 和 m2.get() 接受。m1 和 m2 的成员数据值通过函数调用 m1.display() 和 m2.display() 显示。测量值 m1 和 m2 的和通过函数调用 m1.sum(m2) 求得。这里和被收集在对象 m1 本身中并显示出来。

## 13.4 从函数返回对象

我们知道函数可以将结构作为参数，也可以将结构返回给其调用程序。同样，函数也可以返回某个类类型的对象。函数原型和函数头应指示函数返回所需类类型的对象。让我们现在编写一个程序来说明这一概念。

