The type `openmode` is a bitmask type (17.5.2.1.3). It contains the elements indicated in Table 125.

| Element | Effect(s) if set |
|---|---|
| app | seek to end before each write |
| ate | open and seek to end immediately after opening |
| binary | perform input and output in binary mode (as opposed to text mode) |
| in | open for input |
| out | open for output |
| trunc | truncate an existing stream when opening |

# 27.5.3.1.5 Type ios_base::seekdir

```
typedef T4 seekdir;
```

The type `seekdir` is an enumerated type (17.5.2.1.2) that contains the elements indicated in Table 126.

| Element | Meaning |
|---|---|
| beg | request a seek (for subsequent input or output) relative to the beginning of the stream |
| cur | request a seek relative to the current position within the sequence |
| end | request a seek relative to the current end of the sequence |

# 27.5.3.1.6 Class ios_base::Init

```
namespace std {
class ios_base::Init {
public:
Init();
~Init();
private:
static int init_cnt; // exposition only
};
};
```

Class Init describes an object whose construction ensures the construction of the eight objects declared in <iostream> (27.4) that associate file stream buffers with the standard C streams provided for by the functions declared in <cstdio> (27.9.2).

For the sake of exposition, the maintained data is presented here as:
— static int init_cnt, counts the number of constructor and destructor calls for class Init, initialized to zero.

```
Init();
```

Effects: Constructs an object of class Init. Constructs and initializes the objects cin, cout, cerr, clog, wcin, wcout, wcerr, and wclog if they have not already been constructed and initialized.

```
~Init();
```

§ 27.5.3.1.6