# Find the Errors

Each of the following declarations, programs, and program segments has errors. Locate as many as you can.

```
57. struct
{
    int x;
    float y;
};
```

```
58. struct Values
{
    char name[30];
    int age;
};
```

```
59. struct TwoVals
{
    int a, b;
};
int main ()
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
using namespace std;

struct names
{
    char first[20];
    char last[20];
};
int main ()
{
    names customer = "Smith", "Orley";
    cout << names.first << endl;
    cout << names.last << endl;
    return 0;
}
```