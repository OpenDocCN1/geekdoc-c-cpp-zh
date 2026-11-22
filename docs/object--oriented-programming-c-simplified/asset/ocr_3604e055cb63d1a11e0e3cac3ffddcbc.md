```
public :
 second (int a) : first (a%10), sa(a/10)
 {
 cout << "Con of second called" << endl;
 }
 void sshow ()
 {
 fshow();
 cout << "sa=" << sa << endl;
 }
};

void main ()
{
 clscr ();
 second s(234);
 s.sshow ();
 getch ();
}

OUTPUT :
Con of first called
Con of second called
fa=4
sa=23
```

**EXPLANATION :** The program is same in the previous but here we have not taken two arguments for the constructor of class `second`. In the earlier version of this program, by counting the number of arguments in both the classes we chose to keep number of arguments in the constructor of derived class `second`. But here we just take one argument in the constructor of class `second` 234 which `s` collected in formal parameter `a`. From this constructor of `second` class, constructor of `first` class is called passing `a%10` as argument and `a/10` is assigned to `sa` of class `second`.

```
/*PROG 9.37 DEMO OF PARAMETERIZED CONSTRUCTOR IN INHERITANCE VER 3 */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class first
{
 int fa;
```