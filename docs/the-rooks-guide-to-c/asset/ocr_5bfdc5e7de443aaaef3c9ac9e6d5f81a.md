4.

```
```cpp
#include <iostream>
using namespace std;
int main()
{
    int myArray[10];
    cout << "Enter 10 integers, press [ENTER] "
         << "after every integer.\n";
    for (int i = 0; i < 10; i++)
    {
        cin >> myArray[i];
    }
    for (int j = 0; j < 10; j++)
    {
        cout << myArray[j] << endl;
    }
    return 0;
}
```
```

# ## 13.4 Further Reading

+   - http://www.cplusplus.com/doc/tutorial/arrays/
+   - http://www.cplusplus.com/forum/beginner/43663/
+   - http://msdn.microsoft.com/en-us/library/7wkxxx2e.aspx
+   - https://www.youtube.com/watch?v=SFGOAKYXiDo