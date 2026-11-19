We can make one more improvement to this program by initializing the counter variable to 0. When this is done, we can pre-increment the value of the variable counter before the multiply-and-assign operation is done. When these changes are made, we need to change the conditional clause of the while statement to test for (counter < 10). If we do not make this change, the value of the product will be the factorial of 11. This is because the value of the variable counter will be incremented within the scope of the while following the point where it was tested within the conditional clause. See the revised program code below.

```
#include <iostream>
using namespace std;

int main ( ) {
int counter = 0, product = 1;
while ( counter < 10)
return 0;
product *= ++counter;
cout << "The value of the factorial of 10 is " << product << endl;
return 0;
}
```

The output displayed from running the program is

The value of the factorial of 10 is 3,628,800

We should also notice that the value of the variable counter is equal to 10 when it leaves the scope of the while in this program. This allows us to include the variable counter in the program's display statement as shown below.

```
cout << "The value of the factorial of " << counter << " is "
<< product << endl;
```