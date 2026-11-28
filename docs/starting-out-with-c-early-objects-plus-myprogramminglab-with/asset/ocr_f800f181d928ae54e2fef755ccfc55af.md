# 15.6 What will the following program display?

```
#include <iostream>
using namespace std;
class Base
{
protected:
int baseVar;
public:
Base(int val = 2) { baseVar = val; }
int getVar() const { return baseVar; }
};
class Derived : public Base
{
private:
int deriVar;
public:
Derived(int val = 100) { deriVar = val; }
int getVar() const { return deriVar; }
};
int main()
{
Base *optr;
Derived object;
optr = &object;
cout << optr->getVar() << endl;
return 0;
}
```

# 15.7 How can you tell from looking at a class declaration that a virtual member function is pure?

# 15.8 What makes an abstract class different from other classes?

15.9 Examine the following abstract classes. The table lists the variables that are members of the Third class (some are inherited). Complete the table by filling in the access specification each member will have in the Third class. Write “inaccessible” if a member is inaccessible to the Third class.

```
class First
{
private:
int a;
protected:
double b;
public:
long c;
};
class Second : protected First
{
private:
int d;
```