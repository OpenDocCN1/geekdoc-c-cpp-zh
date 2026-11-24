```
using std::string; // string means std:string
using std::cout; // cout means std::cout
// ...
```

That construct is called a using declaration; it is the programming equivalent to using plain “Greg” to refer to Greg Hansen, when there are no other Gregs in the room.

Sometimes, we prefer an even stronger “shorthand” for the use of names from a namespace: “If you don’t find a declaration for a name in this scope, look in std.” The way to say that is to use a using directive:

```
using namespace std; // make names from std directly accessible
```

So we get this common style:

```
#include<string> // get the string library
#include<istream> // get the iostream library
using namespace std; // make names from std directly accessible

int main()
{
    string name;
    cout << "Please enter your first name\n";
    cin >> name;
    cout << "Hello, " << name << '\n';
}
```

The cin is std::cin, the string is std::string, etc. As long as you use std_lib_facilities.h, you don’t need to worry about standard headers and the std namespace.

It is usually a good idea to avoid using directives for any namespace except for a namespace, such as std, that’s extremely well known in an application area. The problem with overuse of using directives is that you lose track of which names come from where, so you again start to get name clashes. Explicit qualification with namespace names and using declarations doesn’t suffer from that problem. So, putting a namespace directive in a header file (so that users can’t avoid it) is a very bad habit. However, to simplify our initial code we did place a using directive for std in std_lib_facilities.h. That allowed us to write

```
#include "std_lib_facilities.h"

int main()
{
```