# 13.21 Invoking Member Functions through Pointers to Them

We know that the name of a normal function gives its address and it can be assigned to an appropriately declared pointer variable. The function can then be called through the pointer. We can extend the same principle even to the member functions of classes. We can invoke member functions through their pointers indirectly. Program 13.28 demonstrates this.

# Program 13.28 To Illustrate Invoking Member Functions through Pointers to Them

```
#include <iostream.h>
#include <conio.h>

class temp
{
    private:
    int i;
    float f;
    char c;
    public:
    void get()
    {
    cin >> i >> f >> c;
    }
    void display()
    {
    cout << i << "\n";
    cout << f << "\n";
    cout << c << "\n";
    }
};

int main(void)
{
    clrscr();
    temp t;
    void (temp::*p)() = &temp::get;
    void (temp::*q)() = &temp::display;
    cout << "Enter i, f and c of t \n";
    (t.*p)();
    cout << "The values of t = \n";
    (t.*q)();
    getch();
    return 0;
}
```