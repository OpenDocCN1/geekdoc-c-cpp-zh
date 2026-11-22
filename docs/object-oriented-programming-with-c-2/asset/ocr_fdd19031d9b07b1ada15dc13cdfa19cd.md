![](bbox=[0.25, 0.06, 0.68, 0.2])

In general, in multiple inheritance there can be more than two base classes also:

# EXAMPLE

![](bbox=[0.25, 0.27, 0.68, 0.4])

Here the class book is inherited from both publisher and author classes.

# Program 16.3 To Illustrate Multiple Inheritance

```
#include <iostream.h>
#include <stdio.h>
class publisher
{
    protected:
        char pname[40];
        char place[20];
    public:
        void get();
        void display();
};
void publisher :: get()
{
    cout << "Enter publisher name and place \n";
    cin >> pname >> place;
}
void publisher :: display()
{
    cout << "Publisher's Name = " << pname << "\n";
    cout << "Place = " << place << "\n";
}
```