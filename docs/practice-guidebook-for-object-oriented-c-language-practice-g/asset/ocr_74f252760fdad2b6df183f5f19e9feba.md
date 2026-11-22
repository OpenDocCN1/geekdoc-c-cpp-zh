```
};
void fun()
{
distance d1,d2; }
void main()
{
distance d1,d2;
d1.print();
d2.print();
fun();
d1.print();
d2.print();
fun();
}
```

# 3. Program to understand the concepts of constructor overloading

```
// Program 1
#include <iostream.h> class date
{
private:
int dd; int mm; int yyyy;
public:
date()
{
dd = 0;
mm = 0;
yyyy = 0;
}
date(int d,int m,int y) {
dd = d; mm = m; yyyy = y;
}
void read()
{
cout<<"<"\nEnter Date (dd mm yyyy)";n";
cin>>dd>>mm>>yyyy;
}
void print() {
cout<<"<"\nThe Date is "<"<dd<"<mm<"<yyyy;
};
void main()
{
date d1,d2(30,12,1950),d3(15,8,1872),d4(21,2,1978); d1.print();
}
```