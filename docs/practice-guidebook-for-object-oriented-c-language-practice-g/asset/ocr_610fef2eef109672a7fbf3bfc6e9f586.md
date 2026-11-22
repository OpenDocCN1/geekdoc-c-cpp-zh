```
#include <iostream.h> class complex
{
private:
float real; float img;
public:
void read() {
cout<<"nEnter Complex Number (Real, Img)n"; cin>>real>>img;
}
void print()
{
cout<<"nThe Complex Number is "<<<real; if(img>=0)
cout<<"+"+";
cout<<img<<"i";
}
friend complex operator + (complex,complex); };
complex operator + (complex c1,complex c2) { complex t;
t.real = c1.real + c2.real;
t.img = c1.img + c2.img;
return t;
}
void main() {
complex c1,c2,c3;
c1.read();
c2.read();
c3=c1+c2;
c1.print();
c2.print();
c3.print();
}
```

# 7. Program to understand the concepts of relational operator overloading using friend function

```
#include <iostream.h>
class complex {
private:
float real;
float img;
public:
void read() {
cout<<"nEnter Complex Number (Real, Img)n"; cin>>real>>img;
}
void print() {
cout<<"nThe Complex Number is "<<<real;
if(img>=0)
```