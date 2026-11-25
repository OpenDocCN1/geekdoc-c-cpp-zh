
double y = x; // the value of y is undefined
double z = 2.0*x; // the meaning of + and the value of z are undefined
}

An implementation is even allowed to give a hardware error when the uninitialized x is used. Always initialize your variables! There are a few - very few - exceptions to this rule, such as a variable we immediately use as the target of an input operation, but always to initialize is a good habit that'll save you a lot of grief.

Complete type safety is the ideal and therefore the general rule for the language. Unfortunately, a C++ compiler cannot guarantee complete type safety, but we can avoid type safety violations through a combination of good coding practice and run-time checks. The ideal is never to use language features that the compiler cannot prove to be safe: static type safety. Unfortunately, that's too restrictive for most interesting uses of programming. The obvious fallback, that the compiler implicitly generates code that checks for type safety violations and catches all of them, is beyond C++. When we decide to do things that are (type) unsafe, we must do some checking ourselves. We'll point out such cases as we get to them.

The ideal of type safety is incredibly important when writing code. That's why we spend time on it this early in the book. Please note the pitfalls and avoid them.

## 3.9.1 Safe conversions

In §3.4, we saw that we couldn't directly add chars or compare a double to an int. However, C++ provides an indirect way to do both. When needed, a char is converted to an int and an int is converted to a double. For example:

```
char c = 'x';
int i1 = c;
int i2 = 'x';
```

Here both i1 and i2 get the value 120, which is the integer value of the character 'x' in the most popular 8-bit character set, ASCII. This is a simple and safe way of getting the numeric representation of a character. We call this char-to-int conversion safe because no information is lost; that is, we can copy the resulting int back into a char and get the original value:

```
char c2 = i1;
cout << c << '<' << i1 << '<' << c2 << '\n';
```

This will print

```
x 120 x
```

In this sense - that a value is always converted to an equal value or (for doubles) to the best approximation of an equal value - these conversions are safe:

- bool to char
- bool to int
- bool to double
- char to int
- char to double
- int to double

The most useful conversion is int to double because it allows us to mix ints and doubles in expressions:

```
double d1 = 2.3;
double d2 = d1+2;     // 2 is converted to 2.0 before adding
if (d1 < 0)           // 0 is converted to 0.0 before comparison
    cout << "d1 is negative";
```

For a really large int, we can (for some computers) suffer a loss of precision when converting to double. This is a rare problem.

## 3.9.2 Unsafe conversions

Safe conversions are usually a boon to the programmer and simplify writing code. Unfortunately, C++ also allows for (implicit) unsafe conversions. By unsafe, we mean that a value can be implicitly turned into a value of another type that does not equal the original value. For example:

```
int main()
{
    int a = 20000;
    char c = a;       // try to squeeze a large int into a small char
    int b = c;
    if (a != b)       // != means "not equal"
        cout << "oops! " << a << "!=" << b << "\n";
    else
        cout << "Wow! We have large characters\n";
}
```

Such conversions are also called "narrowing" conversions, because they put a value into an object that may be too small ("narrow") to hold it. Unfortunately, few compilers warn about the unsafe initialization of the char with an int. The problem is that an int is typically much larger than a char, so that it can (and in this case does) hold an int value that cannot be represented as a char. Try it to see what value b gets on your machine (32 is a common result); better still, experiment:

```
int main()
{
    double d = 0;
    while (cin>>d) { // repeat the statements below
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

## TRY THIS

Run this program with a variety of inputs. Try small values (e.g., 2 and 3); try large values (larger than 127, larger than 1000); try negative values: try 56; try 89; try 128; try non-integer values (e.g., 56.9 and 56.2). In addition to showing how conversions from double to int and conversions from int to char are done on your machine, this program shows you what character (if any) your machine will print for a given integer value.

You'll find that many input values produce "unreasonable" results. Basically, we are trying to put a gallon into a pint pot (about 4 liters into a 500ml glass). All of the conversions

- double to int
- double to char
- double to bool
- int to char
- int to bool
- char to bool

are allowed by the compiler even though they are unsafe. They are unsafe in the sense that the value stored might differ from the value assigned. Why can this be a problem? Because often we don't suspect that an unsafe conversion is taking place. Consider:

```
double x = 2.7;
// Lots of code
int y = x; // y becomes 2
```

By the time we define y we may have forgotten that x was a double, or we may have temporarily forgotten that a double-to-int conversion truncates (always rounds down, toward zero) rather than using the conventional 4/5 rounding. What happens is perfectly predictable, but there is nothing in the int y = x; to remind us that information (the .7) is thrown away.

Conversions from int to char don't have problems with truncation - neither int nor char can represent a fraction of an integer. However, a char can hold only very small integer values. On a PC, a char is 1 byte whereas an int is 4 bytes:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_115_0.png)

So, we can't put a large number, such as 1000, into a char without loss of information: the value is "narrowed." For example:

```
int a = 1000;
char b = a; // b becomes -24 (on some machines)
```

Not all int values have char equivalents, and the exact range of char values depends on the particular implementation. On a PC the range of char values is [-128:127], but only [0:127] can be used portably because not every computer is a PC, and different computers have different ranges for their char values, such as [0:255].

Why do people accept the problem of narrowing conversions? The major reason is history: C++ inherited narrowing conversions from its ancestor language, C, so from day one of C++, there existed much code that depended on narrowing conversions. Also, many such conversions don't actually cause problems because the values involved happen to be in range, and many programmers object to compilers "telling them what to do." In particular, the problems with unsafe conversions are often manageable in small programs and for experienced programmers. They can be a source of errors in larger programs, though, and a significant cause of problems for novice programmers. However, compilers can warn about narrowing conversions - and many do.

C++11 introduced an initialization notation that outlaws narrowing conversions. For example, we could (and should) rewrite the troublesome examples above using a {}-list notation, rather than the = notation:

```
double x {2.7};        // OK
int y {x};             // error: double -> int might narrow
```

```
int a {1000};          // OK
char b {a};            // error: int -> char might narrow
```

When the initializer is an integer literal, the compiler can check the actual value and accept values that do not imply narrowing:

```
char b1 {1000};        // error: narrowing (assuming 8-bit chars)
char b2 {48};          // OK
```

So what should you do if you think that a conversion might lead to a bad value? Use {} initializers to avoid accidents, and when you want a conversion, check the value before assigning as we did in the first example in this section. See §5.6.4 and §7.5 for a simplified way of doing such checking. The {}-list-based notation is known as *universal and uniform initialization* and we will see much more of that later on.

## Drill

After each step of this drill, run your program to make sure it is really doing what you expect it to. Keep a list of what mistakes you make so that you can try to avoid those in the future.

- 1. This drill is to write a program that produces a simple form letter based on user input. Begin by typing the code from §3.1 prompting a user to enter his or her first name and writing "Hello, first_name" where first_name is the name entered by the user. Then modify your code as follows: change the prompt to "Enter the name of the person you want to write to" and change the output to "Dear first_name,". Don't forget the comma.
- 2. Add an introductory line or two, like "How are you? I am fine. I miss you." Be sure to indent the first line. Add a few more lines of your choosing – it's your letter.
