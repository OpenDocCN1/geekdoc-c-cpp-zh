between "June:" and "Computer." cout displays messages exactly as they are sent. If spaces are to be displayed, they must appear in the strings.

# Program 4

```
// An unruly printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers";
    cout << "during the month of June:";
    cout << "Computer games";
    cout << "Coffee";
    cout << "Aspirin";
    return 0;
}
```

# Program Output

The following items were top sellersduring the month of June:Computer gamesCoffeeAspirin

Second, even though the output is broken into five lines in the source code, it comes out as one long line of output. Because the output is too long to fit on one line on the screen, it wraps around to a second line when displayed. The reason the output comes out as one long line is because cout does not start a new line unless told to do so. There are two ways to instruct cout to start a new line. The first is to send cout a stream manipulator called endl (which is pronounced "end-line" or "end-L"). Program 5 is an example.

# Program 5

```
// A well-adjusted printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers" << endl;
    cout << "during the month of June:" << endl;
    cout << "Computer games" << endl;
    cout << "Coffee" << endl;
    cout << "Aspirin" << endl;
    return 0;
}
```

# Program Output

The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin