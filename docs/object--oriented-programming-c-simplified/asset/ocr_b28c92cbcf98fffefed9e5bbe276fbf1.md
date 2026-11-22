![](bbox=[0.306, 0.136, 0.692, 0.29])

# Figure 9.4. Output screen of the program 9.6

EXPLANATION : The program is similar to previous one with the a change that in the input functions for both the class we have taken input from the user through keyboard instead of assigning the fixed value to data members.

```
/*PROG 9.7 DEMO OF SINGLE LEVEL INHERITANCE VER 7 */
#include <iostream.h>
#include <conio.h>

class super
{
 int sup_a;
public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show()
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
 int sub_a;
public :
 void sub_input(int x, int y)
 {
 sup_input(y);
 sub_a=x;
 }
}
```