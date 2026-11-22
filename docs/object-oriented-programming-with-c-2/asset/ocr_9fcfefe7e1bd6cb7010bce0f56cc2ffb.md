Since the < operator is also a binary operator, one argument of measure type is passed to the function.
We know that the value of a relational expression is either 0 or 1 the function is made to return the
value (int). Within the function the variable f1 collects only feet equivalent of one measurement and
f2 collects only feet equivalent of the other measurement and the value of f1 < f2, which is 1 if f1 is
less than f2, 0 otherwise, is then returned by the function.

In the main(), m1 and m2 are declared to be objects of type measure and both are initialized with
values while they are declared. Because the < operator has been overloaded in the class, we could use
the test-expression m1 < m2 in the if statement.

# Program 15.6 To Overload += Operator to Concatenate Two Strings

```
#include <iostream.h>
#include <string.h>
class string
{
private:
    char str[20];
public:
    string(char s[])
    {
        strcpy(str, s);
    }
    void operator += (string& s)
    {
        strcat(str, s.str);
    }
    void display()
    {
        cout << str << "\n";
    }
};
int main(void)
{
    string s1("abc"), s2("xyz");
    cout << "s1 = ";
    s1.display();
    cout << "s2 = ";
    s2.display();
    s1 += s2;
    cout << "After concatenation \n";
    s1.display();
    return 0;
}
```