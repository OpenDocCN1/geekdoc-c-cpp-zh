| | bool | char | int | double | string |
|---|---|---|---|---|---|
| add to end | | | | | += |
| decrement by n | | | -- = n | -- = n | |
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

A blank square indicates that an operation is not directly available for a type (though there may be indirect ways of using that operation; see §3.9.1). We’ll explain these operations, and more, as we go along. The key points here are that there are a lot of useful operators and that their meaning tends to be the same for similar types.

Let’s try an example involving floating-point numbers:

```
// simple program to exercise operators
int main()
{
    cout << "Please enter a floating-point value: ";
    double n;
    cin >> n;
    cout << "n == " << n
    << "\nn+1 == " << n+1
    << "three times n == " << 3*n
    << "twice n == " << n+n
    << "n squared == " << n*n
    << "half of n == " << n/2
    << "square root of n == " << sqrt(n)
    << "\n"; // name for newline ('end of line') in output
}
```

Obviously, the usual arithmetic operations have their usual notation and meaning as we know them from primary school. Naturally, not everything we might want