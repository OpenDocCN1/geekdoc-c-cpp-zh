# DISPLAY 8.6 A string Object Can Behave Like an Array

```
//Demonstrates using a string object as if it were an array.
#include <iostream>
#include <string>
using namespace std;

int main( )
{
   string first_name, last_name;

   cout << "Enter your first and last name:\n";
   cin >> first_name>>last_name;

   cout << "Your last name is spelled:\n";
   int i;
   for (i = 0; i < last_name.length( ); i++)
   {
      cout << last_name[i] << " ";
      last_name[i] = '-';
   }
   cout << endl;
   for (i = 0; i < last_name.length( ); i++)
      cout << last_name[i] << " "; //Places a "-" under each letter.

   cout << endl;
   cout << "Good day " << first_name << endl;

   return 0;
}
```

# Sample Dialogue

```
Enter your first and last name:
John Crichton
Your last name is spelled:
C r i c h t o n
- - - - - - -
Good day John
```

of a[i], you use a.at(i); and the at member function checks to see if
i evaluates to an illegal index. If the value of i in a.at(i) is an illegal index,
then you should get a run-time error message telling you what is wrong. In the
following two example code fragments, the attempted access is out of range,
yet the first of these probably will not produce an error message, although it
will be accessing a nonexistent indexed variable:

```
string str("Mary");
cout << str[6] << endl;
```