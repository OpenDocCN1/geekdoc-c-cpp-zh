```
#include <iostream>
using namespace std;
#include <list>

int main () {
std::list<double> doubleList;
doubleList = (std::list<double>)NULL;
std::list<double>::iterator Lptr;
double num;
while ( cout << "Enter a number: ", cin >> num,
!cin.eof() ) (& cin.good () )
doubleList.push_back (num);
if (!doubleList.empty()) {
for (Lptr = doubleList.begin();
Lptr != doubleList.end(); ++Lptr)
cout << *Lptr << " ";
cout << endl;
doubleList.erase (doubleList.begin(), doubleList.end());
for (Lptr = doubleList.begin();
Lptr != doubleList.end(); ++Lptr)
cout << *Lptr << " ";
cout << endl;
doubleList.erase (doubleList.begin (), doubleList.end ());
if ( doubleList.empty() )
cout << "List is now empty" << endl;
}
return 0;
}
```

This is the output from executing this version of the program.

```
Enter a number: 1
Enter a number: 2
Enter a number: 3
Enter a number: 4
Enter a number: ^Z
^Z
1 2 3 4
2 3 4
List is now empty
```