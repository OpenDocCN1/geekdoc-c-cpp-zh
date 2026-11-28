```
int main()
{
    double salary, monthly;
    cout << "What is your annual salary? ";
    cin >> salary;
    monthly = static_cast<int>(salary) / 12;
    cout << "Your monthly wages are " << monthly << endl;
    return 0;
}
```

```
B) #include <iostream>
using namespace std;
int main()
{
    long x, y, z;
    x = y = z = 4;
    x += 2;
    y -= 1;
    z *= 3;
    cout << x << " " << y << " " << z << endl;
    return 0;
}
```

```
C) #include <iostream>
using namespace std;
#define WHO "Columbus"
#define DID "sailed"
#define WHAT "the ocean blue."
int main()
{
    const int WHEN = 1492;
    cout << "In " << WHEN << " " << WHO << " "
    << DID << " " << WHAT << endl;
    return 0;
}
```

26. A) (Assume the user enters George Washington.)

```
A) #include <iostream>
#include <iomanip>
#include <string>
using namespace std;
int main()
{
    string userInput;
    cout << "What is your name? ";
    cin >> userInput;
    cout << "Hello " << userInput << endl;
    return 0;
}
```