![](bbox=[0.163, 0.143, 0.836, 0.215])

# Figure 11.14. Diagrammatic implementation of built-in manipulators

```
/* PROG 11.27 DEMO OF BUILT-IN MANIPULATORS VER 2*/
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
void main( )
{
    int x = 456;
    float y = 23.45456;
    char *s="Manipulator";
    clrscr( );
    cout<<"*";
    cout<<setw(15)<<setfill('$')<<setiosflags(ios : left)
    <<"*"<<endl;
    cout<<setfill('*')<<setw(15)<<setiosflags(ios : left)
    <<"*"<<endl;
    cout<<setprecision(3)<<y<<endl;
    cout<<setfill('#')<<setw(15)<<setiosflags(ios : left)
    <<setprecision(3)<<y<<endl;
    cout<<setw(15)<<'*'<<endl;
    cout<<endl<<"*";
    cout<<setw(15)<<setfill('-')<<setiosflags(ios : left)
    <<"*"<<endl;
    cout<<"DEMO FINISH"<<endl;
    cout<<"*";
    cout<<setw(15)<<setfill('-')<<setiosflags(ios : left)
    <<"*"<<endl;
    getch( );
}
```

OUTPUT :
----------------------------------------
THE DEMO SHOWN BELOW
----------------------------------------