
```
explicit basic_ostream(basic_streambuf<char_type, Tr>* sb);
virtual ~basic_ostream(); // release all resources

class sentry; // see §38.4.1
...
protected:
// move but no copy:
basic_ostream(const basic_ostream& rhs) = delete;
basic_ostream& operator=(const basic_ostream& rhs);
basic_ostream& operator=(const basic_ostream& rhs) = delete;
basic_ostream& operator=(const basic_ostream& rhs);
... };
```

An ostream offers formatted output, unformatted output (output of characters), and simple operations on its streambuf (§38.6):

| Output Operations (§iso.27.7.3.6, §iso.27.7.3.7, §iso.21.4.8.9) |
|---|
| out << x | Write x to out according to x’s type; x can be an arithmetic type, a pointer, a basic_string, a bitset, a complex, a valarray, or any type for which a user has defined a suitable operator<<() |
| out.put(c) | Write the character c to out |
| out.write(p, n) | Write the characters [p:p+n) to out |
| out.flush() | Empty the character buffer to the destination |
| pos = out.tellp() | pos is the position of out’s put pointer |
| out.seekp(pos) | Place out’s put pointer at position pos |
| out.seekp(off, dir) | Place out’s put pointer at the offset off in the direction dir |

Unless otherwise stated, an ostream operation returns a reference to its ostream, so that we can “chain” operations. For example:

```
cout << "The value of x is " << x << '\n';
```

Note that char values are output as characters rather than small integers. For example:

```
void print_val(char ch)
{
    cout << "the value of " << ch << " is " << int(ch) << '\n';
}
```

```
void test()
{
    print_val('a');
    print_val('A');
}
```

This prints:

```
the value of 'a' is 97
the value of 'A' is 65
```

Versions of operator << for user-defined types are usually trivial to write:

```
template<typename T>
struct Named_val {
 string name;
 T value;
 };
```

```
ostream& operator<<(ostream& os, const Named_val& nv)
{
 return os << '{' << nv.name << ':' << nv.value << '}';
}
```

This will work for every Named_val<X> where X has a << defined. For full generality, << must be defined for basic_string<char>.

## 38.4.2.1 Virtual Output Functions

The ostream members are not virtual. The output operations that a programmer can add are not members, so they cannot be virtual either. One reason for this is to achieve close to optimal performance for simple operations such as putting a character into a buffer. This is a place where run-time efficiency is often crucial so that inlining is a must. Virtual functions are used to achieve flexibility for the operations dealing with buffer overflow and underflow only (§38.6).

However, a programmer sometimes wants to output an object for which only a base class is known. Since the exact type isn't known, correct output cannot be achieved simply by defining a << for each new type. Instead, a virtual output function can be provided in an abstract base:

```
class My_base {
public:
 ...
 virtual ostream& put(ostream& s) const = 0; // write 'this' to s
};
```

```
ostream& operator<<(ostream& s, const My_base& r)
{
 return r.put(s); // use the right put()
}
```

That is, put() is a virtual function that ensures that the right output operation is used in <<.

Given that, we can write:

```
class Sometype : public My_base {
public:
 ...
 ostream& put(ostream& s) const override; // the real output function
};
```

```
void f(const My_base& r, Sometype& s) // use << which calls the right put()
{
 cout << r << s;
}
```

This integrates the virtual put() into the framework provided by ostream and <<. The technique is generally useful to provide operations that act like virtual functions, but with the run-time selection based on their second argument. This is similar to the technique that under the name double dispatch is often used to select an operation based on two dynamic types (§22.3.1). A similar technique can be used to make input operations virtual (§22.2.4).

## 38.4.3 Manipulators

If a pointer to function is given as the second argument to <<, the function pointed to is called. For example, cout << cpf means p(cout). Such a function is called a manipulator. Manipulators that take arguments can be useful. For example:

```
cout << setprecision(4) << angle;
```

This prints the value of the floating-point variable angle with four digits.

To do this, setprecision returns an object that is initialized by 4 and calls cout.precision(4) when invoked. Such a manipulator is a function object that is invoked by << rather than by (). The exact type of that function object is implementation-defined, but it might be defined like this:

```
struct snanip {
    ios_base& (*f)(ios_base&, int);    // function to be called
    int i;                           // value to be used
    snanip(ios_base&(*ff)(ios_base&, int), int ii) : f(ff), i(ii) { }
};
```

```
template<typename C, typename Tr>
basic_ostream<C, Tr>& operator<<(basic_ostream<C, Tr>& os, const snanip& m)
{
    m.f(os, m.i);    // call m's f with m's stored value
    return os;
}
```

We can now define setprecision() like this:

```
inline snanip setprecision(int n)
{
    auto h = [](ios_base& s, int x) -> ios_base& { s.precision(x); return s; };
    return snanip(h, n);    // make the function object
}
```

The explicit specification of the return type for the lambda is needed to return a reference. An ios_base cannot be copied by a user.

We can now write:

```
cout << setprecision(4) << angle;
```

A programmer can define new manipulators in the style of snanip as needed. Doing this does not require modification of the definitions of standard-library templates and classes.

The standard-library manipulators are described in §38.4.5.2.

## 38.4.4 Stream State

In <ios>, the standard library defines the base class ios_base defining most of the interface to a stream class:

```
template<typename C, typename Tr = char_traits<C>>
class basic_ios : public ios_base {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type;
    using off_type = Tr::off_type;
    using traits_type = Tr;
    // ...
};
```

The basic_ios class manages the state of a stream:

- The mapping between a stream and its buffers (§38.6)
- The formatting options (§38.4.5.1)
- The use of locales (Chapter 39)
- Error handling (§38.3)
- Connections to other streams and stdio (§38.4.4)

It might be the most complicated class in the standard library.

The basic_ios holds information that does not depend on template arguments:

```
class ios_base {
public:
    using fmtflags = /* implementation-defined type */;
    using iostate = /* implementation-defined type */;
    using openmode = /* implementation-defined type */;
    using seekdir = /* implementation-defined type */;
    class failure; // exception class
    class Init; // initialize standard iostreams
};
```

The implementation-defined types are all bitmask types; that is, they support bitwise logical operations, such as & and |. Examples are int (§11.1.2) and bitset (§34.2.2).

The ios_base controls an iostream's connection (or lack thereof) to stdio (§43.3):

| Fundamental ios_base Operations (§iso.27.5.3.4) |
|---|
| ios_base b(); | Default constructor; protected |
| ios_base::ios_base(); | Destructor: virtual |
| b2 = sync_with_stdio(b) | If b == true synchronize ios with stdio; otherwise shared buffers might be corrupted; b is the previous synchronization state; static |
| b = sync_with_stdio() | b = sync_with_stdio(true) |

A call of sync_with_stdio(true) before the first iostream operation in the execution of a program guarantees that the iostream and stdio (§43.3) I/O operations share buffers. A call of sync_with_stdio(false) before the first stream I/O operation prevents buffer sharing and can improve I/O performance significantly on some implementations.
Note that ios_base has no copy or move operations.

| Member | Description |
|---|---|
| badbit | Something unexpected and serious happened (e.g., a disk read error) |
| failbit | Some unexpected happened (e.g., we looked for a digit and found ‘x’) |
| eofbit | We hit end-of-input (e.g., end-of-file) |
| goodbit | All is well |

Functions for reading these bits (good(), fail(), etc.) in a stream are provided by basic_ios.

| Member | Description |
|---|---|
| app | Append (insert output at end-of-stream) |
| ate | At end (position to end-of-stream) |
| binary | Don’t apply formatting to characters |
| in | Input stream |
| out | Output stream |
| trunc | Truncate stream before use (set the stream’s size to zero) |

The exact meaning of ios_base::binary is implementation-dependent. However, the usual meaning is that a character gets mapped to a byte. For example:

```
template<typename T>
char* as_bytes(T& i)
{
    return static_cast<char*>(&i); // treat that memory as bytes
}

void test()
{
    ifstream ifs("source", ios_base::binary); // stream mode is binary
    ofstream ofs("target", ios_base::binary); // stream mode is binary

    vector<char> v;

    for (int i; ifs.read(as_bytes(i), sizeof(i)); ) // read bytes from binary file
        v.push_back(i);

    // ... do something with v ...

    for (auto i : v) // write bytes to binary file:
        ofs.write(as_bytes(i), sizeof(i));
}
```

Use binary I/O when dealing with objects that are “just bags of bits” and do not have an obvious and reasonable character string representation. Images and sound/video streams are examples.
