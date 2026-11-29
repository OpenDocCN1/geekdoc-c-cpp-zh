
### 4.3.2 Input

The standard library offers **istreams** for input. Like **ostreams**, **istreams** deal with character string representations of built-in types and can easily be extended to cope with user-defined types.

The operator `>>` ("get from") is used as an input operator; `cin` is the standard input stream. The type of the right-hand operand of `>>` determines what input is accepted and what is the target of the input operation. For example:

```cpp
void f()
{
    int i;
    cin >> i;           // read an integer into i

    double d;
    cin >> d;           // read a double-precision floating-point number into d
}
```

This reads a number, such as 1234, from the standard input into the integer variable i and a floating-point number, such as 12.34e5, into the double-precision floating-point variable d.

Often, we want to read a sequence of characters. A convenient way of doing that is to read into a string. For example:

```cpp
void hello()
{
    cout << "Please enter your name\n";
    string str;
    cin >> str;
    cout << "Hello, " << str << "\n";
}
```

If you type in Eric the response is:

Hello, Eric!

By default, a whitespace character (§7.3.2), such as a space, terminates the read, so if you enter Eric Bloodaxe pretending to be the ill-fated king of York, the response is still:

Hello, Eric!

You can read a whole line (including the terminating newline character) using the getline() function. For example:

```cpp
void hello_line()
{
    cout << "Please enter your name\n";
    string str;
    getline(cin, str);
    cout << "Hello, " << str << "\n";
}
```

With this program, the input Eric Bloodaxe yields the desired output:

Hello, Eric Bloodaxe!

The newline that terminated the line is discarded, so **cin** is ready for the next input line.

The standard strings have the nice property of expanding to hold what you put in them; you don't have to precalculate a maximum size. So, if you enter a couple of megabytes of semicolons, the program will echo pages of semicolons back at you.

### 4.3.3 *I/O of User-Defined Types*

In addition to the I/O of built-in types and standard **strings**, the **iostream** library allows programmers to define I/O for their own types. For example, consider a simple type **Entry** that we might use to represent entries in a telephone book:

```cpp
struct Entry {
    string name;
    int number;
};
```

We can define a simple output operator to write an **Entry** using a `("name",number)` format similar to the one we use for initialization in code:

```cpp
ostream& operator<<(ostream& os, const Entry& e)
{
    return os << "[" << e.name << "," << e.number << "]";
}
```

A user-defined output operator takes its output stream (by reference) as its first argument and **Entry** as its second argument. See §38.4.2 for details.

The corresponding input operator is more complicated because it has to check for correct formatting and deal with errors:

```cpp
istream& operator>>(istream& is, Entry& e)
{
    // read { "name", number } pair. Note: formatted with { ",", and }
    char c, c2;
    if (is >> c && c == '{' && is >> c2 && c2 == '"') { // start with a "
        string name;
        while (is.get(c) && c != '"') // The default value of a string is the empty string: ""
            name += c; // anything before a " is part of the name

        if (is >> c && c == ',') {
            int number = 0;
            if (is >> number >> c && c == '}') { // read the number and a }
                e = {name, number}; // assign to the entry
                return is;
            }
        }
    }
    is.setf(ios_base::failbit); // Register the failure in the stream
    return is;
}
```

An input operation returns a reference to its **istream** which can be used to test if the operation succeeded. For example, when used as a condition, `is >>` means “Did we succeed at reading from is into `c`?”

```cpp
("John Marwood Cleese", 123456)
("Michael Edmund Palin", 987654)
```

We can read such a pair of values from input into an `Entry` like this:

```cpp
for (Entry ee; cin >> ee; ) // read from cin into ee
    cout << ee << "\n"; // write ee to cout
```

The output is:

```cpp
("John Marwood Cleese", 123456)
("Michael Edmund Palin", 987654)
```

See §38.4.1 for more technical details and techniques for writing input operators for user-defined types. See §5.5 and Chapter 37 for a more systematic technique for recognizing patterns in streams of characters (regular expression matching).

## 4.4 Containers

Most computing involves creating collections of values and then manipulating such collections. Reading characters into a `string` and printing out the `string` is a simple example. A class with the main purpose of holding objects is commonly called a _container_. Providing suitable containers for a given task and supporting them with useful fundamental operations are important steps in the construction of any program.

To illustrate the standard-library containers, consider a simple program for keeping names and telephone numbers. This is the kind of program for which different approaches appear “simple and obvious” to people of different backgrounds. The `Entry` class from §4.3.3 can be used to hold a simple phone book entry. Here, we deliberately ignore many real-world complexities, such as the fact that many phone numbers do not have a simple representation as a 32-bit `int`.

### 4.4.1 vector

The most useful standard-library container is `vector`. A `vector` is a sequence of elements of a given type. The elements are stored contiguously in memory:

![](img/998771956065977f4779cce408a47b13_109_0.png)

The `vector` examples in §3.2.2 and §3.4 give an idea of the implementation of `vector` and §13.6 and §31.4 provide an exhaustive discussion.

We can initialize a vector with a set of values of its element type:

```cpp
vector<Entry> phone_book = {
    {"David Hume", 123456},
    {"Karl Popper", 234567},
    {"Bertrand Arthur William Russell", 345678}
};
```

Elements can be accessed through subscripting:

```cpp
void print_book(const vector<Entry>& book)
{
    for (int i = 0; i < book.size(); ++i)
        cout << book[i] << '\n';
}
```

As usual, indexing starts at 0 so that book[0] holds the entry for David Hume. The vector member function size() gives the number of elements.

The elements of a vector constitute a range, so we can use a range-for loop (§2.2.5):

```cpp
void print_book(const vector<Entry>& book)
{
    for (const auto& x : book)     // for "auto" see §2.2.2
        cout << x << '\n';
}
```

When we define a vector, we give it an initial size (initial number of elements):

```cpp
vector<int> v1 = {1, 2, 3, 4};    // size is 4
vector<string> v2;                // size is 0
vector<Shape*> v3(23);            // size is 23; initial element value: nullptr
vector<double> v4(32, 9.9);        // size is 32; initial element value: 9.9
```

An explicit size is enclosed in ordinary parentheses, for example, (23), and by default the elements are initialized to the element type's default value (e.g., nullptr for pointers and 0 for numbers). If you don't want the default value, you can specify one as a second argument (e.g., 9.9 for the 32 elements of v4).

The initial size can be changed. One of the most useful operations on a vector is push_back(), which adds a new element at the end of a vector, increasing its size by one. For example:

```cpp
void input()
{
    for (Entry e; cin >> e;)
        phone_book.push_back(e);
}
```

This reads Entrys from the standard input into phone_book until either the end-of-input (e.g., the end of a file) is reached or the input operation encounters a format error. The standard-library vector is implemented so that growing a vector by repeated push_back()s is efficient.

A vector can be copied in assignments and initializations. For example:

```cpp
vector<Entry> book2 = phone_book;
```

Copying and moving of **vectors** are implemented by constructors and assignment operators as described in §3.3. Assigning a **vector** involves copying its elements. Thus, after the initialization of book2 and phone book, they hold separate copies of every **Entry** in the phone book. When a **vector** holds many elements, such innocent-looking assignments and initializations can be expensive. Where copying is undesirable, references or pointers (§7.2, §7.7) or move operations (§3.3.2, §17.5.2) should be used.

#### 4.4.1.1 Elements

Like all standard-library containers, **vector** is a container of elements of some type **T**, that is, a **vector<T>**. Just about any type qualifies as an element type; built-in numeric types (such as **char**, **int**, and **double**), user-defined types (such as **string**, **Entry**, **list<int>**, and **Matrix<double,2>**), and pointers (such as **const char\***, **Shape\***, and **double\***). When you insert a new element, its value is copied into the container. For example, when you put an integer with the value **7** into a container, the resulting element really has the value **7**. The element is not a reference or a pointer to some object containing **7**. This makes for nice compact containers with fast access. For people who care about memory sizes and run-time performance this is critical.

#### 4.4.1.2 Range Checking

The standard-library **vector** does not guarantee range checking (§31.2.2). For example:

```cpp
void silly(vector<Entry>& book)
{
    int i = book[book.size()];    // book.size() is out of range
    // ...
}
```

That initialization is likely to place some random value in **i** rather than giving an error. This is undesirable, and out-of-range errors are a common problem. Consequently, I often use a simple range-checking adaptation of **vector**:

```cpp
template<typename T>
class Vec : public std::vector<T> {
public:
    using vector<T>::vector; // use the constructors from vector (under the name Vec); see §20.3.5.1

    T& operator[](int i)                 // range check
        { return vector<T>::at(i); }

    const T& operator[](int i) const     // range check const objects; §3.2.1.1
        { return vector<T>::at(i); }
};
```

**Vec** inherits everything from **vector** except for the subscript operations that it redefines to do range checking. The **at()** operation is a **vector** subscript operation that throws an exception of type **out_of_range** if its argument is out of the **vector**'s range (§2.4.3.1, §31.2.2).
