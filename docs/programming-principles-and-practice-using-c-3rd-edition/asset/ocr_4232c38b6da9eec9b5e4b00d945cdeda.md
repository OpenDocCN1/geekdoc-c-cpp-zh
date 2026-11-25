| operation | bool | char | int | double | string |
| :--- | :--- | :--- | :--- | :--- | :--- |
| increment by 1 | | | ++ | ++ | |
| decrement by 1 | | | -- | -- | |
| increment by n | | | += n | += n | |
| add to end | | | | | += |
| decrement by n | | | -= n | -= n | |
| multiply and assign | | | *= | *= | |
| divide and assign | | | /= | /= | |
| remainder and assign | | | %= | | |
| read from s into x | s >> x | s >> x | s >> x | s >> x | s >> x |
| write x to s | s << x | s << x | s << x | s << x | s << x |
| equals | == | == | == | == | == |
| not equal | != | != | != | != | != |
| greater than | > | > | > | > | > |
| greater than or equal | >= | >= | >= | >= | >= |
| less than | < | < | < | < | < |
| less than or equal | <= | <= | <= | <= | <= |

A blank square indicates that an operation is not directly available for a type (though there may be indirect ways of using that operation; see §2.9).

We'll explain these operations, and more, as we go along. The key points here are that there are a lot of useful operators and that their meaning tends to be the same for similar types.

Let's try an example involving floating-point numbers:

```
int main() // simple program to exercise operators
{
    cout << "Please enter a floating-point value: ";
    double n = 0;
    cin >> n;
    cout << "n == " << n
    << "\nn+1 == " << n+1
    << " three times n == " << 3*n
    << " twice n == " << n+n
    << " n squared == " << n*n
    << " half of n == " << n/2
    << " square root of n == " << sqrt(n)
    << '\n';
}
```

Obviously, the usual arithmetic operations have their usual notation and meaning as we know them from primary school. The exception is that the notation for equal is ==, rather than just =. Plain = is used for assignment. Naturally, not everything we might want to do to a floating-point number, such as taking its square root, is available as an operator. Many operations are represented as named functions. In this case, we use sqrt() from the standard library to get the square root of n: sqrt(n). The notation is familiar from math. We'll use functions along the way and discuss them in some detail in §3.5 and §7.4.