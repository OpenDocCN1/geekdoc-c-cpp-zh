few compilers warn about the unsafe initialization of the char with an int. The problem is that an int is typically much larger than a char, so that it can (and in this case does) hold an int value that cannot be represented as a char. Try it to see what value b gets on your machine (32 is a common result); better still, experiment:

```
int main()
{
    double d = 0;
    while (cin>>d) ( // repeat the statements below
        // as long as we type in numbers
    int i = d; // try to squeeze a double into an int
    char c = i; // try to squeeze an int into a char
    int i2 = c; // get the integer value of the character
    cout << "d==" << d // the original double
        << " i=="<< i // converted to int
        << " i2==" << i2 // int value of char
        << " char(" << c << ")\n"; // the char
    }
}
```

The while-statement that we use to allow many values to be tried will be explained in §4.4.2.1.

# TRY THIS

Run this program with a variety of inputs. Try small values (e.g., 2 and 3); try large values (larger than 127, larger than 1000); try negative values: try 56; try 89; try 128; try non-integer values (e.g., 56.9 and 56.2). In addition to showing how conversions from double to int and conversions from int to char are done on your machine, this program shows you what character (if any) your machine will print for a given integer value.

You'll find that many input values produce “unreasonable” results. Basically, we are trying to put a gallon into a pint pot (about 4 liters into a 500ml glass). All of the conversions

+   - double to int
+   - double to char
+   - double to bool
+   - int to char