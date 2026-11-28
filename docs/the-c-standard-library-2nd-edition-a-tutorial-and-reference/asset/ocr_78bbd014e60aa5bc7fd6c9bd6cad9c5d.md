If you pass the argument by reference and don't use mutable, the behavior is as expected, because both lambda objects internally used by remove_if() share the same state. Thus, with the following:

```
int count=0; // call counter
pos = remove_if(coll.begin(),coll.end(), // range
[count] (int) { // remove criterion
return ++count == 3;
});
```

the output is:

coll: 1 2 3 4 5 6 7 8 9 10
3rd removed: 1 2 4 5 6 7 8 9 10

# ## 10.3.3 Lambdas Calling Global and Member Functions

Of course, any lambda can call other functions, so the lambda version of fo/compose3.cpp in Section 10.2.2, page 490, looks as follows:

```
// fo/lambda4.cpp
#include <iostream>
#include <algorithm>
#include <locale>
#include <string>
using namespace std;

char myTouper (char c)
{
std::locale loc;
return std::use_facet<std::ctype<char> >(loc).toupper(c);
}

int main()
{
string s("Internationalization");
string sub("Nation");

// search substring case insensitive
string::iterator pos;
pos = search (s.begin(),s.end(), // string to search in
sub.begin(),sub.end(), // substring to search
[] (char c1, char c2) { // compar. criterion
return myTouper(c1)==myTouper(c2);
});
}
```