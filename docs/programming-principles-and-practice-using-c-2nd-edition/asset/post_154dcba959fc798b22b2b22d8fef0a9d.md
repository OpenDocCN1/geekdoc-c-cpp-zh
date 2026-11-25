
## 3.3 Input and type

The input operation >> ("get from") is sensitive to type: that is, it reads according to the type of variable you read into. For example:

```cpp
// read name and age
int main()
{
    cout << "Please enter your first name and age\n";
    string first_name; // string variable
    int age; // integer variable
    cin >> first_name; // read a string
    cin >> age; // read an integer
    cout << "Hello, " << first_name << " (age " << age << ")\n";
}
```

So, if you type in Carlos 22 the >> operator will read Carlos into first_name, 22 into age, and produce this output:

Hello, Carlos (age 22)

Why won't it read (all of) Carlos 22 into first_name? Because, by convention, reading of strings is terminated by what is called whitespace, that is, space, newline, and tab characters. Otherwise, whitespace by default is ignored by >>. For example, you can add as many spaces as you like before a number to be read; >> will just skip past them and read the number.

If you type in 22 Carlos, you'll see something that might be surprising until you think about it. The 22 will be read into first_name because, after all, 22 is a sequence of characters. On the other hand, Carlos isn't an integer, so it will not be read. The output will be 22 followed by (age followed by 0 (pre-2011 ISO C++ standard implementations might give a random number, such as -96739). Why? You didn't give age an initial value and you didn't succeed in reading a value into it. Therefore, you get whatever the value input operator >> provides. In §10.6, we look at ways to handle "input format errors". For now, let's just initialize age so that we get a predictable value if the input fails:

```cpp
// read name and age (2nd version)
int main()
{
    cout << "Please enter your first name and age\n";
    string first_name = "???";    // string variable
    int age = 0;              // ????? means "don't know the name")
    cin >> first_name >> age; // read a string followed by an integer
    cout << "Hello, " << first_name << " (age " << age << ")\n";
}
```

Now the input 22 Carlos will output

```cpp
Hello, 22 (age 0)
```

Note that we can read several values in a single input statement, just as we can write several values in a single output statement. Note also that << is sensitive to type, just as >> is, so we can output the int variable age as well as the string variable first_name and the string literals "Hello," and " (age " and ")".

A string reading using >> is (by default) terminated by whitespace; that is, it reads a single word. But sometimes, we want to read more than one word. There are of course many ways of doing this. For example, we can read a name consisting of two words like this:

```cpp
int main()
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;    // read two strings
    cout << "Hello, " << first << " " << second << '\n';
}
```

We simply used >> twice, once for each name. When we want to write the names to output, we must insert a space between them.

### TRY THIS

Get the "name and age" example to run. Then, modify it to write out the age in months: read the input in years and multiply (using the * operator) by 12. Read the age into a double to allow for children who can be very proud of being five and a half years old rather than just five.

## 3.4 Operations and operators

In addition to specifying what values can be stored in a variable, the type of a variable determines what operations we can apply to it and what they mean. For example:

```cpp
int count;
cin >> count; // >> reads an integer into count
string name;
cin >> name; // >> reads a string into name
int c2 = count+2; // + adds integers
string s2 = name + " Jr."; // + appends characters
int c3 = count-2; // – subtracts integers
string s3 = name - " Jr."; // error – isn’t defined for strings
```

By “error” we mean that the compiler will reject a program trying to subtract strings. The compiler knows exactly which operations can be applied to each variable and can therefore prevent many mistakes. However, the compiler doesn’t know which operations make sense to you for which values, so it will happily accept legal operations that yield results that may look absurd to you. For example:

```cpp
int age = -100;
```

It may be obvious to you that you can’t have a negative age (why not?) but nobody told the compiler, so it’ll produce code for that definition.

Here is a table of useful operators for some common and useful types:

| | bool | char | int | double | string |
|---|---|---|---|---|---|
| assignment | = | = | = | = | = |
| addition | | | + | + | |
| concatenation | | | | | + |
| subtraction | | | - | - | |
| multiplication | | | * | * | |
| division | | | / | / | |
| remainder (modulo) | | | % | | |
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

A blank square indicates that an operation is not directly available for a type (though there may be indirect ways of using that operation; see §3.9.1). We’ll explain these operations, and more, as we go along. The key points here are that there are a lot of useful operators and that their meaning tends to be the same for similar types.

Let’s try an example involving floating-point numbers:

```cpp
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

to do to a floating-point number, such as taking its square root, is available as an operator. Many operations are represented as named functions. In this case, we use `sqrt()` from the standard library to get the square root of `n`: `sqrt(n)`. The notation is familiar from math. We'll use functions along the way and discuss them in some detail in §4.5 and §8.5.

### TRY THIS

Get this little program to run. Then, modify it to read an `int` rather than a `double`. Note that `sqrt()` is not defined for an `int` so assign `n` to a `double` and take `sqrt()` of that. Also, "exercise" some other operations. Note that for ints `/` is integer division and % is remainder (modulo), so that 5/2 is 2 (and not 2.5 or 3) and 5%2 is 1. The definitions of integer `*`, `/`, and % guarantee that for two positive ints a and b we have `a/b * b + a%b == a`.

Strings have fewer operators, but as we'll see in Chapter 23, they have plenty of named operations. However, the operators they do have can be used conventionally. For example:

```cpp
// read first and second name
int main()
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;        // read two strings
    string name = first + ' ' + second;  // concatenate strings
    cout << "Hello, " << name << '\n';
}
```

For strings + means concatenation; that is, when s1 and s2 are strings, s1+s2 is a string where the characters from s1 are followed by the characters from s2. For example, if s1 has the value "Hello" and s2 the value "World", then s1+s2 will have the value "HelloWorld". Comparison of strings is particularly useful:

```cpp
// read and compare names .
int main()
{
    cout << "Please enter two names\n";
    string first;
    string second;
```
