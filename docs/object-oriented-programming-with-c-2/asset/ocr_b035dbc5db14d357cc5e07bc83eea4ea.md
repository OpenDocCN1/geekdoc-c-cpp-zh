# Program 20.4 To Illustrate Single Try Block and Multiple Catch Blocks

```
#include <iostream.h>
int main(void)
{
 int x;
 cout << "Enter a value for x \n";
 cin >> x;
 try
 {
 switch (x)
 {
 case 1:
 throw 'a';
 break;
 case 2:
 throw x;
 break;
 case 3:
 throw (float)x;
 break;
 case 4:
 throw "xyz";
 break;
 }
 }
 catch(int i)
 {
 cout << "Exception caught = " << i;
 }
 catch(float f)
 {
 cout << "Exception caught = " << f;
 }
 catch(char c)
 {
 cout << "Exception caught = " << c;
 }
 catch(char* cp)
 {
 cout << "Exception caught = " << cp;
 }
 return 0;
}
```