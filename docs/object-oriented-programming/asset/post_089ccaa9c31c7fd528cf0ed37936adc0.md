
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

# Q26. Create a program to implement an example of single inheritance with public derivation.

Ans.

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

# Q27. Create a program that displays an example of single inheritance with private derivation.

Ans.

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

# Q28. Create a program that displays an example of single inheritance with protected derivation.

Ans.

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

# Q29. Create a program in which you enter personal and exam related information of a candidate, and the program displays the result of exam of the candidate.

Ans.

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

# Q30. Create a program to show an example of multiple inheritance.

Ans.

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

# Q31. Create a base class called Shape, which contains the methods to calculate the area of various figures. Now, derive two classes, namely Rectangle and Triangle, from the Shape class and override the base class (Shape) methods in these classes to accept the values for the sides of the shape and then calculate the area of that shape..

Ans.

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

# Q32. Create a program in which the reference of a base class is used to access a virtual function.

Ans.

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

# Q33. Create a program in which the reference of a base class is used to access a virtual function.

Ans.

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

# Introducing Java Programming Language

## OBJECTIVES

- Understand the variation from C++ to Java programming language
- Learn about the Java byte code and Java Virtual Machine (JVM)
- Explore the datatypes, variables, and literals supported in Java
- Explore arrays

As a Java programmer, you may need to create programs to process information of similar types. For example, you have to create a program to store roll numbers of 25 students in a class. All the roll numbers are of numeric type; therefore, they should be stored in integer data type. Now, you declare 25 variables to store 25 roll numbers. Declaring and remembering such a large number of variables is a very tedious task. To get rid of this kind of hectic work, Java provides arrays. Using arrays, you can use only a single variable to store large numbers of elements of same data type. However, you cannot delete the elements stored in an array.

The chapter begins with the discussion of the need and consequent evolution of Java. Moreover, the chapter also helps in comparing Java with other programming languages such as C and C++ and states the features of Java. The Java environment comprising of Java Development Kit (JDK), Java Platform components, and types of programs, which are also discussed. You also explore the concept of byte code, which makes Java to achieve platform independency, and JVM that in turn executes the byte code. You also explore about the concepts of datatypes, variables, and literals supported in Java. At last, you learn about the concept, declaration, and initialization of arrays and its types.

### 3.1 Stepping Forward from C++ to Java

When OOP concept was added to C programming language, it became C++, and programmers had a new programming language to work with. C++ allows programmers to deal with complex programs, and object-oriented code which helped to solve many other problems as well. C++ was developed by Bjarne Stroustrup at AT & T Bell Laboratories in Murray Hill, New Jersey, USA, in early 1980s. C++ is an extension of C with major addition of the class construct feature of Simula67. Since the major additional feature with respect to class was, Stroustrup initially called the new language as C with classes. However, later in 1983, the name changed to C++.

C++ became popular among programmers and most of the programmers felt that C++ is the perfect programming language and no other programming language could be better than C++. However, the programming environment itself was about to undergo a great change with the popularization of an immense new programming environment: the Internet. With the evolution of Internet, the need of a programming language arose that could be used in the
