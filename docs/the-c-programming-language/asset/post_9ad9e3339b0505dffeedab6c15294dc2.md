
```cpp
    ip->putback(ch);            // put the first digit (or .) back into the input stream
    ip >> ct.number_value;      // read the number into ct
    ct.kind=Kind::number;
    return ct;
```

Stacking case labels horizontally rather than vertically is generally not a good idea because this arrangement is harder to read. However, having one line for each digit is tedious. Because operator>> is already defined for reading floating-point values into a double, the code is trivial. First the initial character (a digit or a dot) is put back into cin. Then, the floating-point value can be read into ct.number_value.

If the token is not the end of input, an operator, a punctuation character, or a number, it must be a name. A name is handled similarly to a number:

```cpp
    default:                    // name, name =, or error
        if (isalpha(ch)) {
            ip->putback(ch);    // put the first character back into the input stream
            ip>>ct.string_value; // read the string into ct
            ct.kind=Kind::name;
            return ct;
        }
```

Finally, we may simply have an error. The simple-minded, but reasonably effective way to deal with an error is to write a call to an error() function and then return a print token if error() returns:

```cpp
    error("bad token");
    return ct={Kind::print};
```

The standard-library function isalpha() (§36.2.1) is used to avoid listing every character as a separate case label. Operator>> applied to a string (in this case, string_value) reads until it hits whitespace. Consequently, a user must terminate a name by a space before an operator using the name as an operand. This is less than ideal, so we will return to this problem in §10.2.3.

Here, finally, is the complete input function:

```cpp
Token Token_stream::get()
{
    char ch = 0;
    ip>>ch;

    switch (ch) {
    case 0:
        return ct={Kind::end};      // assign and return
    case ';':   // end of expression; print
    case '+':
    case '-':
    case '*':
    case '/':
    case '(':
    case ')':
    case '=':
        return ct={static_cast<Kind>(ch)};
    case '0': case '1': case '2': case '3': case '4': case '5': case '6': case '7': case '8': case '9':
    case '_':
        ip->putback(ch);           // put the first digit (or _) back into the input stream
        ip >> ct.number_value;
        ct.kind = Kind::number;
        return ct;
    default:
        ip->putback(ch);           // put the first character back into the input stream
        ip >> ct.string_value;     // read string into ct
        ct.kind = Kind::name;
        return ct;
    }

    error("bad token");
    return ct = {Kind::print};
}
```

The conversion of an operator to its **Token** value is trivial because the **kind** of an operator was defined as the integer value of the operator (§10.2.1).

## 10.2.3 Low-Level Input

Using the calculator as defined so far reveals a few inconveniences. It is tedious to remember to add a semicolon after an expression in order to get its value printed, and having a name terminated by whitespace only is a real nuisance. For example, **x=7** is an identifier – rather than the identifier **x** followed by the operator **=** and the number **7**. To get what we (usually) want, we would have to add whitespace after **x**: **x = 7**. Both problems are solved by replacing the type-oriented default input operations in **get()** with code that reads individual characters.

First, we'll make a newline equivalent to the semicolon used to mark the end-of-expression:

```cpp
Token Token_stream::get()
{
    char ch;

    do {  // skip whitespace except '\n'
        if (!ip->get(ch)) return ct={Kind::end};
    } while (ch!='\n' && isspace(ch));

    switch (ch) {
    case ';':
    case '\n':
        return ct={Kind::print};
```

Here, I use a **do**-statement; it is equivalent to a **while**-statement except that the controlled statement is always executed at least once. The call **ip->get(ch)** reads a single character from the input stream into **ch**. By default, **get()** does not skip whitespace the way **>>** does. The test **if (!ip->get(ch))** succeeds if no character can be read from **cin**; in this case, **Kind::end** is returned to terminate the calculator session. The operator ! (not) is used because **get()** returns **true** in case of success.

The standard-library function `isspace()` provides the standard test for whitespace (§36.2.1); `isspace(c)` returns a nonzero value if `c` is a whitespace character and zero otherwise. The test is implemented as a table lookup, so using `isspace()` is much faster than testing for the individual whitespace characters. Similar functions test if a character is a digit (`isdigit()`), a letter (`isalpha()`), or a digit or letter (`isalnum()`).

After whitespace has been skipped, the next character is used to determine what kind of lexical token is coming.

The problem caused by >> reading into a string until whitespace is encountered is solved by reading one character at a time until a character that is not a letter or a digit is found:

```cpp
default:
    if (isalpha(ch)) // NAME, NAME=, or error
        string_value = ch;
    while (ip->get(ch) && isalnum(ch))
        string_value += ch; // append ch to end of string_value
    ip->putback(ch);
    return ct={Kind::name};
}
```

Fortunately, these two improvements could both be implemented by modifying a single local section of code. Constructing programs so that improvements can be implemented through local modifications only is an important design aim.

You might worry that adding characters to the end of a string one by one would be inefficient. It would be for very long strings, but all modern string implementations provide the “small string optimization” (§19.3.3). That means that handling the kind of strings we are likely to use as names in a calculator (or even in a compiler) doesn’t involve any inefficient operations. In particular, using a short string doesn’t require any use of free store. The maximum number of characters for a short string is implementation-dependent, but 14 would be a good guess.

## 10.2.4 Error Handling

It is always important to detect and report errors. However, for this program, a simple error handling strategy suffices. The error() function simply counts the errors, writes out an error message, and returns:

```cpp
int no_of_errors;

double error(const string& s)
{
    no_of_errors++;
    cerr << "error: " << s << '\n';
    return 1;
}
```

The stream `cerr` is an unbuffered output stream usually used to report errors (§38.1).

The reason for returning a value is that errors typically occur in the middle of the evaluation of an expression, so we should either abort that evaluation entirely or return a value that is unlikely to cause subsequent errors. The latter is adequate for this simple calculator. Had Token_stream::get() kept track of the line numbers, **error()** could have informed the user approximately where the error occurred. This would be useful when the calculator is used noninteractively.

A more stylized and general error-handling strategy would separate error detection from error recovery. This can be implemented using exceptions (see §2.3.1, Chapter 13), but here we have here is quite suitable for a 180-line calculator.

## 10.2.5 The Driver

With all the pieces of the program in place, we need only a driver to start things. I decided on two functions: **main()** to do setup and error reporting and **calculate()** to handle the actual calculation:

```cpp
Token_stream ts(cin);   // use input from cin

void calculate()
{
    for (;;) {
        ts.get();
        if (ts.current().kind == Kind::end) break;
        if (ts.current().kind == Kind::print) continue;
        cout << expr(false) << '\n';
    }
}

int main()
{
    table["pi"] = 3.1415926535897932385;   // insert predefined names
    table["e"] = 2.7182818284590452354;

    calculate();

    return no_of_errors;
}
```

Conventionally, **main()** returns zero if the program terminates normally and nonzero otherwise (§2.2.1). Returning the number of errors accomplishes this nicely. As it happens, the only initialisation needed is to insert the predefined names into the symbol table.

The primary task of the main loop (in **calculate()**) is to read expressions and write out the answer. This is achieved by the line:

```cpp
cout << expr(false) << '\n';
```

The argument **false** tells **expr()** that it does not need to call **ts.get()** to read a token on which to work.

Testing for **Kind::end** ensures that the loop is correctly exited when **ts.get()** encounters an input error or an end-of-file. A **break-statement** exits its nearest enclosing **switch**-statement or loop (§9.5). Testing for **Kind::print** (that is, for '\n' and '\r') relieves **expr()** of the responsibility for handling empty expressions. A **continue-statement** is equivalent to going to the very end of a loop.
