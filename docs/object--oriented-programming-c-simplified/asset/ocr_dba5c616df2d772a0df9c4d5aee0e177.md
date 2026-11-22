```
/* PROG 9.14 DEMO OF SINGLE LEVEL PROTECTED INHERITANCE VER 1 */
#include <iostream.h>
#include <conio.h>

class super
{
public :
    void show( )
    {
        cout << "hello from super" << endl;
    }
};
class sub :protected super
{
};
void main( )
{
    clrscr( );
    sub obj;
    obj.show( );
    getch( );
}
```

# OUTPUT :

ERROR :'show' cannot access public member declared in class 'super'

![](bbox=[0.27, 0.64, 0.73, 0.86])

Figure 9.7. Compile time error during the execution of program 9.14