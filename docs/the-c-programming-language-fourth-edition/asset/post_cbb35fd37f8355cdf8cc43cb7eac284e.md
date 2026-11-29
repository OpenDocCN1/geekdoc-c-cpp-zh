
To do this, `setprecision` returns an object that is initialized by 4 and calls `cout.precision(4)` when invoked. Such a manipulator is a function object that is invoked by `<<` rather than by `()`. The exact type of that function object is implementation-defined, but it might be defined like this:

```cpp
struct smanip {
    ios_base& (*f)(ios_base&, int); // function to be called
    int i; // value to be used
    smanip(ios_base& (*ff)(ios_base&, int), int ii) : f{ff}, i{ii} { }
};
```

```cpp
template<typename C, typename Tr>
basic_ostream<C, Tr>& operator<<(basic_ostream<C, Tr>& os, const smanip& m)
{
    m.f(os, m.i); // call m's f with m's stored value
    return os;
}
```

We can now define `setprecision()` like this:

```cpp
inline smanip setprecision(int n)
{
    auto h = [](ios_base& s, int x) -> ios_base& { s.precision(x); return s; };
    return smanip(h, n); // make the function object
}
```

The explicit specification of the return type for the lambda is needed to return a reference. An `ios_base` cannot be copied by a user.

We can now write:

```cpp
cout << setprecision(4) << angle;
```

A programmer can define new manipulators in the style of `smanip` as needed. Doing this does not require modification of the definitions of standard-library templates and classes.

The standard-library manipulators are described in §38.4.5.2.

## Chapter 38 I/O Streams

### 38.4.4 Stream State

In `<ios>`, the standard library defines the base class `ios_base` defining most of the interface to a stream class:

```cpp
template<typename C, typename Tr = char_traits<C>>
class basic_ios : public ios_base {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type;
    using off_type = typename Tr::off_type;
    using traits_type = Tr;
    // ...
};
```

The `basic_ios` class manages the state of a stream:

- The mapping between a stream and its buffers (§38.6)
- The formatting options (§38.4.5.1)
- The use of `locales` (Chapter 39)
- Error handling (§38.3)
- Connections to other streams and stdio (§38.4.4)

It might be the most complicated class in the standard library.

The `ios_base` holds information that does not depend on template arguments:

```cpp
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

The implementation-defined types are all *bitmask types*; that is, they support bitwise logical operations, such as `&` and `|`. Examples are **int** (§11.1.2) and **bitset** (§34.2.2).

The `ios_base` controls an `iostream`'s connection (or lack thereof) to `stdio` (§43.3):

### Fundamental ios_base Operations (§iso.27.5.3.4)

| Operation | Description |
|---|---|
| `ios_base b {};` | Default constructor; protected |
| `~ios_base()` | Destructor; virtual |
| `b2 = sync_with_stdio(b)` | If `b == true`, synchronize ios with stdio; otherwise shared buffers might be corrupted; `b` is the previous synchronization state; static |
| `b = sync_with_stdio()` / `b = sync_with_stdio(true)` | A call of `sync_with_stdio(true)` before the first iostream operation in the execution of a program guarantees that the iostream and stdio (§43.3) I/O operations share buffers. A call of `sync_with_stdio(false)` before the first stream I/O operation prevents buffer sharing and can improve I/O performance significantly on some implementations. |

Note that `ios_base` has no copy or move operations.

### ios_base Stream State iostate Member Constants (§iso.27.5.3.1.3)

| Constant | Meaning |
|---|---|
| `badbit` | Something unexpected and serious happened (e.g., a disk read error) |
| `failbit` | Something unexpected happened (e.g., we looked for a digit and found 'x') |
| `eofbit` | We hit end-of-input (e.g., end-of-file) |
| `goodbit` | All is well |

Functions for reading these bits (`good()`, `fail()`, etc.) in a stream are provided by `basic_ios`.

### ios_base Mode openmode Member Constants (§iso.27.5.3.1.4)

| Constant | Meaning |
|---|---|
| `app` | Append (insert output at end-of-stream) |
| `ate` | At end (position to end-of-stream) |
| `binary` | Don't apply formatting to characters |
| `in` | Input stream |
| `out` | Output stream |
| `trunc` | Truncate stream before use (set the stream's size to zero) |

The exact meaning of `ios_base::binary` is implementation-dependent. However, the usual meaning is that a character gets mapped to a byte. For example:

```cpp
template<typename T>
char* as_bytes(T& i)
{
    return static_cast<char*>(&i); // treat that memory as bytes
}

void test()
{
    ifstream ifs("source", ios_base::binary); // stream mode is binary
    ofstream ofs("target", ios_base::binary); // stream mode is binary
    vector<int> v;
    for (int i; ifs.read(as_bytes(i), sizeof(i));) // read bytes from binary file
        v.push_back(i);
    // ... do something with v ...
    for (auto i : v) // write bytes to binary file:
        ofs.write(as_bytes(i), sizeof(i));
}
```

Use binary I/O when dealing with objects that are “just bags of bits” and do not have an obvious and reasonable character string representation. Images and sound/video streams are examples.

The `seekg()` (§38.6.2) and `seekp()` (§38.6.2) operations require a direction:

### ios_base Direction seekdir Member Constants (§iso.27.5.3.1.5)

| Constant | Meaning |
|---|---|
| `beg` | Seek from beginning of current file |
| `cur` | Seek from current position |
| `end` | Seek backward from end of current file |

Classes derived from `basic_ios` format output and extract objects based on the information stored in their `basic_ios`.

The `ios_base` operations can be summarized:

### basic_ios<C,Tr> (§iso.27.5.5)

| Operation | Description |
|---|---|
| `basic_ios ios {p};` | Construct ios given the stream buffer pointed to by `p` |
| `ios.~basic_ios()` | Destroy ios: release all of ios's resources |
| `bool b {ios};` | Conversion to bool: `b` is initialized to `!ios.fail()`; explicit `b = !ios`; `b = ios.fail()` |
| `st = ios.rdstate()` | `st` is the iostate of ios |
| `ios.clear(st)` | Set the iostate of ios to `st` |
| `ios.clear()` | Set the iostate of ios to good |
| `ios.setstate(st)` | Add `st` to ios's iostate |
| `ios.good()` | Is the state of ios good (is goodbit set)? |
| `ios.eof()` | Is the state of ios end-of-file? |
| `ios.fail()` | Is the state of ios fail? |
| `ios.bad()` | Is the state of ios bad? |
| `st = ios.exceptions()` | `st` is the exceptions bits of the iostate of ios |
| `ios.exceptions(st)` | Set the exceptions bits of ios's iostate to `st` |
| `p = ios.tie()` | `p` is a pointer to a tied stream or `nullptr` |
| `p = ios.tie(os)` | Tie output stream `os` to ios; `p` is a pointer to the previously tied stream or `nullptr` |
| `p = ios.rdbuf()` | `p` is a pointer to ios's stream buffer |
| `p = ios.rdbuf(p2)` | Set ios's stream buffer to the one pointed to by `p2`; `p` is a pointer to the previous stream buffer |
| `ios3 = ios.copyfmt(ios2)` | Copy the parts of ios2's state related to formatting to ios; call any ios2 callback of type `copyfmt_event`; copy the values pointed to by `ios2.pword` and `ios2.iword`; `ios3` is the previous format state |
| `c = ios.fill()` | `c` is the fill character of ios |
| `c2 = ios.fill(c)` | Set `c` to be the fill character of ios; `c2` is the previous fill character |
| `loc2 = ios.imbue(loc)` | Set ios's locale to `loc`; `loc2` is the previous locale |
| `c2 = narrow(c, d)` | `c2` is a char value obtained by converting `c` of `char_type`; `d` is a default value: `use_facet<ctype<char_type>>(getloc()).narrow(c, d)` |
| `c2 = widen(c)` | `c2` is a `char_type` value obtained by converting `c` of char type: `use_facet<ctype<char_type>>(getloc()).widen(c)` |
| `ios.init(p)` | Set ios to the default state and use the stream buffer pointed to by `p`; protected |
| `ios.set_rdbuf(p)` | Make ios use the stream buffer pointed to by `p`; protected |
| `ios.move(ios2)` | Copy and move operation; protected |
| `ios.swap(ios2)` | Exchange the states of ios and ios2; protected; noexcept |

The conversion of an ios (including istreams and ostreams) to bool is essential to the usual idiom for reading many values:

```cpp
for (X x; cin >> x; ) {
    // ...
}
```

Here, the return value of `cin >> x` is a reference to cin's ios. This ios is implicitly converted to a bool representing the state of cin. Thus, we could equivalently have written:

```cpp
for (X x; !(cin >> x).fail();) {
    // ...
}
```

The `tie()` is used to ensure that output from a tied stream appears before an input from the stream to which it is tied. For example, `cout` is tied to `cin`:

```cpp
cout << "Please enter a number: ";
int num;
cin >> num;
```

This code does not explicitly call `cout.flush()`, so had `cout` not been tied to `cin`, the user would not see the request for input.
