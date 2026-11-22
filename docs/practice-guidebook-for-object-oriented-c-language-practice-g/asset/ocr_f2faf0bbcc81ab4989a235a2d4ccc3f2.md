```
#include <iostream.h> void main()
{
int i=123,j=4567; cout<<endl;
cout.fill('*');
cout.width(10); cout<<i<<endl; cout.width(10); cout<<j;
}
```

# // Program 3

```
#include <iostream.h> void main()
{
float a=12.34,b=567.89; cout.setf(ios::showpoint); cout.precision(3);
cout<<endl;
cout.width(10);
cout.width(a);
cout<<b;
cout.width(10);
cout<<b;
}
```

# // Program 4

```
#include <iostream.h> void main()
{
int c=123,d=-321;
cout.fill('*');
cout.setf(ios::internal,ios::adjustfield); cout<<endl;
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
cout.setf(ios::left,ios::adjustfield); cout<<endl;
S.ANBZAHAGAN
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
cout.setf(ios::right,ios::adjustfield); cout<<endl;
cout.width(10);
cout<<c<<endl;
cout.width(10);
cout<<d;
}
```

# // Program 5

```
#include <iostream.h> void main()
{
```