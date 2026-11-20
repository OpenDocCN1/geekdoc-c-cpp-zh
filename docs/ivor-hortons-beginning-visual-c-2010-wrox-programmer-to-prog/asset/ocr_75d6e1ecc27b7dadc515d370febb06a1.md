```
```
((secondname == p.secondname) && (firstname < p.firstname)))
return true;
return false;
}
// Greater-than operator
bool operator>(const Person& p) const
{
return p < *this;
}
// Output a person
void ShowPerson() const
{
cout << secondname << " " << firstname << endl;
}
private:
string firstname;
string secondname;
};
```
```

Note that the > operator is overloaded here. This will make it possible to put objects in a priority queue that is ordered in either ascending or descending sequence.

Here's the program that stores Person objects in a priority queue:

![](bbox=[0.1, 0.53, 0.15, 0.59])

```
```
// Ex10_08.cpp
// Exercising a priority queue container
#include <iostream>
#include <vector>
#include <queue>
#include <functional>
#include "Person.h"
using std::cin;
using std::cout;
using std::endl;
using std::vector;
using std::priority_queue;
using std::greater;
int main()
{
priority_queue<Person, vector<Person>, greater<Person>> people;
string first, second;
while(true)
{
cout << "Enter a first name or press Enter to end: ";
getline(cin, first);
if(first.empty())
```
```