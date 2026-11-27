```
59. struct TwoVals
{
    int a, b;
};
int main()
{
    TwoVals.a = 10;
    TwoVals.b = 20;
    return 0;
}
```

```
60. #include <iostream>
using namespace std;
struct ThreeVals
{
    int a, b, c;
};
int main()
{
    ThreeVals vals = {1, 2, 3};
    cout << vals << endl;
    return 0;
}
```

```
61. #include <iostream>
#include <string>
using namespace std;
struct names
{
    string first;
    string last;
};
int main()
{
    names customer = "Smith", "Orley";
    cout << names.first << endl;
    cout << names.last << endl;
    return 0;
}
```

```
62. struct FourVals
{
    int a, b, c, d;
};
int main()
{
    FourVals nums = {1, 2, , 4};
    return 0;
}
```

```
63. #include <iostream>
using namespace std;
```