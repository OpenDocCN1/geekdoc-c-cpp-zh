| + | - | * | / | % | ^ | & | | ~ | ! | , | = | < | > | <= | >= | == | != | && | || | ++ | -- | << | >> |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| += | -= | *= | /= | %= | ^= | &= | |= | <<= | >>= | | | | | | | | | | | | | |
| [] | () | -> | ->* | , | new | delete | | | | | | | | | | | | | | | | | | |

The only operators that cannot be overloaded are

+   - ?:
+   - ::
+   - .
+   - .*

# Approaches to Operator Overloading

There are two approaches you can take to overload an operator:

+   1. Make the overloaded operator a member function of the class. This allows the operator function access to private members of the class. It also allows the function to use the implicit this pointer parameter to access the calling object.

+   2. Make the overloaded member function a separate, stand-alone function. When overloaded in this manner, the operator function must be declared a friend of the class to have access to the private members of the class.

Some operators, such as the stream input and output operators >> and <<, must be overloaded as stand-alone functions. Other operators may be overloaded either as member functions or stand-alone functions. Consider the class

```
class length
{
private:
    int len_inches;
public:
    length(int feet, int inches)
    {
        setlength(feet, inches);
    }
    length(int inches) // len_inches = inches;
    {
        len_inches = inches;
    }
    int getfeet() // return len_inches / 12 ;
    {
        return(len_inches / 12);
    }
    int getinches() // return len_inches % 12 ;
    {
        return(len_inches % 12);
    }
    len_inches = 12 * feet + inches;
}
```