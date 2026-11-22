```
OUTPUT :
(First run)
First con called
Second con called
Press (Alt+F5) to see the function of virtual destructor which are given below :
First con called
Second con called
Second des called
First des called
```

**EXPLANATION :** The output is simple to understand. Note the destructor is virtual but the output is as we expect. Constructor of base class is called first and destructor of derived class is called first.

We have seen earlier that virtual mechanism works only in case of pointers. Same is true with virtual destructor. But before telling you the actual use of virtual destructor we modify the above program as shown below (here constructor are omitted).

```
/*PROG 10.33 DEMO OF VIRTUAL DESTRUCTOR VER 2*/
#include < iostream.h >
#include < conio.h >
class first
{
public :
~first( )
{
cout<<"first des called"<< endl;
}
};
class second : public first
{
char *ptr;
public :
~second( )
{
cout<<"Second des called"<< endl;
}
};
void main( )
{
```