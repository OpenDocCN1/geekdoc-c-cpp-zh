Program 13.23 illustrates this concept of local classes.

# Program 13.23 To illustrate Local Classes

```
#include <iostream.h>
#include <conio.h>

class alpha
{
    private:
    int a;
    public:
    void get()
    {
        cout << "Enter a value for a\n";
        cin >> a;
    }

    void display()
    {
        cout << "\n a = " << a << "\n";
    }
};

int main(void)
{
class beta
{
    private:
    int b;
    public:
    void get()
    {
        cout << "\nEnter a value for b\n";
        cin >> b;
    }

    void display()
    {
        cout << "\n b = " << b << "\n";
    }
};

alpha a;
```