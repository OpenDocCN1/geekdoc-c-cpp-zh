
## 38.2 The I/O Stream Hierarchy

An istream can be connected to an input device (e.g., a keyboard), a file, or a string. Similarly, an ostream can be connected to an output device (e.g., a text window or an HTML engine), a file, or a string. The I/O stream facilities are organized in a class hierarchy:

![](img/998771956065977f4779cce408a47b13_1090_0.png)

The classes suffixed by <> are templates parameterized on the character type. A dotted line indicates a virtual base class (§21.3.5).

The key class is basic_ios in which most of the implementation and many of the operations are defined. However, most casual (and not-so-casual) users never see it: it is mostly an implementation detail of the streams. It is described in §38.4.4. Most of its facilities are described in the context of their function (e.g., formatting; §38.4.5).

### 38.2.1 File Streams

In <fstream>, the standard library provides streams to and from a file:

- `ifstream` for reading from a file
- `ofstream` for writing to a file
- `fstream` for reading from and writing to a file

The file streams follow a common pattern, so I describe only fstream:

```
template<typename C, typename Tr=char_traits<C>>
class basic_fstream
    : public basic_iostream<C,Tr> {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type; // for positions in file
    using off_type = typename Tr::off_type; // for offsets in file
    using traits_type = Tr;
    // ...
};
```

The set of `fstream` operations is fairly simple:

| basic_fstream<C,Tr> (§iso.27.9) | |
| --- | --- |
| `fstream fs();` | `fs` is a file stream not attached to a file |
| `fstream fs(s,m);` | `fs` is a file stream opened for a file called `s` with mode `m`; `s` can be a `string` or a C-style string |
| `fstream fs(fs2);` | Move constructor: `fs2` is moved to `fs`; `fs2` becomes unattached |
| `fs=move(fs2)` | Move assignment: `fs2` is moved to `fs`; `fs2` becomes unattached |
| `fs.swap(fs2)` | Exchange the states of `fs` and `fs2` |
| `p=fs.rdbuf()` | `p` is a pointer to `fs`'s file stream buffer (`basic_filebuf<C,Tr>`) |
| `fs.is_open()` | Is `fs` open? |
| `fs.open(s,m)` | Open a file called `s` with mode `m` and have `fs` refer to it; sets `fs`'s `failbit` if it couldn't open the file; `s` can be a `string` or a C-style string |
| `fs.close()` | Close the file associated with `fs` (if any) |

In addition, the string streams override the `basic_ios` protected virtual functions `underflow()`, `pbackfail()`, `overflow()`, `seekoff()`, and `seekpos()` (§38.6).

A file stream does not have copy and copy operations. If you want two names to refer to the same file stream, use a reference or a pointer, or carefully manipulate file `streambuf`s (§38.6).

If an `fstream` fails to open, the stream is in the `bad()` state (§38.3).

There are six file stream aliases defined in `<fstream>`:

```
using ifstream = basic_ifstream<char>;
using wifstream = basic_ifstream<wchar_t>;
using ofstream = basic_ofstream<char>;
using wofstream = basic_ofstream<wchar_t>;
using fstream = basic_fstream<char>;
using wfstream = basic_fstream<wchar_t>;
```

You can open a file in one of several modes, as specified in `ios_base` (§38.4.4):

| Stream Modes (§iso.27.5.3.1.4) | |
| --- | --- |
| `ios_base::app` | Append (i.e., add to the end of the file) |
| `ios_base::ate` | "At end" (open and seek to the end) |
| `ios_base::binary` | Binary mode; beware of system-specific behavior |
| `ios_base::in` | For reading |
| `ios_base::out` | For writing |
| `ios_base::trunc` | Truncate the file to 0 length |

In each case, the exact effect of opening a file may depend on the operating system, and if an operating system cannot honor a request to open a file in a certain way, the result will be a stream that is in the `bad()` state (§38.3). For example:

```
ofstream ofs("target");     // "" or "output" implying ios::out
if (!ofs)
    error("couldn't open 'target' for writing");
```

```
fstream ifs; // " " for "input" implying ios::in
ifs.open("source",ios_base::in);
if (!ifs)
    error("couldn't open 'source' for reading");
```

For positioning in a file, see §38.6.1.

### 38.2.2 String Streams

In <sstream>, the standard library provides streams to and from a string:

- istringstream for reading from a string
- ostringstream for writing to a string
- stringstream for reading from and writing to a string

The string streams follow a common pattern, so I describe only stringstream:

```
template<typename C, typename Tr = char_traits<C>, typename A = allocator<C>>
class basic_stringstream
: public basic_iostream<C,Tr> {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type; // for positions in string
    using off_type = typename Tr::off_type; // for offsets in string
    using traits_type = Tr;
    using allocator_type = A;
    // ...
};
```

The stringstream operations are:

| | basic_stringstream<C,Tr,A> (§iso.27.8) |
| --- | --- |
| `stringstream ss (m);` | `ss` is an empty string stream with mode `m` |
| `stringstream ss ();` | Default constructor: `stringstream ss (ios_base::out|ios_base::in);` |
| `stringstream ss (s,m);` | `ss` is a string stream with its buffer initialized from the string `s` with mode `m` |
| `stringstream ss (s);` | `stringstream ss (s,ios_base::out|ios_base::in);` |
| `stringstream ss (ss2);` | Move constructor: `ss2` is moved to `ss`; `ss2` becomes empty |
| `ss.move(ss2)` | Move assignment: `ss2` is moved to `ss`; `ss2` becomes empty |
| `p=ss.rdbuf()` | `p` points to `ss`'s string stream buffer (a `basic_stringbuf<C,Tr,A>`) |
| `ss=ss.str()` | `ss` is a string copy of the characters in `ss`: `ss.rdbuf()->str()` |
| `ss.str(s)` | `ss`'s buffer is initialized from the string `s`: `ss.rdbuf()->str(s)`; if `ss`'s mode is `ios::ate` ("at end") values written to `ss` are added after the characters from `s`; otherwise values written overwrites the characters from `s` |
| `ss.swap(ss2)` | Exchange the states of `ss` and `ss2` |

The open modes are described in §38.4.4. For an `istringstream`, the default mode is `ios_base::in`. For an `ostringstream`, the default mode is `ios_base::out`.

In addition, the string streams override the `basic_ios` protected virtual functions `underflow()`, `pbackfail()`, `overflow()`, `setbuf()`, `seekoff()`, and `seekpos()` (§38.6).

A string stream does not have copy operations. If you want two names to refer to the same string stream, use a reference or a pointer.

There are six string stream aliases defined in `<sstream>`:

```
using istringstream = basic_istringstream<char>;
using wistringstream = basic_istringstream<wchar_t>;
using ostringstream = basic_ostringstream<char>;
using wostringstream = basic_ostringstream<wchar_t>;
using stringstream = basic_stringstream<char>;
using wstringstream = basic_stringstream<wchar_t>;
```

For example:

```
void test1()
{
    ostringstream oss ("Label: ", ios::ate); // write at end
    cout << oss.str() << "\n"; // writes "Label: "
    oss << "val"; // writes "Label: val" appended after "Label: "
    cout << oss.str() << "\n"; // writes "Label: val" (val overwrites "Label: ")
    ostringstream oss2 ("Label: "); // write at beginning
    cout << oss2.str() << "\n"; // writes "Label: "
    oss2 << "val"; // writes "Label: val" (val overwrites "Label: ")
    cout << oss2.str() << "\n"; // writes "val." (val overwrites "Label: ")
}
```

I tend to use `str()` only to read a result from an `istringstream`.

It is not possible to directly output a string stream; `str()` must be used:

```
void test2()
{
    istringstream iss;
    iss.str("Foobar"); // Fill iss
    cout << iss << "\n"; // writes 1
    cout << iss.str() << "\n"; // OK: writes "Foobar"
}
```

The reason for the probably surprising 1 is that an `ostream` converts to its state for testing:

```
if (iss) { // the last operation of iss succeeded; iss's state is good() or eof()
    ...
} else { // handle problem
}
```

## 38.3 Error Handling

An iostream can be in one of four states, defined in `basic_ios` from `<ios>` (§38.4.4):

| Stream States (§iso.27.5.5.4) | |
| --- | --- |
| `good()` | The previous iostream operations succeeded |
| `eof()` | We hit end-of-input ("end-of-file") |
| `fail()` | Something unexpected happened (e.g., we looked for a digit and found ‘x’) |
| `bad()` | Something unexpected and serious happened (e.g., disk read error) |

Any operation attempted on a stream that is not in the `good()` state has no effect; it is a no-op. An iostream can be used as a condition. In that case, the condition is true (succeeds) if the state of the iostream is `good()`. That is the basis for the idiom for reading a stream of values:

```
for (X x; cin>>x) { // read an input buffer of type X
... // do something with x ...
}
// we get here when >> couldn’t read another X from cin
```

After a read failure, we might be able to clear the stream and proceed:

```
int i;
if (cin>>i) {
... // use i ...
} else if (cin.fail()) { // possibly a formatting error
    cin.clear();
    string s;
    if (cin>>s) { // we might be able to use a string to recover
    ... // use s ...
    }
}
```

Alternatively, errors can be handled using exceptions:

| Exception Control: `basic_ios<C,Tr>` (§38.4.4, §iso.27.5.5) | |
| --- | --- |
| `st=ios::exceptions()` | `st` is the `iostate` of `ios` |
| `ios::exceptions(st)` | Set `ios`’s `iostate` to `st` |

For example, we can make `cin` throw a `basic_ios::failure` when its state is set to `bad()` (e.g., by a `cin.setstate(ios_base::badbit)`):

```
cin.exceptions(ios::exceptions()|ios_base::badbit);
```

For example:

```
struct to_guard { // RAII class for iostream exceptions
    iostream& ss;
    auto old_e = ss.exceptions();
    // guard(iostream& ss, ios_base::iostate e): ss{ ss.exceptions(ss.exceptions()|e); }
    ~to_guard() { ss.exceptions(old_e); }
};
```
