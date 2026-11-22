```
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

# 4. Program to understand the concepts of virtual function

```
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

# 5. Program to understand the concepts of abstract and pure virtual function

```
#include <iostream.h> class circle
{
protected:
float rad;
float ans;
```