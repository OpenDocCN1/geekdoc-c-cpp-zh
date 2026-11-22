```
void f2()
{
    cout << i;
}

int main(void)
{
    int i = 5;
    cout << i;
    return 0;
}
```

Here, variable i is declared before all the three functions f1(), f2() and main(). f1() and f2() can access the value of the variable i. But main() can not, since it has a local variable with the same name.

# Program 7.23 To Illustrate Auto, Static, Extern and Register Storage Classes

```
#include <iostream.h>

extern int i = 10;

void show(void)
{
    cout << " extern i within show() = " << i;
}

void display(void)
{
    int j = 5;
    static int k = 5;

    j++;
    cout << " auto variable j = " << j;
    k++;
    cout << " static variable k = " << k;
}

int main(void)
{
    register int l = 10;

    cout << " register variable l = " << l;
    cout << " extern i in main() = " << i;
    show();
    cout << "After first call to display() \\n \\n";
    display();
    cout << "\\n After second call to display() \\n \\n";
    display();

    return 0;
}
```