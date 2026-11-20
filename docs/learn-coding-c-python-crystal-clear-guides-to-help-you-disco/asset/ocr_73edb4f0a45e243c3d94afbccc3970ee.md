# STEP 5

You can also define other elements as a constant. For example, instead of using \n for a newline in the cout statement, you can define it at the start of the code:

```
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
#define NEWLINE '\n'
int main ()
{
cout << "Length is: " << LENGTH << NEWLINE;
cout << "Width is: " << WIDTH << NEWLINE;
cout << "Height is: " << HEIGHT << NEWLINE;
}
```

![](bbox=[0.066, 0.362, 0.485, 0.46])

# STEP 8

Another method of defining a constant is with the const keyword. Use const together with a data type, variable and value: const type variable = value. Using Pi as an example:

```
#include <iostream>
using namespace std;
int main ()
{
const double PI = 3.14159;
cout << "The value of Pi is: " << PI << endl;
}
```

![](bbox=[0.505, 0.292, 0.94, 0.39])

# STEP 9

Because you’re using const within the main block of code, you need to finish the line with a semicolon. You can use either, as long as the names and values don’t clash, but it’s worth mentioning that #define requires no memory, so if you’re coding to a set amount of memory, #define is your best bet.

![](bbox=[0.505, 0.485, 0.94, 0.555])

# STEP 6

The code, when built and executed, does exactly the same as before, using the new constant NEWLINE to insert a newline in the cout statement. Incidentally, creating a newline constant isn’t a good idea unless you’re making it smaller than \n or even the endl command.

![](bbox=[0.066, 0.555, 0.485, 0.615])

# STEP 7

Defining a constant is a good way of initialising your base values at the start of your code. You can define that your game has three lives, or even the value of PI without having to call up the C++ math library:

```
#include <iostream>
using namespace std;
#define PI 3.14159
int main ()
{
cout << "The value of Pi is: " << PI << endl;
}
```

![](bbox=[0.066, 0.815, 0.485, 0.94])

# STEP 10

Const works in much the same way as #define. You can create static integers and even newlines:

```
#include <iostream>
using namespace std;
int main()
{
const int LENGTH = 50;
const int WIDTH = 40;
const char NEWLINE = '\n';
int area;
area = LENGTH * WIDTH;
cout << "Area is: " << area << NEWLINE;
}
```

![](bbox=[0.505, 0.79, 0.94, 0.94])