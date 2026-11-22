```
void show()
{
cout << "num=" << num << endl;
}
}
void main()
{
demo d;
d.show();
}
OUTPUT :
Exception caught
num=25
```

![](bbox=[0.263, 0.406, 0.742, 0.513])

# Figure 14.9. Output screen of the program 14.10

EXPLANATION : Though we cannot return any value from the constructor but with the help of try catch block we can. The program simply demonstrates how you can do this. In the constructor we throw an int constant 25 which is caught by the catch block. The value thrown 25 is assigned to data member num. This value is displayed by the show function.

```
/**PROG 14.11 EXCEPTION HANDLING IN CONSTRUCTOR VER 2 */
#include <iostream.h>
class demo
{
public :
demo()
{
try
{
throw"hello from constructor";
}
catch(char*E)
{
cout << "<Exception caught" << endl;
```