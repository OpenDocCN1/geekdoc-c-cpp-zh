```
public:
void myFunc()
{
    cout << "This is B1's myFunc()\\n";
};
class B2 : public A
public:
void myFunc()
{
    cout << "This is B2's myFunc()\\n";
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

Q33. Create a program in which the reference of a base class is used to access a virtual function.

Ans.

```
#include <iostream.h>
class Book
{
public:
virtual void getDescription() { cout<<"Book"<<endl; }
}
class Suspense : public Book
{
public:
virtual void getDescription()
{
cout<<"Suspense " ;
Book::getDescription();
}
};
```