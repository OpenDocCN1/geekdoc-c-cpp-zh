```
void sub_show()
{
    sup_show();
    cout << " < sub_a = " << sub_a << endl;
}
};
void main()
{
    clrscr();
    sub obj;
    obj.sub_input(20,50);
    obj.sub_show();
    getch();
}
OUTPUT :
sup_a=50
sub_a = 20
```

EXPLANATION : In the previous program we manipulated the value of x and passed this value to input function of class supper. But here in the sub_input function we have taken two inputs : one for super class and one for itself. Either value can be used in either manner. Here when sub_input function is called with the 20 and 50, they are collected in x and y. In the function sub_input the value of y is passed to function sup_input and value of x is assigned to sub_a. Later we display the values using sub_show function.

```
/* PROG 9.8 DEMO OF SINGLE LEVEL INHERITANCE VER 8 */
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public:
    void input(int x)
    {
        sup_a=x;
    }
    void show()
    {
```