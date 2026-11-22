

## 使用构造函数和析构函数

### 7.1 简介

构造函数是一种特殊的成员函数，其名称与其声明和定义所在的类名称相同。构造函数的目的是初始化类的对象。之所以称为构造函数，是因为它用于构造类的对象。我们先举一个构造函数的小示例，随后说明其各种特性：

```
/*PROG 7.1 DEMO OF CONSTRUCTOR */

#include <iostream.h>
#include <conio.h>

class demo
{
public :
demo()
{
cout << "Hello from constructor \n";
}
};

void main()
{
clrscr ();
demo d;
getch ();
}
```

输出：

Hello from constructor

说明：类名为 demo，以下声明

```
demo()
{
cout << " Hello from constructor \n";
}
```

demo 是该类的构造函数，因为函数名与类名相同。请注意构造函数的以下特性。

- 1. 构造函数始终在 public 部分声明。如果在 private 部分声明，则对象只能在成员函数内部创建，但无实际用途。
- 2. 创建类对象时会自动调用它们。声明 demo d; 会创建对象 d，该对象会自动调用类的构造函数并打印 Hello from constructor。
- 3. 它们没有任何返回类型，甚至没有 void，因此不能返回任何值。
- 4. 构造函数不能被继承，但可以从派生类的构造函数中调用。
- 5. 构造函数用于构造类的对象。
- 6. 不带参数的构造函数称为类的默认构造函数。类 demo 的默认构造函数为 demo::demo( )
- 7. 如同函数接受参数一样接受参数的构造函数称为参数化构造函数。
- 8. 类中声明的构造函数数量没有限制，但它们都必须符合函数重载规则。
- 9. 构造函数可以有默认参数。
- 10. 不能获取构造函数的地址。
- 11. 构造函数不能是虚函数。
- 12. 当需要进行内存分配和释放时，构造函数会隐式调用运算符 new 和 delete。

编写上述程序的另一种方式如下：

```
#include <iostream.h>
class demo
{
public :
demo(); // declaration
};
```

```
demo::demo() // definition
{
cout << "Hello from constructor \n";
}
void main ( )
{
demo d;
}
```

在我们之前见过的所有其他程序中，对象都是使用构造函数创建的，但我们在程序中并未创建构造函数。请记住，每次对象创建都需要构造函数。那么，在我们使用类和对象的整个程序中，是谁在创建对象呢？答案很简单。当你在类中不创建任何构造函数时，编译器会为该类提供默认构造函数。该构造函数称为默认构造函数或空操作构造函数。这个构造函数的唯一目的是为类构造对象。

### 7.2 带参数的构造函数

构造函数与函数类似，但其名称与类名相同，因此如同函数可以接受参数一样，我们可以拥有可以接受参数的构造函数。接受参数的构造函数称为参数化构造函数。同样，根据参数的类型和数量，它们可以被重载。示例如下：

```
/*PROG 7.2 DEMO OF PARAMETERIZED CONSTRUCTOR WITH INTEGER DATA*/
#include <iostream.h>
#include <conio.h>
class demo
{
int a,b;
public :
demo( )
{
a=b=0;
cout << "Zero argument constructor called\n";
show( );
}
demo(int x, int y)
{
a = x;
b = y;
cout << "Two argument constructor called\n";
show();
}
demo(int x)
{
a=b=x;
cout << "One argument constructor called\n";
show();
}
void show()
{
cout << "a=" << a << "b=" << b << endl;
}
void main()
{
clrscr();
demo d1;
demo d2(10,20);
demo d3(30);
getch();
}
```

输出：
Zero argument constructors called
a=0   b=0
Two argument constructor called
a=10  b=20
One argument constructor called
a=30  b=30

说明：在上面的程序中，类中有 3 个构造函数。该类有两个 int 类型的私有数据成员。当语句 demo d1 执行时，它会调用类 demo 的默认构造函数，并将 0 值赋给 a 和 b。当语句 demo d2 (10, 20) 执行时，它会调用接受两个 int 类型参数的构造函数 demo。第一个参数 10 被赋给形式参数 x，第二个参数 20 被赋给形式参数 y。从 x 和 y 分别赋给 a 和 b。当 demo d3 (30) 执行时，它会调用 int 类型的单参数构造函数，并将 30 赋给 x，进而赋给 a 和 b。请注意，show 在所有构造函数内部被调用。

### 7.3 构造函数的隐式和显式调用

构造函数可以隐式调用，也可以显式调用。例如，对于刚才解释的上述程序，对 3 个不同构造函数的所有调用都是隐式的。

```
demo d1;
demo d2 (10, 20);
demo d3 (30);
```

- 在隐式调用中，我们只需写出类名，然后写对象名（默认构造函数的情况）或传递参数，但绝不以任何方式使用构造函数名。

- 在构造函数的显式调用中，我们通过写出其名称并传递参数（如果有）来显式调用构造函数。对于上述隐式构造函数调用，显式调用如下：

```
demo d1 = demo () ;
demo d2 = demo (10,20);
demo d3 = demo (30);
```

请注意，在赋值运算符左侧创建对象，右侧显式调用构造函数。

即使你为对象隐式调用了构造函数，如果你想为数据成员提供值或修改值，也可以显式调用它，例如：demo d1(10);

a 和 b 都将获得值 10。稍后你可以编写 d1 = demo (100, 200);，这将使 a = 100 且 b = 200。

```
/*PROG 7.3 DEMO OF PARAMETERIZED CONSTRUCTOR WITH STRING DATA */
#include <iostream.h>
#include <string.h>
#include <conio.h>
class string
{
char str[20];
public :
string ( );
string ( char s [ ]);
void show ( );
};
string::string ( )
{
strcpy(str,"Hari");
cout << "Default constructor called\n";
}
string::string(char s [])
{
strcpy(str,s);
cout << "One argument constructor called\n";
}
void string::show( )
{
cout << "string is" << str << endl;
}
void main( )
{
clrscr( );
string s1;
s1.show( );
s1 = string("Vijay");
s1.show( );
string s2 = string("Manmohan");
s2.show( );
string s3("Ranjana");
s3.show( );
getch( );
}
```

输出：

Default constructor called
string is Hari
One argument constructor called
string is Vijay
One argument constructor called
string is Manmohan
One argument constructor called
string is Ranjana

说明：

对于 string 类，我们有两个构造函数；一个是默认构造函数，另一个是单参数构造函数。在执行语句 string s1 时，会调用默认构造函数，从而在屏幕上打印。

Default constructor called.

并将值 "Hari" 赋给对象 s1 的 str。当语句 s1= string ("Vijay"); 执行时，会调用单参数构造函数，从而在屏幕上打印。

One argument constructor called 并将值 "Vijay" 赋给对象 s1 的 str。旧值 "Hari" 被移除。
同样的说明适用于语句 string s2 = string ("Manmohan"); 和 string s3 ("Ranjana")；
请注意，在第一部分中，对象 s1 的 str 值为 "Hari"，但在语句 s1 ("Vijay") 之后。

```
/*PROG 7.4 FACTORIAL OF A NUMBER, FACTORIAL OF 6 IS 6*5*4*3*2*1 = 720*/
#include <iostream.h>
#include <conio.h>
class fact
{
int fa;
int num;
public :
fact()
{
fa = 1;
cout << "Enter the number \n";
cin >> num;
}
int find_fact ()
{
int i;
for(i = 1; i <= num; i++)
fa = fa*i;
return fa;
}
void show()
{
cout << "The factorial of" << num << "is" << find_fact() << endl;
}
};
void main ()
{
clrscr ();
}
```

