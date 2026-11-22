

}
int main()
{
    dm d1;
    db d2;
    d1.get_data();
    d2.get_data1();
    d1.convers1();
    d2.convers2();
    cout<<add(d1,d2);
    return 0;
}

# Q26. 创建一个程序，以实现公有派生的单继承示例。

答案：

```
#include<iostream.h>
class A
{
int a;
public:
int b;
void set_ab()
{
a=10;
b=20;
}
int get_a()
{
return a;
}
void display_a()
{
cout<<"a = "<<a<<endl;
}
};
class B:public A
{
int c;
public:
void addition()
{
c=b+get_a();
}
void display()
{
cout<<"After Addition"<<endl;
cout<<"a = "<<get_a()<<endl;
cout<<"b = "<<b<<endl;
cout<<"c = "<<c<<endl;
}
void main()
{
B obj;
obj.set_ab();
obj.addition();
obj.display_a();
obj.display();
obj.b=500;
obj.addition();
obj.display();
}
```

# Q27. 创建一个程序，以展示私有派生的单继承示例。

答案：

```
#include<iostream.h>
class A
{
public:
int a;
int b;
void set_ab()
{
cout<<"Enter the values for a and b variables"<<endl;
cin>>a>>b;
}
int get_a()
{
return a;
}
void display_a()
{
cout<<"a = "<<a<<endl;
}
};
class B:private A
{
int c;
public:
void set_ab()
{
cout<<"Enter the values for a and b variables"<<endl;
cin>>a>>b;
}
int get_a()
{
return a;
}
void addition()
{
    c = b + get_a();
}
void display()
{
    cout<<"After Addition"<<endl;
    cout<<"a = "<<get_a()<<endl;
    cout<<"b = "<<b<<endl;
    cout<<"c = "<<c<<endl;
}
};
void main()
{
    B obj;
    obj.set_ab();
    obj.addition();
    obj.display();
}
```

# Q28. 创建一个程序，以展示保护派生的单继承示例。

答案：

```
#include <iostream.h>
class MyBase{
protected:
    int i, j;    /* private to MyBase, but accessible by Myderived */
public:
    setdata(int a, int b) {
        i = a;
        j = b;
    }
    void showdata() {
        cout << "i = " << i << " \n" << "j : " << j << endl;
    }
};
class MyDerived : protected MyBase{    /* Inherit MyBase as protected */
    int k;
public:
    void setdata2() {
        setdata(34, 60);
        k = i * j;
    }
    void showall() {
        cout << "k : " << k << "\n";
        showdata();
    }
};
int main()
{
    MyDerived md;
    md.setdata2();
    md.showall();
    return 0;
}
// public member of Myderived
// public member of Myderived
```

# Q29. 创建一个程序，输入考生的个人信息及考试相关信息，并显示该考生的考试结果。

答案：

```
#include<iostream.h>
class Candidate // Base Class
{
protected:
int rollno;
char *name;
public:
void getDetail(int b,char *n)
{
rollno = b;
name = n;
}
void showDetail(void)
{
cout<< " The Name of Candidate \t: "<< name<< endl;
cout<< " The Roll No. Is \t: "<< rollno<< endl;
}
};
class ExamMarks:public Candidate // Derived Class 1
{
protected:
float m1,m2;
public:
void getMarks(float b,float c)
{
m1 = b;
m2 = c;
}
void showMarks(void)
{
cout<< " Marks In CP Is \t: "<< m1<< endl;
cout<< " Marks In Drawing Is \t: "<< m2<< endl;
}
};
class ExamResult:public ExamMarks // Derived Class 2
{
protected:
float total;
public:
void showExamResult(void)
{
total = m1 + m2;
showDetail();
showMarks();
cout<< " Total of The Two \t: "<< total<< endl;
}
};
void main()
{
    int x;
    float y,z;
    char n[20];
    cout<< "Enter Your Name:";
    cin>>n;
    cout<< "Enter The Roll Number:";
    cin>>x;
    ExamResult r1;
    r1.getDetail(x,n);
    cout<< "Enter Computer Programming Marks:";
    cin>>y;
    cout<< "Enter Drawing Marks:";
    cin>>z;
    r1.getMarks(y,z);
    cout<<endl<<"************** Exam Result **************"<< endl;
    r1.showExamResult();
    cout<<endl<<"*****************************************"<< endl;
}
```

# Q30. 创建一个程序，以展示多继承示例。

答案：

```
#include <iostream.h>
class MyBase1 {
    int a;
public:
    MyBase1(int x) {
        a = x;
    }
    int geta() {
        return a;
    }
};
class MyBase2 {
    int b;
public:
    MyBase2(int x) {
        b = x;
    }
    int getb() {
        return b;
    }
};
class MyDerived : public MyBase1, public MyBase2{
    int c;
public:
    MyDerived(int x, int y, int z) : MyBase1(z), MyBase2(y){
        c = x;
    }
    void show() {
     cout << geta() << ' ' << getb() << ' ';
     cout << c << '\n';
    }
};
int main()
{
 MyDerived object(9,8,7);
 object.show();
 return 0;
}
```

# Q31. 创建一个名为 Shape 的基类，其中包含计算各种图形面积的方法。现在，从 Shape 类派生两个类，即 Rectangle 和 Triangle，并在这些类中重写基类（Shape）的方法，以接受图形边长的值，然后计算该图形的面积。

答案：

```
#include<iostream.h>
class Shape
{
 protected:
 double arearect;
 double areatri;
 int x,y;
 public:
 virtual void get_data()
 {
 arearect=0;areatri=0;x=0;y=0;
 }
 virtual void area()
 {
 }
 virtual void display()
 {}
};
class Rectangle:public Shape
{
 public:
 void get_data()
 {
 cout<<"Enter the length of rectangle"<<endl;
 cin>>x;
 cout<<"Enter the breadth of rectangle"<<endl;
 cin>>y;
 }
 void area()
 {
 arearect=x*y;
 }
 void display()
 {
    cout<<"Area of rectangle = "<< area<<endl;
 }
};
class Triangle:public Shape
{
    public:
    void get_data()
    {
        cout<<"Enter the height of the triangle"<<endl;
        cin>>x;
        cout<<"Enter the base of the triangle"<<endl;
        cin>>y;
    }
    void area()
    {
        areatri=(x*y)/2;
    }
    void display()
    {
        cout<<"Area of triangle = "<< areatri<<endl;
    }
};
void main()
{
    Shape *p;
    Rectangle r1;
    Triangle t1;
    p=&r1;
    p->get_data();
    p->area();
    p->display();
    p=&t1;
    p->get_data();
    p->area();
    p->display();
}
```

# Q32. 创建一个程序，使用基类引用来访问虚函数。

答案：

```
#include <iostream.h>
class A {
public:
virtual void myFunc() {
    cout << "This is A's myFunc().\n";
}
};
class B1 : public A {
public:
void myFunc()
{
    cout << "This is B1's myFunc()\n";
};
};
class B2 : public A {
public:
void myFunc()
{
    cout << "This is B2's myFunc()\n";
};
};
// Use a A class reference parameter.
void f(A &r)
{
    r.myFunc();
}
int main()
{
    A aobj;
    B1 b1obj;
    B2 b2obj;
    f(aobj); // passing A object to f()
    f(b1obj); // passing B1 object to f()
    f(b2obj); // passing B2 object to f()
    return 0;
}
```

# Q33. 创建一个程序，使用基类引用来访问虚函数。

答案：

```
#include <iostream.h>
class Book
{
public:
virtual void getDescription() { cout<<"Book"<<endl; }
};
class Suspense : public Book
{
public:
virtual void getDescription()
{
cout<<"Suspense " ;
Book::getDescription();
}
};
class Thriller : public Suspense
{
public:
    virtual void getDescription() {
        cout<<"Thriller ";
        Suspense::getDescription();
    }
};

class Technical : public Thriller
{
public:
    virtual void getDescription() {
        cout<<"Technical ";
        Thriller::getDescription();
    }
};

void main()
{
    Technical tech;
    Book book;
    tech.getDescription();
    book.getDescription();
}
```

# Java 编程语言简介

## 目标

- 了解从 C++ 到 Java 编程语言的差异
- 了解 Java 字节码和 Java 虚拟机 (JVM)
- 探索 Java 支持的数据类型、变量和字面量
- 探索数组

作为 Java 程序员，您可能需要创建程序来处理同类型的信息。例如，您需要创建一个程序来存储班级中 25 名学生的学号。所有学号均为数值类型；因此，应将其存储在整型数据类型中。现在，您声明 25 个变量来存储 25 个学号。声明和记住如此大量的变量是一项非常繁琐的任务。为了摆脱这种繁琐工作，Java 提供了数组。使用数组，您可以只使用一个变量来存储大量相同数据类型的元素。但是，您不能删除数组中存储的元素。

本章首先讨论 Java 的需求及其随之而来的演变。此外，本章还帮助将 Java 与 C 和 C++ 等其他编程语言进行比较，并说明 Java 的特性。Java 环境（包括 Java 开发工具包 (JDK)、Java 平台组件和程序类型）也进行了讨论。您还将探索字节码的概念，字节码使 Java 能够实现平台独立性，以及随后执行字节码的 JVM。您还将探索 Java 支持的数据类型、变量和字面量的概念。最后，您将了解数组及其类型的概念、声明和初始化。

### 3.1 从 C++ 迈向 Java

当面向对象编程（OOP）概念被添加到 C 编程语言时，它便成为了 C++，程序员有了可供使用的新编程语言。C++ 允许程序员处理复杂程序和面向对象代码，这也有助于解决许多其他问题。C++ 由 Bjarne Stroustrup 在 20 世纪 80 年代初于美国新泽西州默里希尔的 AT&T 贝尔实验室开发。C++ 是 C 的扩展，主要增加了 Simula67 的类构造特性。由于类是主要的附加特性，Stroustrup 最初将这种新语言称为带类的 C。然而，后来在 1983 年，名称改为 C++。

C++ 在程序员中变得流行，大多数程序员认为 C++ 是完美的编程语言，没有其他编程语言能比 C++ 更好。然而，随着一个巨大的新编程环境——互联网——的普及，编程环境本身即将发生巨大变化。随着互联网的发展，出现了一种可用于

