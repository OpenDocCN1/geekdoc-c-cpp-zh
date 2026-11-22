
```
void main()
{
clrscr();
second s(10,20);
s.sshow();
getch();
}
OUTPUT:
Con of first called
Con of second called
fa=10
sa=20
```

EXPLANATION: When statement second s ( 10, 20 ); object s calls the parameterized constructor of class second and passes parameters 10 and 20. Inside the constructor they are assigned to a and b. Before entering into the body of constructor, first (a) calls the constructor of class first and passes a as argument. Inside the class first it is assigned to fa and con of first class is displayed. When control enters into the constructor and assigns b to sa. When sshow of class second is called, it first calls the fshow of class first.

```
#include <iostream.h>
#include <conio.h>
class first
{
int fa;
public :
first ( int x)
{
fa=x;
cout << "Con of first called" << endl;
}
void fshow( )
{
cout << "fa=" << fa << endl;
}
};
class second : public first
{
int sa;
public :
 second (int a) : first (a%10), sa(a/10)
 {
 cout << "Con of second called" << endl;
 }
 void sshow ()
 {
 fshow();
 cout << "sa=" << sa << endl;
 }
};

void main ()
{
 clrscr ();
 second s(234);
 s.sshow ();
 getch ();
}

OUTPUT:
Con of first called
Con of second called
fa=4
sa=23
```

EXPLANATION: The program is same in the previous but here we have not taken two arguments for the constructor of class `second`. In the earlier version of this program, by counting the number of arguments in both the classes we chose to keep number of arguments in the constructor of derived class `second`. But here we just take one argument in the constructor of class `second` 234 which `s` collected in formal parameter `a`. From this constructor of `second` class, constructor of `first` class is called passing `a%10` as argument and `a/10` is assigned to `sa` of class `second`.

```
#include <iostream.h>
#include <conio.h>
#include <string.h>
class first
{
 int fa;
public :
    first(int x)
    {
        fa=x;
        cout<<"Con of first called"<<endl;
    }
    void fshow( )
    {
        cout<<"fa="<<fa<<endl;
    }
};
class second
{
    int sa;
    float sb;
public :
    second(int a, float b):sa(a),sb(b)
    {
        cout<<"Con of second called"<<endl;
    }
    void sshow( )
    {
        cout<<"sa="<<sa<<endl;
        cout<<"sb="<<sb<<endl;
    }
};
class third :public first, public second
{
    char str[10];
public :
    third(char* s, int x, int y, float z):first(x),
    second(y, z)
    {
        strcpy(str,s);
        cout<<"Con of third called"<<endl;
    }
    void tshow( )
    {
        fshow( );
        sshow( );
        cout << "str=" << str << endl;
    }
};
void main()
{
clrscr();
third t("Welcome",10,20,34.5f);
t.tshow();
getch();
}
```

OUTPUT:
Con of first called
Con of second called
Con of third called
fa=10
sa=20
sb=34.5
str=Welcome

![](img/c847567204fa5bd1eb37c1263c328704_471_0.png)

Figure 9.14. Output screen of program 9.36

EXPLANATION: When statement third t ("Welcome", 10, 20, 34.5f); executes, parameterized constructor of class third is called and ("Welcome", 10, 20, 34.5f) are passed. Inside the constructor of t they are collected in formal parameter s, x, y and z respectively. From the constructor of class third constructor of class first is called with x as an argument. In the class first this x is assigned to fa and cout displays Con of first called. Control comes back to constructor of class third which now calls constructor of class second passing parameters y and z. Inside the constructor of class second they are assigned to sa and sb and Con of second called is displayed. When control returns to constructor of class third, it enters into its body and assigns s to str and displays Con of third called.

## 9.8 CONTAINERSHIP

We can create object of one class into another and that object will be a member of the class. This type of relationship between classes is known as has_a relationship as one class contains object of another class. The inheritance which we have seen till now is considered kind_of or is_a relationship.

```
#include <iostream.h>
#include <conio.h>
class first
{
public :
void showf()
{
cout << "Hello from first" << endl;
}
};
class second
{
first f;
public :
second()
{
f.showf();
}
};
void main()
{
clrscr();
second s;
getch();
}
OUTPUT:
Hello from first
```

EXPLANATION: In the class second we have an object of class first. This is another type of inheritance we are witnessing. This type of inheritance is known as has_a relationship as we say that class second has an object of class first as its member. From this object f we call the function of class first.

```
#include <iostream.h>
#include <conio.h>
class first
{
private :
int num;
public :
void showf()
{
cout << "Hello from first" << endl;
cout << "num=" << num << endl;
}
int &getnum()
{
return num;
}
};
class second
{
first f;
public :
second()
{
f.getnum() = 20;
f.showf();
}
};
void main()
{
clrscr();
second s;
getch();
}
OUTPUT:
Hello from first
num=20
```

EXPLANATION: With the help of containership we can only use public data members/function of the class but not protected or private. In the first class we have returned the reference with the help of getnum function. In the default constructor of class second we assign value of 20 to num of first class by calling the function getnum. Then we show if we call to showf.

```
#include <iostream.h>
#include <conio.h>

class first
{
private :
 int num;
public :
 void showf( )
 {
 cout<<"Hello from first"<<endl;
 cout<<"num="<< num <<endl;
 }
 int &getnum( )
 {
 return num;
 }
};

class second
{
 first f;
public :
 second( )
 {
 f.getnum( )= 200;
 f.showf( );
 }
};

void main( )
{
 clrscr( );
 second s;
 getch( );
}

OUTPUT:
Hello from first
num=200
```

EXPLANATION: With the help of containership we can only use public data member/function of the class but not protected or private. In the first class we have returned the reference with the help of getnum function. In the default constructor of class second we assign the value of 200 to num of first class by calling the function getnum. Then we show by calling showf.

## 9.9 PONDERABLE POINTS

- 1. Inheritance is the mechanism of deriving new class from an existing class. The old class and new class is known as in pair : super-sub, base-derived, parent-child.
- 2. Inheritance provides the idea of reusability. Code once written can be used again and again in several different classes.
- 3. C++ provides support for : single level and multilevel inheritance, multiple inheritance, hierarchical inheritance, hybrid inheritance.
- 4. Private members are never inherited.
- 5. Virtual base class is used to avoid duplicity of data members into the target derived class.
- 6. In an inheritance hierarchy constructor of base class is called first, then constructor of derived class is called.
- 7. In an inheritance hierarchy destructor of derived class is called first, then destructor of base class is called.
- 8. Containership allows us to use an object of one class as a member of another class. This type of containership provides the idea of has_a relationship or nesting of classes.

![](img/c847567204fa5bd1eb37c1263c328704_475_0.png)

### A. True and False :

- 1. Public variables can be accessed from anywhere in the program.
- 2. Inheritance helps in maintenance of code.
- 3. A derived class is often called sub-class because it represents a subset of its base class.
- 4. A pointer to base class can point to an object of a derived class of that base class.
- 5. If no constructor is specified for a derived class, then object of derived class will use constructor in the base class.
- 6. An object of derived class cannot access public members of the base class using dot operator.
- 7. In multiple inheritances, all the constructors are invoked in the reverse of derivation and destructor are invoked in the same order.
- 8. It is not possible to assign a base class pointer to a derived class object.
- 9. Sub classes can access protected members of a base class but not private members.
- 10. When name clash occurs in multiple inheritances, the ambiguity is resolved by using scope resolution operator.
- 11. A function that is declared as a friend of a base class can be inherited by the derived class.
- 12. Sub-classes can access private members of a parent class, but not protected members.
