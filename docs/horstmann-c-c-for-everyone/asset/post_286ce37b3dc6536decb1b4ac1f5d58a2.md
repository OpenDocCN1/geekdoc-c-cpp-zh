
## Local Variables

Do not define all local variables at the beginning of a block. Define each variable just before it is used for the first time.

Every variable must be either explicitly initialized when defined or set in the immediately following statement (for example, through a >> instruction).

```
int pennies = 0;
```

or

```
int pennies;
cin >> pennies;
```

Move variables to the innermost block in which they are needed:

```
while (...) {
    double xnew = (xold + a / xold) / 2;
    ...
}
```

Do not define two variables in one statement:

```
int dimes = 0, nickels = 0; // Don't
```

When defining a pointer variable, place the * with the type, not the variable:

```
Link* p; // OK
```

not

```
Link *p; // Don't
```

## Constants

In C++, do not use #define to define constants:

```
#define CLOCK_RADIUS 5 // Don't
```

Use const instead:

```
const double CLOCK_RADIUS = 5; // The radius of the clock face
```

You may not use magic numbers in your code. (A magic number is an integer constant embedded in code without a constant definition.) Any number except 0, 1, or 2 is considered magic:

```
if (p.get_x() < 10) // Don't
```

Use a const variable instead:

```
const double WINDOW_MAXX = 10;
if (p.get_x() < WINDOW_MAXX) // OK
```

Even the most reasonable cosmic constant is going to change one day. You think there are 365 days per year? Your customers on Mars are going to be pretty unhappy about your silly prejudice.

### Make a constant

```
const int DAYS_PER_YEAR = 365;
```

so that you can easily produce a Martian version without trying to find all the 365's, 364's, 366's, 367's, and so on in your code.

## Classes

Lay out the items of a class as follows:

```
class ClassName
{
public:
    constructors
    mutators
    accessors
private:
    data:
};
```

All data fields of classes must be private.

## Control Flow

### The for Statement

Use for loops only when a variable runs from somewhere to somewhere else with some constant increment/decrement.

```
for (int i = 0; i < a.size(); i++)
{
    cout << a[i] << endl;
}
```

Do not use the for loop for weird constructs such as

```
for (xnew = a / 2; count < ITERATIONS; cout << xnew) // Don't
{
    xold = xnew;
    xnew = xold + a / xold;
    count++;
}
```

Make such a loop into a while loop, so the sequence of instructions is much clearer.

```
xnew = a / 2;
while (count < ITERATIONS) // OK
{
    xold = xnew;
    xnew = xold + a / xold;
    count++;
    cout << xnew;
}
```

### Nonlinear Control Flow

Don't use the switch statement. Use if/else instead.
Do not use the break, continue, or goto statement. Use a bool variable to control the execution flow.

## Lexical Issues

### Naming Conventions

The following rules specify when to use upper- and lowercase letters in identifier names.

- 1. All variable and function names and all data fields of classes are in lowercase, sometimes with an underscore in the middle. For example, first_player.
- 2. All constants are in uppercase, with an occasional underscore. For example, CLOCK_RADIUS.
- 3. All class names start with uppercase and are followed by lowercase letters, with an occasional uppercase letter in the middle. For example, BankTeller.

Names must be reasonably long and descriptive. Use first_player instead of fp. No dropping vowels. Local variables that are fairly routine can be short (ch, i) as long as they are really just boring holders for an input character, a loop counter, and so on. Also, do not use ctr, cntr, cnt, c2 for five counter variables in your function. Surely each of these variables has a specific purpose and can be named to remind the reader of it (for example, ccurrent, cnext, cprevious, cnew, cresult).

### Indentation and White Space

Use tab stops every three columns. Save your file so that it contains no tabs at all. That means you will need to change the tab stop setting in your editor! In the editor, make sure to select '3 spaces per tab stop' and 'save all tabs as spaces.' Every programming editor has these settings. If it doesn't, don't use tabs at all but type the correct number of spaces to achieve indentation.

Use blank lines freely to separate logically distinct parts of a function.

Use a blank space around every binary operator:

```
xl = -b - sqrt(b * b - 4 * a * c) / (2 * a); // Good
xl=(-b-sqrt(b*b-4*a*c))/(2*a); // Bad
```

Leave a blank space after (and not before) each comma, semicolon, and reserved word, but not after a function name.

```
if (x == 0) ...
f(a, b[i]);
```

Every line must fit in 80 columns. If you must break a statement, add an indentation level for the continuation:

```
a[n] = .................................
    + .................................;
```

## Braces

Opening and closing braces must line up, either horizontally or vertically.

```
while (i < n) { cout << a[i] << endl; i++; } // OK
while (i < n)
{
    cout << a[i] << endl;
    i++;
} // OK
```

Some programmers don't line up vertical braces but place the { behind the while:

```
while (i < n) { // Don't
    cout << a[i] << endl;
    i++;
}
```

This style saves a line, but it is difficult to match the braces.

Always use braces with if, while, do, and for statements, even if the body is only a single statement.

```
if (floor > 13)
    floor--; // OK

if (floor > 13)
floor--; // Don't
```

## Unstable Layout

Some programmers take great pride in lining up certain columns in their code:

```
class Employee
{
    ...
    private:
        string  name;
        int     age;
        double hourly_wage;
};
```

This is undeniably neat, and we recommend it if your editor does it for you, but don't do it manually. The layout is not stable under change. A data type that is longer than the pre-allotted number of columns requires that you move all entries around.

Some programmers like to format multiline comments so that every line starts with *:

```
/* This is a comment
 * that extends over
 * three source lines
 */
```

Again, this is neat if your editor has a command to add and remove the asterisks, and if you know that all programmers who will maintain your code also have such an editor. Otherwise, it can be a powerful method of discouraging programmers from editing the comment. If you have to choose between pretty comments and comments that reflect the current facts of the program, facts win over beauty.

This page intentionally left blank

| Reserved Word | Description | Reference Location |
|---|---|---|
| bool | The Boolean type | Section 3.7 |
| break | Break out of a loop or switch | Special Topic 3.3, 4.2 |
| case | A label in a switch statement | Special Topic 3.3 |
| char | The character type | Section 7.3 |
| class | Definition of a class | Section 9.2 |
| const | Definition of a constant value, reference, member function, or pointer | Section 2.1.5, Special Topic 5.2, Special Topic 6.4, Section 9.2 |
| default | The default case of a switch statement | Special Topic 3.3 |
| delete | Return a memory block to the heap | Section 7.4 |
| do | A loop that is executed at least once | Section 4.4 |
| double | The double-precision, floating-point type | Section 2.1.2 |
| else | The alternative clause in an if statement | Section 3.1 |
| false | The false Boolean value | Section 3.7 |
| float | The single-precision, floating-point type | Special Topic 2.1 |
| for | A loop that is intended to initialize, test, and update a variable | Section 4.3 |
| if | The conditional branch statement | Section 3.1 |
| int | The integer type | Section 2.1 |
| long | A modifier for the int and double types that indicates that the type may have more bytes | Special Topic 2.1 |
| namespace | A name space for disambiguating names | Section 1.5 |
| new | Allocate a memory block from the heap | Section 7.4 |
| private | Features of a class that can only be accessed by this class and its friends | Section 9.2 |
| public | Features of a class that can be accessed by all functions | Section 9.2 |
| return | Returns a value from a function | Section 5.4 |
| short | A modifier for the int type that indicates that the type may have fewer bytes | Special Topic 2.1 |
| static_cast | Convert from one type to another | Special Topic 2.3 |
| struct | A construct for aggregating items of arbitrary types into a single value | Section 7.7 |
| switch | A statement that selects among multiple branches, depending upon the value of an expression | Special Topic 3.3 |
| this | The pointer to the implicit parameter of a member function | Section 9.9.3 |
| true | The true value of the Boolean type | Section 3.7 |
| unsigned | A modifier for the int and char types that indicates that values of the type cannot be negative | Special Topic 2.1 |
| using | Importing a name space | Section 1.5 |
| virtual | A member function with dynamic dispatch | Section 10.4 |
| void | The empty type of a function or pointer | Section 5.5 |
| while | A loop statement that is controlled by a condition | Section 4.1 |

The following reserved words are not covered in this book:

- asm explicit operator template union
- auto export protected throw volatile
- catch extern register try wchar_t
- const_cast friend reinterpret_cast typedef
- continue goto signed typeid
- dynamic_cast inline sizeof typename
- enum mutable static
