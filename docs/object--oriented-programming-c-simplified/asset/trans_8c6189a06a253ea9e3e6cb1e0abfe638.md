

friend char* toupper(demo d)
{
    static char temp[15];
    strcpy(temp,strupr(d.str));
    return temp;
};

void main()
{
    demo F;
    clrscr();
    F.input("hari mohan");
    cout<<" String in upper case \n";
    cout<<toupper(F);
    getch();
}
输出：
String in upper case
HARI MOHAN

### 解释
这是使用单个类的友元函数的另一个示例。请注意，该函数在类本身中声明和定义。之所以可以这样做，是因为函数 toupper 仅是 demo 类的友元。在友元中，我们使用大小为 15 的静态 char 数组。我们使用内置字符串函数 strupr 将原始字符串（数据成员）str 转换为大写，并将其复制到 temp。由于无法返回局部变量的地址（局部变量在控制流离开块时会销毁），我们将数组 temp 声明为静态。

上述两个程序本可以通过将函数直接编写为类的一部分来使用友元函数来编写。友元的真正用途在我们有多个类并且希望友元函数同时是两个类（在两个类的情况下）的友元时显而易见，这样两个类的数据成员都可以被访问，并且处理可以在友元函数中完成。

/*PROG 6.39 FINDING MAXIMUM OF TWO DATA OF TWO DIFFERENT CLASS WITH FRIEND FUNCTION*/
#include <iostream.h>
#include <conio.h>
class second;
class first
{
    int fx;
public :
void input(int x)
{
fx=x;
}
friend void findmax(first,second);
};
class second
{
int sx;
public :
void inputs(int x)
{
sx = x;
}
friend void findmax(first,second);
};
void findmax(first A, second B)
{
if(A.fx>B.sx)
cout<<A.fx<< "of class first is greater than " <<B.sx<< "of
class second\n";
else
cout<<B.sx<< "of class second is greater than" <<A.fx<< "of
class first\n";
}
void main()
{
first F;
second S;
clrscr();
F.input(40);
S.inputs(70);
findmax(F,S);
getch();
}
### 输出
70of class second is greater than40of class first

### 解释
这是友元真正发挥作用的实际示例。程序开头的语句 class second 是前置声明，因为我们在友元函数声明中使用了类 second，而此时类 second 尚未创建。请注意，友元函数在两个类中都有声明，这告诉编译器它是类 first 和 second 的友元。它接受一个类 first 的对象作为参数，第二个参数是类 second 类型的对象。函数定义在类之外。在 main 中，我们调用函数 findmax 并传递两个对象 A 和 B，分别是 first 和 second。

/* PROG 6.40 SWAPPING OF TWO CLASS DATA USING FRIEND FUNCTION */
#include <iostream.h>
#include <conio.h>

class second; // global declaration of class
class first
{
 int fx;
public :
 void input(int x)
 {
 fx=x;
 }
 void showf( )
 {
 cout<<"fx :"<<fx<<endl;
 }
 friend void swap(first &, second &); //declaration of
 //friend function
};

class second
{
 int sx;
public :
 void input(int x)
 {
 sx=x;
 }
 void shows()
 {
 cout<<"sx :"<<sx<<endl;
 }
 friend void swap(first &, second &); //declaration of
 //friend function
};

void swap(first &A, second &B) //definition of friend of
//friend function
{
int t;
t = A.fx;
A.fx = B.sx;
B.sx = t;
}
void main()
{
first F;
second S;
clrscr();
F.input(20);
S.inputs(40);
cout << "Before swapping \n";
F.showf();
S.shows();
swap(F,S);
cout << "AFTER SWAPPING \n";
F.showf();
S.shows();
getch();
}
### 输出
```
Before swapping
fx := 20
sx = 40
AFTER SWAPPING
fx := 40
sx = 20
```

### 解释
在本程序中，我们使用友元函数交换两个类 first 和 second 的数据成员。该函数是两个类的友元，接受第一个参数为类 first 类型、第二个参数为类 second 类型，且均按引用传递。如果不按引用传递参数，则交换将在类 first 和类 second 的局部变量上进行，因此更改不会反映回 main 中的对象 F 和 S。

/* PROG 6.41 FUNCTION OF ONE CLASS FRIEND OF ANOTHER CLASS */
#include <iostream.h>
#include <conio.h>

class second;
class first
{
    int num;
public :
    void input_first( )
    {
        num = 20;
    }
    void show(second);
};

class second
{
    int num;
public :
    void input_second(int x)
    {
        num = -x;
    }
    friend void first::show(second);
};

void first::show(second s)
{
    cout << "\nNUM OF CLASS FIRST := " << num << endl;
    s.input_second(num*num);
    cout<< "NUM OF CLASS SECOND :="<<s.num<<endl;
}

void main ( )
{
    first f;
    clrscr ( );
    f.input_first ( );
    second s;
    f.show(s);
    getch ( );
}
### 输出
NUM OF CLASS FIRST :- 20
NUM OF CLASS SECOND :- 400

### 解释
在本程序中，我们希望在类 first 中创建一个将成为类 second 友元的函数。由于该函数将是类的友元，我们可以在 first 类的函数中使用类 second 的对象。在类 first 中，我们希望函数 show 成为类 second 的友元。由于函数 show 接受一个类 second 的参数，我们必须在定义类 first 之前对类 second 进行前置声明。
行
class second; 起到同样的作用
请注意在类 second 中声明此函数 show。

```
friend void first::show (second);
```

这告诉编译器，类 first 的一个函数 show（由于 first::show）不返回任何内容（void）并且按值接受一个类 second 类型的参数，是 second 类的友元。
由于函数 show 是类 second 的友元，second 类的私有成员函数只能通过对象使用点运算符在 show 函数中使用。但由于函数 show 属于类 first，类 first 的私有数据成员可以直接使用。在 main 函数中，使用类 first 的对象调用该函数并传递一个类 second 的对象。在函数中，num* num（num 是类 first 的）通过调用函数 input_second 赋值给类 second 对象的 num。

/*PROG 6.42 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 1*/
#include <iostream.h>
#include <conio.h>
class second;
class first
{
public :
void silly()
{
cout<<"IN SILLY OF FIRST CLASS "<<endl;
}
friend class second;
};
class second
{
public :
void show(first s)
{
s.silly();
}
};
void main()
{
clrscr();
second s;
first f;
s.show(f);
getch();
}
### 输出
IN SILLY OF FIRST CLASS

### 解释
行 friend class second; 写在类 first 中，告诉编译器类 second 是类 first 的友元，这意味着类 second 的所有函数都可以传递类 first 类型的对象，并使用点运算符使用类 first 的数据成员和函数。在类 second 的 show 函数中，我们传递一个类 first 的对象并调用 first 类的函数 silly。

/* PROG 6.43 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 2 */
#include <iostream.h>
#include <conio.h>
class second;
class first
{
public :
    void fun()
    {
        cout<<"IN FUN OF FIRST"<<endl;
    }
    friend class second;
};

class second
{
    first fri; // OBJECT OF CLASS FIRST
public :
    void show_of_second()
    {
        fri.fun();
    }
};

void main()
{
    clrscr();
    second s;
    s.show_of_second();
    getch();
}
### 输出
IN FUN OF FIRST

### 解释
在这里，我们将类 first 的对象作为类 second 的成员创建。请注意，在 main 中无需创建类 first 的对象。当 s.show_of_second 执行时，它通过使用其数据成员 fri（即类 first 的对象）在 show_of_second 内部调用 fun() 函数。

注意：上述程序在不将类 first 设为类 second 友元的情况下也能运行。但如果不设为友元，你就无法在类 second 中访问类 first 的任何私有数据。

/* PROG 6.44 WHOLE CLASS AS A FRIEND OF ANOTHER CLASS VER 3 */
#include <iostream.h>
#include <conio.h>
class second;
class first
{
    int num;
public :
    void first_fun()
    {
        cout<<"IN FIRST_FUN OF FIRST \n";
        num = 30;
    }
    friend class second;
};
class second
{
public :
    void show1(first & s)
    {
        s.first_fun();
    }
    void show2(first s)
    {
        cout<<"num :="<<s.num<<endl;
    }
};
void main()
{
    second s;
    first f;
    clrscr();
    s.show1(f);
    s.show2(f);
    getch();
}

