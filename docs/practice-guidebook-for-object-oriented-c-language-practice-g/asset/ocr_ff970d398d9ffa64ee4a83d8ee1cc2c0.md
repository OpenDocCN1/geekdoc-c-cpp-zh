```
cout<<"\nAfter, calling function"; cout<<"\nA = "<<<a<<"\nB = "<<<b; cout<<"\nEnter C and D values\n"; cin>>c>>d;
cout<<"\nBefore, calling function"; cout<<"\nC = "<<<c<<"\nD = "<<<d; swap(c,d);
cout<<"\nAfter, calling function"; cout<<"\nC = "<<<c<<"\nD = "<<<d;
}
```

# 3. Program to understand the concepts of class template

```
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
cout<<"\nA = "<<<a;
cout<<"\nB = "<<<b;
cout<<"\nLarge = "<<<(a>b?a:b);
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
cout<<"\nA = "<<<a;
cout<<"\nB = "<<<b;
cout<<"\nSmall = "<<<(a<b?a:b);
}
};
void main() {
Large2 <int> l1;
Large2 <float> l2;
Large2 <double> l3;
Large2 <char> l4;
Small2 <int, int> s1;
```