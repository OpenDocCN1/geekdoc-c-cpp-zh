```
#include <iostream>
using namespace std;
int main()
{
    if ("a" == "a")
        cout << "equal";
    else
        cout << "not equal";
    return 0;
}
```

```
#include <iostream>
#include <string>
using namespace std;
int main()
{
    string s(5, 'a');
    s.append(3, 'b');
    s.insert(6, "xyz");
    cout << s;
    return 0;
}
```

```
#include <iostream>
#include <cstring>
using namespace std;
int main()
{
    char name[20] = "abracadabra";
    strcpy(name+4, "sion");
    cout << name;
    return 0;
}
```

```
#include <iostream>
#include <cstring>
using namespace std;
int main()
{
    char name[20] = "John ";
    *name = '\0';
    strcat(name, "Smith");
    cout << name;
    return 0;
}
```

# Find the Errors

29. Each of the following programs or program segments has errors. Find as many as you can.

```
char string[] = "Stop";
if (isupper(string) == "STOP")
    exit(0);
```

```
char numeric[5];
int x = 123;
numeric = atoi(x);
```

```
char string1[] = "Billy";
char string2[] = " Bob Jones ";
strcat(string1, string2);
```

```
char x = 'a', y = 'a';
if (strcmp(x, y) == 0)
    exit(0);
```