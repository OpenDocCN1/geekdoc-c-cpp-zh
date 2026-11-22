

```cpp
float c=12.34,d=-.43210;
cout.setf(ios::uppercase);
cout.setf(ios::scientific,ios::floatfield); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout.setf(ios::fixed,ios::floatfield); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout<<d;
}
```

```cpp
// Program 6
#include <iostream.h> void main()
{
int c=123,d=-321;
cout.setf(ios::showpos);
cout.setf(ios::dec,ios::basefield); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout<<d;
cout.setf(ios::oct,ios::basefield); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout<<d;
cout.setf(ios::uppercase);
cout.setf(ios::hex,ios::basefield); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout<<d;
cout.unsetf(ios::uppercase); cout<<endl;
cout.width(20);
cout<<c;
cout.width(20);
cout<<d;
}
```

- 3. 使用操纵符理解格式化输入/输出概念的程序

```cpp
#include <iostream.h> #include <iomanip.h> void main()
{
float x=123.45;
int y = 123;
cout<<setiosflags(ios::showpoint); cout<<setprecision(3)<<setfill('*');
cout<<endl<<setw(10)<<x<<endl; cout<<resetiosflags(ios::showpoint);
cout<<endl<<setw(10)<<x<<endl; cout<<setiosflags(ios::showbase);
cout<<setiosflags(ios::hex);
cout<<endl<<setw(10)<<y<<endl; cout<<resetiosflags(ios::showbase);
cout<<endl<<setw(10)<<y<<endl;
}
```

## 10 文件处理程序

- 1. 理解文件写入概念的程序

```cpp
// Program 1
#include <fstream.h> void main()
{
ofstream outfile;
outfile.open("cppxpert.dat"); outfile<<"Bjarne Stroustrup\n"; outfile.close();
}
```

```cpp
// Program 2
#include <fstream.h> void main()
{
fstream outfile("cppxpert.dat",ios::out); outfile<<"Bjarne Stroustrup\n"; outfile.close();
}
```

```cpp
// Program 3
#include <fstream.h> void main()
{
fstream outfile("cppxpert.dat",ios::app); outfile<<"Bjarne Stroustrup\n"; outfile.close();
}
```

- 2. 读取指定文件内容的程序

```cpp
#include <fstream.h> void main()
{
char fn[30]; ifstream infile; char ch;
cout<<"\nEnter file name: "; cin>>fn;
infile.open(fn);
if(infile.fail())
{
cout<<"\nFile not found"; return;
}
do
{
ch = infile.get(); cout<<ch;
} while(!infile.eof());
infile.close();
}
```

- 3. 从 val.dat 文件计算数字之和与平均值的程序。val.dat 的内容为 10 45 78 ...

```cpp
#include <fstream.h> void main()
{
fstream infile("val.dat",ios::in); int x,sum=0,n=0;
float avg;
if(infile.fail())
{
cout<<"\nFile not found"; return;
}
do
{
infile>>x;
if(infile.eof())
break;
cout<<endl<<x;
sum+=x;
n++;
} while(1);
avg = sum / (float)n;
cout<<endl<<"N = "<<n;
cout<<endl<<"Sum = "<<sum;
cout<<endl<<"Average = "<<avg;
}
```

- 4. 理解二进制文件写入和读取概念的程序

```cpp
#include <fstream.h>
void main() {
fstream inoutfile;
char a;
int b;
float c;
double d;
inoutfile.open("test.bin",ios::binary|ios::out);
a = 'A';
b = 123;
c = 1.23;
d = 12.3;
inoutfile.write(&a, sizeof(a));
inoutfile.write((char*)&b, sizeof(b));
inoutfile.write((char*)&c, sizeof(c));
inoutfile.write((char*)&d, sizeof(d));
inoutfile.close();
inoutfile.open("test.bin",ios::binary|ios::in);
if(inoutfile.fail()) {
cout<<"\nFile not found";
return;
}
inoutfile.read(&a, sizeof(a));
inoutfile.read((char*)&b, sizeof(b));
inoutfile.read((char*)&c, sizeof(c));
inoutfile.read((char*)&d, sizeof(d));
cout<<"\nnA = "<<a;
cout<<"\nnB = "<<b;
cout<<"\nnC = "<<c;
cout<<"\nnD = "<<d;
inoutfile.close();
}
```

- 5. 理解随机访问文件处理概念的程序。alpha.dat 的内容为 abcdefghijkl ....

```cpp
#include <fstream.h>
void main() {
ifstream infile("alpha.dat");
char c;
int i=0;
while(!infile.eof()) {
infile.seekg(i,ios::cur);
c = infile.get();
cout<<endl<<c;
i = i + 2;
}
infile.seekg(0,ios::beg);
cout<<endl<<infile.tellg();
infile.seekg(0,ios::end);
cout<<"\n"<<"File Size: "<<infile.tellg();
infile.close();
}
```

- 6. 理解命令行参数概念的程序

```cpp
#include <iostream.h>
void main(int argc,char *argv[]) {
int i;
cout<<"\nNumber of Argument is "<<argc; for(i=0;i<argc;i++)
cout<<endl<<argv[i];
}
```

- 7. 使用命令行参数读取指定文件内容的程序

```cpp
#include <fstream.h>
void main(int argc,char *argv[]) {
ifstream infile; char ch;
if(argc!=2)
{
cout<<"\nUsage: FREAD <file_name>"; return;
}
infile.open(argv[1]);
if(infile.fail())
{
cout<<"\nThe file "<<argv[1]<<" is not found"; return;
}
do
{
ch = infile.get(); cout<<ch;
} while(!infile.eof());
infile.close();
}
```

## 11 模板程序

- 1. 理解函数模板概念的先修程序

```cpp
#include <iostream.h> void swap(int &x,int &y) {
int t; t = x; x = y; y = t;
}
void main() {
int a,b;
cout<<"\nEnter A and B values\n"; cin>>a>>b;
cout<<"\nBefore, calling function"; cout<<"\nA = "<<a<<"\nB = "<<b; swap(a,b);
cout<<"\nAfter, calling function"; cout<<"\nA = "<<a<<"\nB = "<<b;
}
```

- 2. 理解函数模板概念的程序

```cpp
#include <iostream.h> template <class T> void swap(T &x,T &y) {
T t;
t = x; x = y; y = t;
}
void main() {
int a,b;
float c,d;
cout<<"\nEnter A and B values\n"; cin>>a>>b;
cout<<"\nBefore, calling function"; cout<<"\nA = "<<a<<"\nB = "<<b; swap(a,b);
cout<<"\nAfter, calling function"; cout<<"\nA = "<<a<<"\nB = "<<b; cout<<"\nEnter C and D values\n"; cin>>c>>d;
cout<<"\nBefore, calling function"; cout<<"\nC = "<<c<<"\nD = "<<d; swap(c,d);
cout<<"\nAfter, calling function"; cout<<"\nC = "<<c<<"\nD = "<<d;
}
```

- 3. 理解类模板概念的程序

```cpp
#include <iostream.h> template <class T> class Large2
{
private:
T a;
T b;
public:
void read() {
cout<<"\nEnter two numbers\n"; cin>>a>>b;
}
void print()
{
cout<<"\nA = "<<a;
cout<<"\nB = "<<b;
cout<<"\nLarge = "<<(a>b?a:b);
}
};
template <class T1, class T2>
class Small2
{
private:
T1 a;
T2 b;
public:
void read() {
cout<<"\nEnter two numbers\n"; cin>>a>>b;
}
void print() {
cout<<"\nA = "<<a;
cout<<"\nB = "<<b;
cout<<"\nSmall = "<<(a<b?a:b);
}
};
void main() {
Large2 <int> l1;
Large2 <float> l2;
Large2 <double> l3;
Large2 <char> l4;
Small2 <int, int> s1;
Small2 <int, float> s2;
Small2 <float, int> s3;
Small2 <float, float> s4; Small2 <double, double> s5; l1.read();
l1.print();
l2.read();
l2.print();
l2.read();
l3.read();
l3.print();
l4.read();
l4.print();
s1.read();
s1.print();
s2.read();
s2.print();
s3.read();
s3.print();
s4.read();
s4.print();
s5.read();
s5.print();
}
```

## 12 杂项程序

- 1. 理解访问全局变量概念的程序

```cpp
#include <iostream.h> int a = 100;
void main() {
int a = 10;
cout<<"\nA = "<<a; cout<<"\nA = "<<::a;
}
```

- 2. 理解 this 关键字概念的先修程序

```cpp
#include <iostream.h> class A {
private:
int a;
public:
void read()
{
cout<<"\nEnter A Value: "; cin>>a;
}
void print()
{
cout<<"\nA = "<<a;
}
void putdata(int a)
{
a = a;
}
};
void main() {
A a1;
a1.read();
a1.print();
a1.putdata(12345); a1.print();
}
```

- 3. 理解 this 关键字概念的程序

```cpp
#include <iostream.h> class A
{
private:
int a;
public:
void read() {
cout<<"\nEnter A Value: "; cin>>a;
}
void print()
{
cout<<"\nA = "<<a; }
void putdata(int a)
{
this->a = a; }
};
void main()
{
A a1;
a1.read();
a1.print();
a1.putdata(12345);
a1.print();
}
```

- 4. 理解从派生类对象调用基类方法概念的程序

```cpp
#include <iostream.h> class stud
{
protected:
int regno;
char name[30];
public:
void read()
{
cout<<"\nEnter Register Number: "; cin>>regno;
cout<<"\nEnter Name: ";
cin>>name;
}
void print()
{
cout<<"\nRegister Number: "<<regno; cout<<"\nName: "<<name;
}
class personal_info : public stud {
private:
char addr[70]; char place[30];
public:
void read()
{
stud::read();
cout<<"\nEnter Address: "; cin>>addr; cout<<"\nEnter Place: "; cin>>place;
}
void print()
{
stud::print();
cout<<"\nAddress: "<<addr; cout<<"\nPlace: "<<place;
}
};
void main()
{
personal_info p1; p1.read();
p1.print();
p1.stud::print();
}
```

- 5. 理解插入和提取运算符重载概念的程序

```cpp
#include <iostream.h> class distance
{
private:
float feet; float inches;
public:
distance() {
feet=0; inches=0; }
void read()
{
cout<<"\nEnter Distance (Feet Inches)"; cin>>feet>>inches;
}
```

