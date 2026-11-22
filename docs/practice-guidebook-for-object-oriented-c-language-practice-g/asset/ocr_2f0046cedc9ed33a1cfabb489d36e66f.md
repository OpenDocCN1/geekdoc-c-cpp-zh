```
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

```
// Program 2
#include <iostream.h> class Book
{
private:
int isbn; char name[30]; char author[30]; static int tot_book;
public:
void read()
{
cout<<"\nEnter ISBN, Book & Author Name one by one'n"; cin>>isbn>>name>>author;
tot_book++;
}
void print()
{
```