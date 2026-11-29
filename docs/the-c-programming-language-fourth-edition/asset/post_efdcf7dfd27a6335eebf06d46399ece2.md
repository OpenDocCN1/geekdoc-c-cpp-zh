
## A Tour of C++: Containers and Algorithms

## Chapter 4

### Selected Standard Library Headers (continued)

- §35.2 §iso.20.11.2
- `<cmath>` sqrt(), pow()
- §40.3 §iso.26.8
- `<complex>` complex, sqrt(), pow()
- §40.4 §iso.26.8
- `<fstream>` fstream, ifstream, ofstream
- §38.2.1 §iso.27.9.1
- `<future>` future, promise
- §5.3.5 §iso.30.6
- `<iostream>` istream, ostream, cin, cout
- §38.1 §iso.27.4
- `<map>` map, multimap
- §31.4.3 §iso.23.4.4
- `<memory>` unique_ptr, shared_ptr, allocator
- §5.2.1 §iso.20.6
- `<random>` default_random_engine, normal_distribution
- §40.7 §iso.26.5
- `<regex>` regex, smatch
- Chapter 37
- §iso.28.8
- `<string>` string, basic_string
- Chapter 36
- §iso.21.3
- `<set>` set, multiset
- §31.4.3 §iso.23.4.6
- `<sstream>` istringstream, ostringstream
- §38.2.2 §iso.27.8
- `<thread>` thread
- §5.3.1 §iso.30.3
- `<unordered_map>` unordered_map, unordered_multimap
- §31.4.3.2 §iso.23.5.4
- `<utility>` move(), swap(), pair
- §35.5 §iso.20.1
- `<vector>` vector
- §31.4 §iso.23.3.6

This listing is far from complete; see §30.2 for more information.

### 4.2 Strings

The standard library provides a string type to complement the string literals. The string type provides a variety of useful string operations, such as concatenation. For example: string compose(const string& name, const string& domain)

```
{
return name + '@' + domain;
}
```

```
auto addr = compose("dmr","bell-labs.com");
```

Here, addr is initialized to the character sequence dmr@bell-labs.com. “Addition” of strings means concatenation. You can concatenate a string, a string literal, a C-style string, or a character to a string. The standard string has a move constructor so returning even long strings by value is efficient (§3.3.2).

In many applications, the most common form of concatenation is adding something to the end of a string. This is directly supported by the += operation. For example: void m2(string& s1, string& s2)

```
{
s1 = s1 + '\n'; // append newline
s2 += '\n';
// append newline
}
```

The two ways of adding to the end of a **string** are semantically equivalent, but I prefer the latter because it is more explicit about what it does, more concise, and possibly more efficient.

A **string** is mutable. In addition to = and +=, subscripting (using []) and substring operations are supported. The standard-library **string** is described in Chapter 36. Among other useful features, it provides the ability to manipulate substrings. For example:

```
string name = "Niels Stroustrup";
void m3()
{
    string s = name.substr(6,10);
    // s = "Stroustrup"
    name.replace(0,5,"nicholas"); // name becomes "nicholas Stroustrup"
    name[0] = toupper(name[0]);
    // name becomes "Nicholas Stroustrup"
}
```

The substr() operation returns a string that is a copy of the substring indicated by its arguments.

The first argument is an index into the string (a position), and the second is the length of the desired substring. Since indexing starts from 0, s gets the value Stroustrup.

The replace() operation replaces a substring with a value. In this case, the substring starting at 0 with length 5 is Niels; it is replaced by nicholas. Finally, I replace the initial character with its uppercase equivalent. Thus, the final value of name is Nicholas Stroustrup. Note that the replacement string need not be the same size as the substring that it is replacing.

Naturally, strings can be compared against each other and against string literals. For example: string incantation;

```
void respond(const string& answer)
{
    if (answer == incantation) {
        // perform magic
    }
    else if (answer == "yes") {
        // ...
    }
    // ...
}
```

The string library is described in Chapter 36. The most common techniques for implementing string are presented in the String example (§19.3).

### 4.3 Stream I/O

The standard library provides formatted character input and output through the iostream library.

The input operations are typed and extensible to handle user-defined types. This section is a very brief introduction to the use of iostreams; Chapter 38 is a reasonably complete description of the iostream library facilities.

Other forms of user interaction, such as graphical I/O, are handled through libraries that are not part of the ISO standard and therefore not described here.

### 4.3.1 Output

The I/O stream library defines output for every built-in type. Further, it is easy to define output of a user-defined type (§4.3.3). The operator << (“put to”) is used as an output operator on objects of type ostream; cout is the standard output stream and cerr is the standard stream for reporting errors.

By default, values written to cout are converted to a sequence of characters. For example, to output the decimal number 10, we can write:

```
void f()
{
    cout << 10;
}
```

This places the character 1 followed by the character 0 on the standard output stream.

Equivalently, we could write:

```
void g()
{
    int i {10};
    cout << i;
}
```

Output of different types can be combined in the obvious way:

```
void h(int i)
{
    cout << "the value of i is ";
    cout << i;
    cout << '\n';
}
```

For h(10), the output will be:

**the value of i is 10**

People soon tire of repeating the name of the output stream when outputting several related items.

Fortunately, the result of an output expression can itself be used for further output. For example: void h2(int i)

```
{
    cout << "the value of i is " << i << '\n';
}
```

This h2() produces the same output as h().

A character constant is a character enclosed in single quotes. Note that a character is output as a character rather than as a numerical value. For example:

```
void k()
{
    int b = 'b'; // note: char implicitly converted to int
    char c = 'c';
    cout << 'a' << b << c;
}
```

The integer value of the character 'b' is 98 (in the ASCII encoding used on the C++ implementation that I used), so this will output a98c.

### 4.3.2 Input

The standard library offers istreams for input. Like ostreams, istreams deal with character string representations of built-in types and can easily be extended to cope with user-defined types.

The operator >> (“get from”) is used as an input operator; cin is the standard input stream. The type of the right-hand operand of >> determines what input is accepted and what is the target of the input operation. For example:

```
void f()
{
    int i;
    cin >> i; // read an integer into i
    double d;
    cin >> d; // read a double-precision floating-point number into d
}
```

This reads a number, such as 1234, from the standard input into the integer variable i and a floating-point number, such as 12.34e5, into the double-precision floating-point variable d.

Often, we want to read a sequence of characters. A convenient way of doing that is to read into a string. For example:

```
void hello()
{
    cout << "Please enter your name\n";
    string str;
    cin >> str;
    cout << "Hello, " << str << "!\n";
}
```

If you type in Eric the response is:

Hello, Eric!

By default, a whitespace character (§7.3.2), such as a space, terminates the read, so if you enter Eric Bloodaxe pretending to be the ill-fated king of York, the response is still: Hello, Eric!

You can read a whole line (including the terminating newline character) using the getline() function.

For example:

```
void hello_line()
{
    cout << "Please enter your name\n";
    string str;
    getline(cin,str);
    cout << "Hello, " << str << "!\n";
}
```

With this program, the input Eric Bloodaxe yields the desired output:

Hello, Eric Bloodaxe!

The newline that terminated the line is discarded, so cin is ready for the next input line.

The standard strings have the nice property of expanding to hold what you put in them; you don't have to precalculate a maximum size. So, if you enter a couple of megabytes of semicolons, the program will echo pages of semicolons back at you.

### 4.3.3 I/O of User-Defined Types

In addition to the I/O of built-in types and standard strings, the iostream library allows programmers to define I/O for their own types. For example, consider a simple type Entry that we might use to represent entries in a telephone book:

```
struct Entry {
    string name;
    int number;
};
```

We can define a simple output operator to write an Entry using a `{"name",number}` format similar to the one we use for initialization in code:

```
ostream& operator<<(ostream& os, const Entry& e)
{
    return os << "{\"" << e.name << "\", \"" << e.number << "\"}";
}
```

A user-defined output operator takes its output stream (by reference) as its first argument and returns it as its result. See §38.4.2 for details.
