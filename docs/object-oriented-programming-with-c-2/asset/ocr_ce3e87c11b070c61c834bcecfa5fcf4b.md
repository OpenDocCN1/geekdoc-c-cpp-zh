# Table 23.5 Set Container Class Member Functions (Contd.)

| Member function | Purpose |
| :--- | :--- |
| s.end() | Returns a reverse iterator to the last but one component of s |
| s.max_size() | Returns the maximum size of s |
| s.size() | Returns the number of components in s |
| s.empty() | Returns true if no components are there in s else returns false |
| s.clear() | Removes all the components of s |
| s.erase(iter) | Removes the value pointed by the iterator |
| s.insert(val) | Inserts val into s |
| s.erase(pos) | Removes one or range of values specified by the iterator |
| s.swap() | Exchanges the components of two set container s an t |

# Program 23.3 To Illustrate the Usage of Set Container Member Functions

```
```cpp
#include <iostream>
#include <set>
using namespace std;
main ()
{
int S[]={2, 4, 6, 8, 10, 12};
set<int> s1 (S, S+3);
set<int> S2 (S, S+6);
set<int>::iterator t;
// Original content of first set
for(t=s1.begin(); t!=s1.end(); t++)
cout<<*t<<" ";
// Original content of second set
for(t=S2.begin(); t!=S2.end(); t++)
cout<<*t<<" ";
// Interchange two sets
S1.swap(S2);
cout << "New Content of first set is "<<endl;
for(t=s1.begin(); t!=s1.end(); t++)
cout<<*t<<endl;
cout<<"New content of second set is "<<endl
for(t=S2.begin(); t!=S2.end(); t++)
cout<<*t<<endl;
cout<<""
return (0);
}
```
```