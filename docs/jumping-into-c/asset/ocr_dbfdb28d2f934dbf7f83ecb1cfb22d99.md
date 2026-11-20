When the if statement is evaluated, the program first determines if x is 0 or not. If it is zero, then it doesn't need to check the next condition, so it skips it. This means that you don't need to worry about the fact that division by zero would cause your program to crash. If there were no short-circuiting, you'd have to write:

```
if ( x != 0 )
{
    if ( 10 / x < 2 )
    {
        cout << "10 / x is less than 2";
    }
}
```

With short-circuiting, we can write clearer, more concise code.

# Boolean or

Boolean or return true if either, or both, of the two values provided are true. For example, true OR false evaluates to true. false OR false evaluates to false. Boolean or is written as | | in C++. Those are the pipe characters. On your keyboard, they may look a bar with a small space in the middle, although most fonts display them as a solid bar. On many keyboards the pipe shares its key with \\ character and requires pressing shift.

Like Boolean and, Boolean or short circuits; if the first condition is true, it does not check the second.

# Combining expressions

With the basic Boolean operators, you can check two conditions at a time. What if you want even more power? Remember how expressions can be made up of variables, operators and values? Expressions can also be made up of other expressions.

For example, you can check that x is two and y is three by combining equality comparisons with a Boolean and:

```
x == 2 && y == 3
```

Let's look at an example of using Boolean and to create a password program that checks for both a username and a password.

```
#include <iostream>
#include <string>
using namespace std;
int main ()
{
    string username;
    string password;
    cout << "Enter your username: " << "\\n";
    getline( cin, username, '\\n' );
    cout << "Enter your password: " << "\\n";
    getline( cin, password, '\\n' );
    if ( username == "root" && password == "xyzyy" )
```