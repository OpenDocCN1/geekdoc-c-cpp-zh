![](bbox=[0.21, 0.05, 0.58, 0.19])

# EXAMPLE

![](bbox=[0.22, 0.23, 0.6, 0.36])

The class account is the base class for both SB_ACC and CUR_ACC classes.

# Program 16.5 To Illustrate Hierarchical Inheritance

```
#include <iostream.h>
class account
{
protected:
    int accno;
    char name[20];
public:
    void get()
    {
        cout << "Enter accno and name \n";
        cin >> accno >> name;
    }
    void display()
    {
        cout << accno << name;
    }
};
class sb_acc : public account
{
private:
    float roi;
public:
    void get()
```