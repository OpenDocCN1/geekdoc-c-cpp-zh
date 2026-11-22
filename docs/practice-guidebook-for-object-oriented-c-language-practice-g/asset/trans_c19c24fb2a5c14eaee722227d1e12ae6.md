

```cpp
cout<<"\nEnter Name and Age\n"; cin>>name>>age;
}
void print()
{
cout<<"\nName = "<<name; cout<<"\nAge = "<<age;
};
void main()
{
person p[25];
int n,i;
cout<<"\nEnter Number of Persons: ";
cin>>n;
cout<<"\nEnter "<<n<<" Person Details one by one\n";
for(i=0;i<n;i++)
p[i].read();
cout<<"\nPersons details\n";
for(i=0;i<n;i++)
p[i].print();
}
```

## 8. 程序：理解向成员函数传递参数的概念

```cpp
#include <iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print() {
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+"<<img;
cout<<img<<"i";
}
void putdata(float r,float i)
{
real = r; img = i;
}
};
void main()
{
complex c1,c2;
c1.read();
c2.putdata(143,786);
c1.print();
c2.print();
}
```

## 9. 程序：理解成员函数重载的概念

```cpp
#include <iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print()
{
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+" ;
cout<<img<<"i";
}
void putdata(float r,float i)
{
real = r;
img = i;
}
void putdata(float v)
{
real = img = v; // putdata(v,v);
}
void putdata()
{
real = img = 0; // pudata(0);
}
};
void main()
{
complex c1,c2,c3; c1.putdata(1.2,3.4); c2.putdata(5.6); c3.putdata();
c1.print();
c2.print();
c3.print();
}
```

## 10. 程序：理解默认参数成员函数的概念

```cpp
#include <iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print()
{
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+"<<img;
cout<<img<<"i";
}
void putdata(float r =0,float i = 0)
{
real = r; img = i;
}
};
void main()
{
complex c1,c2,c3;
c1.putdata(1.2,3.4);
c2.putdata(5,6);
c3.putdata();
c1.print();
c2.print();
c3.print();
}
```

## 11. 程序：理解返回值（成员函数）的概念

```cpp
#include<iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print()
{
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+"<<img;
cout<<img<<"i";
}
float getreal()
{
return real;
}
float getimg()
{
return img;
}
};
void main()
{
complex c1,c2;
c1.read();
c2 = c1;
c1.print();
cout<<"\nReal Part = "<<c1.getreal();
cout<<"\nImaginary Part = "<<c2.getimg();
c2.print();
}
```

## 12. 程序：理解将对象作为参数传递的概念

```cpp
#include <iostream.h>
class complex
{
private:
float real;
float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print() {
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+"<<img;
cout<<img<<"i";
}
void putdata(float r,float i)
{
real = r;
img = i;
}
void add(complex c)
{
real = real + c.real; img = img + c.img;
}
};
void main()
{
complex c1,c2;
c1.putdata(1.2,3.4);
c2.putdata(5.6,7.8);
c1.print();
c2.print();
c1.add(c2); // c1=c1+c2;
c1.print();
c2.print();
}
```

## 13. 程序：理解返回对象的概念

```cpp
#include<iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print()
{
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+"<<img;
cout<<img<<"i";
}
void putdata(float r =0,float i = 0)
{
real = r;
img = i;
}
complex add(complex c)
{
complex t;
t.real = real + c.real; t.img = img + c.img; return t;
/* c.real = real + c.real; c.img = img + c.img; return c; */
}
};
void main()
{
complex c1,c2,c3;
c1.putdata(1.2,3.4);
c2.putdata(5.6,7.8);
c1.print();
c2.print();
c3.print();
c3=c1.add(c2); // c3=c1+c2;
c1.print();
c2.print();
c3.print();
}
```

## 14. 程序：理解友元函数的概念

```cpp
// Program 1
#include <iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
friend void printcomplex(complex);
};
void printcomplex(complex c)
{
cout<<"\nThe Complex Number is "<<c.real;
if(c.img>=0)
cout<<"+";
cout<<c.img<<"i";
}
void main()
{
complex c1;
c1.read();
printcomplex(c1);
}
```

```cpp
// Program 2
#include <iostream.h>
class complex
{
private:
float real; float img;
public:
void read() {
cout<<"\nEnter Complex Number (Real, Img)\n"; cin>>real>>img;
}
void print()
{
cout<<"\nThe Complex Number is "<<real; if(img>=0)
cout<<"+";
cout<<img<<"i";
}
void putdata(float r = 0,float i = 0)
{
real = r; img = i;
}
friend complex add(complex,complex);
};
complex add(complex c1,complex c2) {
complex t;
t.real = c1.real + c2.real;
t.img = c1.img + c2.img;
return t;
}
void main()
{
complex c1,c2,c3;
c1.putdata(1.2,3.4);
c2.putdata(5.6,7.8);
c1.print();
c2.print();
c3.print();
c3=add(c1,c2); // c3=c1+c2;
c1.print();
c2.print();
c3.print();
}
```

## 15. 程序：理解静态成员变量或类变量的概念

```cpp
// Program 1
#include <iostream.h>
class circle
{
private:
float rad;
static float area;
public:
void read()
{
cout<<"\nEnter Radius: "; cin>>rad;
}
void calculate()
{
area = 3.14 * rad * rad;
}
void print()
{
cout<<"\nRadius: "<<rad; cout<<"\nArea: "<<area;
}
};
float circle::area;
void main()
{
circle c1,c2;
c1.read();
c2.read();
c1.calculate();
c1.print();
c2.print();
c2.calculate();
c2.print();
c1.print();
}
```

```cpp
// Program 2
#include <iostream.h>
class Book
{
private:
int isbn;
char name[30]; char author[30];
public:
static int tot_book; void read()
{
cout<<"\nEnter ISBN, Book & Author Name one by one\n"; cin>>isbn>>name>>author;
tot_book++;
}
void print()
{
cout<<"\nISBN = "<<isbn; cout<<"\nName = "<<name; cout<<"\nAuthor = "<<author;
}
};
int Book::tot_book=100;
void main()
{
Book b1,b2;
cout<<"\nTotal Number of Books: "<<Book::tot_book; b1.read();
b2.read();
b1.print();
b2.print();
cout<<"\nTotal Number of Books: "<<Book::tot_book;
}
```

## 16. 程序：理解静态成员函数或类函数的概念

```cpp
// Program 1
#include <iostream.h>
class circle
{
private:
float rad;
static float area;
public:
void read()
{
cout<<"\nEnter Radius: "; cin>>rad;
}
void calculate()
{
area = 3.14 * rad * rad;
}
void print()
{
cout<<"\nRadius: "<<rad; cout<<"\nArea: "<<area;
}
static void showarea()
{
cout<<"\nArea: "<<area;
};
float circle::area;
void main()
{
circle::showarea();
circle c1,c2;
c1.read();
c2.read();
c1.calculate(); c1.print();
c2.calculate(); c2.print();
}
```

```cpp
// Program 2
#include <iostream.h>
class Book
{
private:
int isbn; char name[30]; char author[30]; static int tot_book;
public:
void read()
{
cout<<"\nEnter ISBN, Book & Author Name one by one\n"; cin>>isbn>>name>>author;
tot_book++;
}
void print()
{
cout<<"\nISBN = "<<isbn; cout<<"\nName = "<<name; cout<<"\nAuthor = "<<author;
}
static void available_book() {
cout<<"\nTotal Book = "<<tot_book; }
};
int Book::tot_book;
void main()
{
Book::available_book(); Book b1,b2;
b1.available_book(); b1.read();
b1.available_book(); b2.read();
b2.available_book(); b1.print();
b2.print();
Book::available_book();
}
```

## 4 构造函数与析构函数程序

### 1. 程序：理解构造函数的概念

```cpp
// Program 1
#include <iostream.h>
class distance
{
private:
float feet;
float inches;
public:
distance() // default constructor {
feet=0; inches=0; }
void read()
{
cout<<"\nEnter Distance (Feet Inches)\n"; cin>>feet>>inches;
}
void print()
{
cout<<"\nThe Distance is "<<feet<<" "<<inches<<"\n";
};
void main()
{
distance d1;
d1.print();
d1.read();
d1.print();
}
```

```cpp
#include <iostream.h>
class date
{
private:
int dd; int mm; int yyyy;
public:
date()
{
dd = 30;
mm = 12; yyyy = 1950;
}
void read()
{
cout<<"\nEnter Date (dd mm yyyy)\n"; cin>>dd>>mm>>yyyy;
}
void print()
{
cout<<"\nThe Date is "<<dd<<"-"<<mm<<"-"<<yyyy;
}
};
void main()
{
date d1;
d1.print();
d1.read();
d1.print();
}
```

### 2. 程序：理解析构函数的概念

```cpp
#include <iostream.h>
class distance
{
private:
int feet;
float inches;
public:
distance() {
feet=0; inches=0; }
~distance()
{
cout<<"\nObject is Deleted\n";
}
void read()
{
cout<<"\nEnter Distance (Feet Inches)\n"; cin>>feet>>inches;
}
void print()
{
cout<<"\nThe Distance is "<<feet<<" "<<inches<<"\n";
}
};
```

