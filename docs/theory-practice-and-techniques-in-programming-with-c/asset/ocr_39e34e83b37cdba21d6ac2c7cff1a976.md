```
{
        resource =0;
    }
};

int MyClass::resource;
int main()
{
    MyClass ob1, ob2;
    if(ob1.get_resource())
    cout <<"Resources with ob1";
    if(!ob2.get_resource())
    cout <<"Resources denied to ob2";
    ob1.free_resource();
    return 0;
}
```

- Thus, the static member variable resource makes sure at a time only one object can access it.

- Now, consider the second use: to keep track of no of objects :

```
#include <iostream>
using namespace std;

class MyClass
{
public:
    static int cnt;
    MyClass()
```