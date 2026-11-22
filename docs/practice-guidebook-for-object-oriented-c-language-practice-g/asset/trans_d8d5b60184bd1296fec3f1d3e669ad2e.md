

```cpp
AB::read();
cout<<"Enter C : "; cin>>c;
}
void putdata(int a,int b,int c) {
AB::putdata(a,b); this->c = c;
}
void calculate()
{
ans=a>b?(a>c?a:b):(b>c?b:c);
}
void print()
{
AB::print();
cout<<"\nC = "<<c; res::print();
}
};
void main()
{
Large l; l.read();
l.calculate(); l.print();
}
```

## 6. 理解层次继承概念的程序

```cpp
#include <iostream.h> class Radius
{
protected:
float rad;
public:
void read() {
cout<<"\nEnter radius : "; cin>>rad;
}
void print()
{
cout<<"\nRadius: "<<rad; }
class Circle : public Radius {
private:
float area; float circum;
public:
void read() {
Radius::read(); }
void calculate()
{
area = 3.14 * rad * rad; circum = 2 * 3.14 * rad; }
void print()
{
Radius::print();
cout<<"\nCircle area: "<<area;
cout<<"\nCircle circumference: "<<circum; }
};
class Sphere : public Radius
{
private:
float area; float vol;
public:
void read() {
Radius::read(); }
void calculate()
{
area = 4 * 3.14 * rad * rad;
vol = 4 / 3.0 * 3.14 * rad * rad * rad; }
void print()
{
Radius::print();
cout<<"\nSphere area: "<<area; cout<<"\nSphere volume: "<<vol; }
};
void main()
{
Circle c1;
Sphere s1;
c1.read();
s1.read();
s1.calculate(); c1.calculate(); c1.print();
s1.print();
}
```

## 8 高级与动态多态程序

### 1. 理解派生类中构造函数与析构函数概念的程序

```cpp
// Program 1
#include <iostream.h> class A
{
protected: int a;
public:
A()
{
cout<<"\nHai from Class - A()\n"; a = 0;
}
A(int a)
{
cout<<"\nHai from Class - A(int)\n"; putdata(a);
}
~A()
{
cout<<"\nBye from Class - A()\n"; }
void putdata(int a)
{
this->a = a; }
void print()
{
cout<<"\nA = "<<a; }
};
class B
{
protected: int b;
public: B() {
cout<<"\nHai from Class - B()\n"; b = 0;
}
B(int b)
{
cout<<"\nHai from Class - B(int)\n"; putdata(b);
}
~B()
{
cout<<"\nBye from Class - B()\n"; }
void putdata(int b)
{
this->b = b; }
void print()
{
cout<<"\nB = "<<b; }
};
class AB : public A, public B {
public:
AB() {
cout<<"\nHai from Class - AB()\n"; }
AB(int a,int b) : A(a), B(b)
{
cout<<"\nHai from Class - AB(int,int)\n"; }
~AB()
{
cout<<"\nBye from Class - AB()\n"; }
void putdata(int a,int b)
{
A::putdata(a); B::putdata(b); }
void print()
{
A::print();
B::print();
}
};
void main() {
AB a1,a2(1234,4321); a1.print();
a2.print();
}
```

### 2. 理解虚基类概念的程序

```cpp
// Program 2
#include <iostream.h> #include <string.h> class stud
{
protected:
int rollno;
char name[30];
public:
stud()
{
rollno=0;
strcpy(name,""); }
stud(int r,char n[]) {
rollno=r;
strcpy(name,n); }
void read()
{
cout<<"\nEnter Roll Number and Name\n"; cin>>rollno>>name;
}
void print()
{
cout<<"\nRoll Number: "<<rollno; cout<<"\nName: "<<name;
};
class test : public stud
{
protected:
int regno;
public:
test()
{
regno=0;
}
test(int r1,char n[],int r2) : stud(r1,n) {
regno=r2; }
void read()
{
stud::read();
cout<<"\nEnter Register Number: "; cin>>regno;
}
void print() {
stud::print();
cout<<"\nRegister Number: "<<regno; }
};
void main() {
test t1(100,"Bjarne Stroustrup",12345),t2; t2.read();
t1.print();
t2.print();
}
```

```cpp
#include <iostream.h> class Employee
{
protected:
int no;
char name[30];
public:
void read()
{
cout<<"\nEnter Employee Number: "; cin>>no;
cout<<"\nEnter Employee Name: "; cin>>name;
}
void print()
{
cout<<"\nEmployee Number: "<<no; cout<<"\nEmployee Name: "<<name;
}
};
class RegularSalary : virtual public Employee {
protected:
float basic_pay; float da;
float hra;
float tot_reduction; float net1;
public:
void read()
{
cout<<"\nEnter Basic Pay : "; cin>>basic_pay;
cout<<"\nEnter Dearness Allowance : "; cin>>da;
cout<<"\nEnter House Rent Allowance : "; cin>>hra;
cout<<"\nEnter Total Reduction : "; cin>>tot_reduction;
net1 = (basic_pay + da + hra) - tot_reduction;
}
void print() {
cout<<"\nBasic Pay: "<<basic_pay; cout<<"\nDearness Allowance: "<<da;
cout<<"\nHouse Rent Allowance: "<<hra; cout<<"\nTotal Reduction: "<<tot_reduction;
cout<<"\nNet Regular Salary: "<<net1;
}
};
class ExtraSalary : virtual public Employee
{
protected:
int hr_worked;
float wages_per_hr; float net2;
public:
void read()
{
cout<<"\nEnter Number of Hours Worked: "; cin>>hr_worked;
cout<<"\nEnter Wages Per Hour: ";
cin>>wages_per_hr;
net2 = hr_worked * wages_per_hr;
}
void print()
{
cout<<"\nNumber of Hours Worked: "<<hr_worked;
cout<<"\nWages Per Hour: "<<wages_per_hr;
cout<<"\nNet Extra Salary: "<<net2;
}
};
class TotalSalary : public RegularSalary, public ExtraSalary {
protected:
float salary; public:
void read() {
Employee::read();
RegularSalary::read();
ExtraSalary::read();
salary = net1 + net2;
}
void print() {
Employee::print();
RegularSalary::print();
ExtraSalary::print();
cout<<"\nTotal Salary: "<<salary; }
};
void main()
{
TotalSalary e1; e1.read();
e1.print();
}
```

### 3. 理解虚函数概念的先修程序

```cpp
#include <iostream.h> class base
{
public:
void display() {
cout<<"\nBase Class"; }
};
class derived : public base
{
public:
void display() {
cout<<"\nDerived Class"; } };
void main()
{
base b1,*bp; derived d1,*dp; bp = &b1;
bp->display(); bp = &d1;
bp->display(); dp = &d1;
dp->display(); //dp = &b1; //dp->display();
}
```

### 4. 理解虚函数概念的程序

```cpp
#include <iostream.h> class base
{
public:
virtual void display() {
cout<<"\nBase Class"; } };
class derived : public base
{
public:
void display() {
cout<<"\nDerived Class"; } };
void main() {
base b1,*bp; derived d1,*dp; bp = &b1;
bp->display(); bp = &d1;
bp->display(); dp = &d1;
dp->display(); //dp = &b1; //dp->display();
}
```

### 5. 理解抽象类与纯虚函数概念的程序

```cpp
#include <iostream.h> class circle
{
protected:
float rad;
float ans;
public:
virtual void calculate()=0; //pure virtual
void read()
{
cout<<"Enter Radius = "; cin>>rad;
}
void print()
{
cout<<"\nRadius = "<<rad; cout<<"\nResult = "<<ans;
};
class area : public circle
{
public:
void calculate()
{
ans=3.14*rad*rad;
}
};
class circum : public circle {
public:
void calculate()
{
ans=2*3.14*rad;
}
};
void main()
{
circle *cp;
// circle c1; abstract class area a1;
circum c1;
int choice;
do
{
cout<<"\n\n1. Calculate Circle Area"; cout<<"\n2. Calculate Circle Circumference";
cout<<"\n\n3. Exit";
cout<<"\n\nEnter Choice : ";
cin>>choice;
if(choice==1)
cp = &a1;
else if(choice==2)
cp = &c1;
else if(choice==3)
break;
else
{
cout<<"\n\nInvalid Choice"; continue;
}
}
cp->read();
cp->calculate();
cp->print();
}while(1);
}
```

## 9 格式化与非格式化I/O程序

### 1. 理解非格式化I/O概念的程序

```cpp
// Program 1
#include <iostream.h> void main()
{
char ch;
char str[30];
int i=123,j=321;
cout<<"Enter Character : "; ch = cin.get();
cout<<"\nGiven Character "; cout.put(ch);
cin.get();
cout<<"\nEnter String : "; cin.getline(str,10);
cout<<"\nGiven String is "; cout.write(str,5);
cout<<"\n"<<i<<j<< " "<<j;
}
```

```cpp
// Program 2
#include <iostream.h> #include <string.h> void main()
{
char str[30]="Bjarne Stroustrup"; int i;
for(i=0;i<=strlen(str);i++) {
cout.write(str,i);
cout<<"\n";
}
for(i=strlen(str)-1;i>=0;i--)
{
cout.write(str,i); cout<<"\n";
}
}
```

### 2. 理解格式化I/O概念的程序

```cpp
// Program 1
#include <iostream.h> void main()
{
int i=123,j=4567; cout<<endl;
cout.width(10); cout<<i;
cout.width(10); cout<<j;
}
```

```cpp
// Program 3
#include <iostream.h> void main()
{
float a=12.34,b=567.89; cout.setf(ios::showpoint); cout.precision(3);
cout<<endl;
cout.width(10);
cout<<a;
cout<<b;
cout.width(10);
cout<<b;
}
```

```cpp
// Program 4
#include <iostream.h> void main()
{
int c=123,d=-321;
cout.fill('*');
cout.setf(ios::internal,ios::adjustfield); cout<<endl;
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
cout.setf(ios::left,ios::adjustfield); cout<<endl;
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
cout.setf(ios::right,ios::adjustfield); cout<<endl;
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
}
```

```cpp
// Program 5
#include <iostream.h> void main()
{

