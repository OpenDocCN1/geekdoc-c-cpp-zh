

### Q19. 你对递归函数有什么理解？

答：为了尽量减少函数中代码的重复，你可以编写一个调用自身的函数。函数调用自身的情况称为递归，该函数称为递归函数。该函数会被反复调用，除非函数体中包含的代码通过在 if 语句中实现一个条件来终止调用链。你可以在函数体中使用带有 if 语句的递归函数。

### Q20. 什么是内联函数？

答：内联函数是使用 inline 关键字创建的函数。使用内联函数可以使编译器将函数定义中的代码复制到调用程序的代码中，从而防止程序在内存中创建单独的一组指令。这会减少编译器的开销，并有助于加快程序的执行速度。

### Q21. 区分私有继承和公有继承

答：在私有继承中，基类的所有私有成员在基类中保持私有，基类的所有公有和保护成员都成为派生类的私有成员。在公有继承中，基类的所有私有成员在基类中保持私有，保护成员在派生类中保持保护，公有成员在派生类中保持公有。请注意，基类的私有成员永远不会被继承到其派生类中。

## 调试练习

### Q1. 以下程序的输出将是什么？

```
#include<iostream.h>
int main()
{
int num1, num2, sum;
cout<<"Enter two numbers: "<< endl;
cin>>num1;
cin>>num2;
sum = num1 + num2;
cout<<"The sum of the two numbers is: "<<sum;
return 0;
}
```

答：前面程序的输出如下：

```
Enter two numbers:
10
35
The sum of the two numbers is: 45
```

### Q2. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
bool a = false;
cout << "The value of the boolean type variable is: " <<a;
 return 0;
 }
```

答：前面程序的输出如下：

The value of the boolean type variable is: 0

### Q3. 以下程序的输出是什么？

```
#include <iostream.h>
#include <string.h>

class Person {
 char name[20];

public:
 void setName(char *n);
 void getName(char *n);
private:
 double wage;

public:
 void setwage(double w);
 double getwage();
 };

void Person::setName(char *n)
 {
 strcpy(name, n);
 }
void Person::getName(char *n)
 {
 strcpy(n, name);
 }
void Person::setwage(double w)
 {
 wage = w;
 }
double Person::getwage()
 {
 return wage;
 }

int main()
 {
 Person p;
 char name[20];
 p.setName("Kerry");
 p.setwage(75000);
 p.getName(name);
 cout << name << " makes $";
 cout << p.getwage() << " per year.";
 return 0;
 }
```

答：前面程序的输出如下：

Kerry makes $75000 per year.

### Q4. 以下程序的输出是什么？

```
#include <iostream.h>
class MyClass {
    char name;
public:
    MyClass(char c) {
        name = c;
        cout << "Constructor of MyClass";
        cout << name << endl;
    }
    ~MyClass() {
        cout << "Destructor of MyClass" << name << endl;
    }
};
MyClass myMethod()
{
    MyClass temp('B');
    return temp;
}
int main()
{
    MyClass ob('A');
    myMethod();
    return 0;
}
```

答：前面程序的输出如下：

Constructor of MyClassA
Constructor of MyClassB
Destructor of MyClassB
Destructor of MyClassB

### Q5. 以下程序的输出是什么？

```
#include <iostream.h>
#include <string.h>
class MyString {
    char *p;
    int len;
public:
    MyString(char *ptr);
    ~MyString();
    void show();
};
MyString::MyString(char *ptr)
{
    len = strlen(ptr);
    p = new char [len+1];
    strcpy(p, ptr);
}
MyString::~MyString()
{
    cout << "Releasing allocated memory\n";
    delete [] p;
}
void MyString::show()
{
    cout << p << " - length: " << len;
    cout << endl;
}
int main()
{
    MyString stringobject1("V_charu@newindia.com"),
    stringobject2("V_charu@indus.com");
    stringobject1.show();
    stringobject2.show();
    return 0;
 }
```

答：前面程序的输出如下：

```
V_charu@newindia.com - length: 20
V_charu@indus.com - length: 17
Releasing allocated memory
Releasing allocated memory
```

### Q6. 以下程序的输出是什么？

```
#include <iostream.h>
class ThisPtr
{
    int a, b;
    public:
    ThisPtr(int n, int m) {
        this->a = n;
        this->b = m;
    }
    int add() {
        return this->a + this->b;
    }
    void show();
};
void ThisPtr::show()
{
    int t;
    t = this->add();
    cout << t << endl;
}
int main()
{
    ThisPtr ob(10, 14);
    ob.show();
    return 0;
}
```

答：前面程序的输出如下：

```
24
```

### Q7. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 struct student
 {
 char standard;
 int roll_num;
 } ;
 student Johnny;
 Johnny.standard='8';
 Johnny.roll_num=22;
 cout << "The student is in " << Johnny.standard<<" standard."<<endl;
 cout << "The roll number of the student is " << Johnny.roll_num <<endl;
 return 0;
}
```

答：前面程序的输出如下：

The student is in 8 standard.
The roll number of the student is 22

### Q8. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 union example
 {
 double num;
 double num2;
 } ;
 example numbers;
 numbers.num=10.2665;
 cout << "The value of the numbers.num is: " << numbers.num << endl;
 cout << "The value of the numbers.num2 is: " << numbers.num2 << endl;
 return 0;
}
```

答：前面程序的输出如下：

The value of the numbers.num is: 10.2665
The value of the numbers.num2 is: 10.2665

### Q9. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 int x = 10, y = 3, sum, sub, mul;
 sum = x + y;
 sub = x - y;
 mul = x * y;
 cout << "Addition of " << x << " and " << y << " is : " << sum << endl;
 cout << "Subtraction of " << x << " and " << y << " is : " << sub << endl;
 cout << "Multiplication of " << x << " and " << y << " is : " << mul << endl;
 return 0;
}
```

答：前面程序的输出如下：

```
Addition of 10 and 3 is : 13
Subtraction of 10 and 3 is : 7
Multiplication of 10 and 3 is : 30
```

### Q10. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
int a=10;
int *b;
int *c;
b=&a;
c=&b;
cout<<a<<"\t"<<*b<<c<<"\n";
cout<<&a<<c<<"\t"<<*c<<b<<"\n";
cout<<&b<<&c<<"\t"<<c;
return 0;
}
```

答：前面程序的输出如下：

```
10 10
0x0012ff68 0x0012ff68
0x0012ff64 0x0012ff64
```

### Q11. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
char name [] = "kogent Solutions";
char *getchar;
getchar = name;
for (int i=0; name[i] != '\0'; i++)
{
cout<<*getchar<< " ";
getchar++;
}
return 0;
}
```

答：前面程序的输出如下：

k o g e n t   S o l u t i o n s

### Q12. 以下程序的输出将是什么？

```
#include<iostream.h>
#include <math.h>
int main()
{
int fvalue, svalue;
int * ptr;
ptr = &fvalue;
*ptr = 10;
ptr = &svalue;
*ptr = 20;
cout << "Firstvalue is " << fvalue << endl;
cout << "Secondvalue is " << svalue << endl;
return 0;
}
```

答：前面程序的输出如下：

Firstvalue is 10
Secondvalue is 20

### Q13. 以下程序的输出将是什么？

```
#include <iostream.h>
#include <math.h>
int main()
{
float num1=56.55, num2=23.25, num3=35.66 ;
float num;
num =(num1, num2, num3, num1+num2+num3);
cout << num << endl;
return 0;
}
```

答：前面程序的输出如下：

115.459999

### Q14. 以下程序的输出将是什么？

```
#include <iostream.h>
int i = 5;
int main ( )
{
int j=++i;
cout << "Value of variable j is " << j << endl;
cout << "Value of variable i is " << i << endl;
return 0;
}
```

