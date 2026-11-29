Here is an example of a function call:

```
```cpp
#include <iostream>
using namespace std;

// function declaration (prototype)
double profit (int cost, double price);

int main ()
{
    double a, b;
    int c;
    cout << "Enter the manufacturing cost of the item: ";
    cin >> c;
    cout << "Enter the retail price of the item: ";
    cin >> b;

    // function call to profit with cost = c and price = b
    a = profit (c, b);
    cout << a << endl;
    return 0;
}
```
```

You have a declaration and a function call now. The only thing left is the code inside the function definition—the **function body** is the most important part because it contains the code needed by the compiler to execute the function.

The function definition will usually have a lot more code than both the declaration and the function call. As a result, the definition and body are also more difficult to write than the declaration or call. The function definition and body is often placed after your `main()` function. Multiple function definitions and bodies can be placed after your `main()` in no particular order, though it makes it less confusing if you use the same order as when they were declared. Start your function definition with your **function heading**, which looks exactly like your function declaration but without a semicolon. Following your heading, you need your function body. Start your function body by placing an opening left brace (`{`) on the line following your heading. The code that makes up the function body follows the brace. After the code in the body is finished, you end the body with a closing right brace (`}`). Notice that the semicolon is not necessary either after your heading or after your closing brace. The standard rules for semicolons apply within the body of the function, though. What goes inside the function body depends completely on what you want the function to do. You may declare variables to be used just in your function and can leave the function using `return` statements at any time.