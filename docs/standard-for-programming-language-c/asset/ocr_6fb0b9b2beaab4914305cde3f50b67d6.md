The type `seekdir` is an enumerated type (17.4.2.1.3) that contains the elements indicated in Table 111.

# Table 111 — seekdir effects

| Element | Meaning |
|---|---|
| beg | request a seek (for subsequent input or output) relative to the beginning of the stream |
| cur | request a seek relative to the current position within the sequence |
| end | request a seek relative to the current end of the sequence |

# 27.5.3.1.6 Class ios_base::Init [ios::Init]

```
namespace std {
class ios_base::Init {
public:
    Init();
    ~Init();
private:
    static int init_cnt; // exposition only
};
}
```

The class Init describes an object whose construction ensures the construction of the eight objects declared in <iostream> (27.4) that associate file stream buffers with the standard C streams provided for by the functions declared in <cstdio> (27.11.1).

For the sake of exposition, the maintained data is presented here as:

— static int init_cnt, counts the number of constructor and destructor calls for class Init, initialized to zero.

```
Init();
```

Effects: Constructs an object of class Init. Constructs and initializes the objects cin, cout, cerr, clog, wcin, wcout, wcerr, and wclog if they have not already been constructed and initialized.

```
~Init();
```

Effects: Destroys an object of class Init. If there are no other instances of the class still in existence, calls cout.flush(), cerr.flush(), clog.flush(), wcout.flush(), wcerr.flush(), wclog.flush().

# 27.5.3.2 ios_base state functions [fmtflags.state]

```
fmtflags flags() const;
```

Returns: The format control information for both input and output.

```
fmtflags flags(fmtflags fmtfl);
```

Postconditions: fmtfl == flags().

Returns: The previous value of flags().

```
fmtflags setf(fmtflags fmtfl);
```

Effects: Sets fmtfl in flags().

Returns: The previous value of flags().

```
fmtflags setf(fmtflags fmtfl, fmtflags mask);
```