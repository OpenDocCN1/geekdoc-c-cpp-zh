# /*PROG 5.16 DEMO OF RETURN BY REFERENCE VER 3*/

```
#include <iostream.h>
#include <conio.h>
#define S 5

int a[S], *p;

void main()
{
 int i;
 int *& fun();
 int b[]={1,2,3,4,5};

 clrscr();
 cout<<"<Before calling function\n";
 for(i=0;i<=S;i++)
 cout<<a[i]<<" ";
 cout<<endl;
 fun()=b;
 cout<<"<After calling function";
 cout<<endl;
 for(i=0;i<=S;i++)
 cout<<p[i]<<" ";
 cout<<endl;
 getch();
}
int* & fun()
{
 p=a;
 return p;
}
```

OUTPUT :
Before calling function

0 0 0 0 0

After calling function

12345