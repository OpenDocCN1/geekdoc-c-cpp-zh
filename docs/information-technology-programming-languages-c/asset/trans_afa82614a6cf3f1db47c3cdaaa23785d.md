

## Table 107 — fmtflags effects

| Element | Effect(s) if set |
|---|---|
| boolalpha | insert and extract bool type in alphabetic format |
| dec | converts integer input or generates integer output in decimal base |
| fixed | generate floating-point output in fixed-point notation |
| hex | converts integer input or generates integer output in hexadecimal base |
| internal | adds fill characters at a designated internal point in certain generated output, or identical to right if no such point is designated |
| left | adds fill characters on the right (final positions) of certain generated output |
| oct | converts integer input or generates integer output in octal base |
| right | adds fill characters on the left (initial positions) of certain generated output |
| scientific | generates floating-point output in scientific notation |
| showbase | generates a prefix indicating the numeric base of generated integer output |
| showpoint | generates a decimal-point character unconditionally in generated floating-point output |
| showpos | generates a + sign in non-negative generated numeric output |
| skipws | skips leading whitespace before certain input operations |
| unitbuf | flushes output after each output operation |
| uppercase | replaces certain lowercase letters with their uppercase equivalents in generated output |

## Table 108 — fmtflags constants

| Constant | Allowable values |
|---|---|
| adjustfield | left, right, internal |
| basefield | dec, oct, hex |
| floatfield | scientific, fixed |

## Table 109 — iostate effects

| Element | Effect(s) if set |
|---|---|
| badbit | indicates a loss of integrity in an input or output sequence (such as an irrecoverable read error from a file); |
| eofbit | indicates that an input operation reached the end of an input sequence; |
| failbit | indicates that an input operation failed to read the expected characters, or that an output operation failed to generate the desired characters. |

## Table 110 — openmode effects

| Element | Effect(s) if set |
|---|---|
| app | seek to end before each write |
| ate | open and seek to end immediately after opening |
| binary | perform input and output in binary mode (as opposed to text mode) |
| in | open for input |
| out | open for output |
| trunc | truncate an existing stream when opening |

| Element | Meaning |
|---|---|
| beg | request a seek (for subsequent input or output) relative to the beginning of the stream |
| cur | request a seek relative to the current position within the sequence |
| end | request a seek relative to the current end of the sequence |

## 30.5.3.1.6 Class ios_base::Init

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

1 The class Init describes an object whose construction ensures the construction of the eight objects declared in <iostream> (30.4) that associate file stream buffers with the standard C streams provided for by the functions declared in <cstdio> (30.11.1).

2 For the sake of exposition, the maintained data is presented here as:

- (2.1) — static int init_cnt, counts the number of constructor and destructor calls for class Init, initialized to zero.

```
Init();
```

3 Effects: Constructs an object of class Init. Constructs and initializes the objects cin, cout, cerr, clog, wcin, wcout, wcerr, and wclog if they have not already been constructed and initialized.

```
~Init();
```

4 Effects: Destroys an object of class Init. If there are no other instances of the class still in existence, calls cout.flush(), cerr.flush(), clog.flush(), wcout.flush(), wcerr.flush(), wclog.flush().

## 30.5.3.2 ios_base state functions

```
fmtflags flags() const;
```

1 Returns: The format control information for both input and output.

```
fmtflags flags(fmtflags fmtfl);
```

2 Postconditions: fmtfl == flags().

3 Returns: The previous value of flags().

```
fmtflags setf(fmtflags fmtfl);
```

4 Effects: Sets fmtfl in flags().

5 Returns: The previous value of flags().

```
fmtflags setf(fmtflags fmtfl, fmtflags mask);
```

6 Effects: Clears mask in flags(), sets fmtfl & mask in flags().

7 Returns: The previous value of flags().

```
void unsetf(fmtflags mask);
```

8 Effects: Clears mask in flags().

9 streamsize precision() const;

Returns: The precision to generate on certain output conversions.

```
streamsize precision(streamsize prec);
```

10 Postconditions: prec == precision().

11 Returns: The previous value of precision().

12 streamsize width() const;

Returns: The minimum field width (number of characters) to generate on certain output conversions.

```
streamsize width(streamsize wide);
```

13 Postconditions: wide == width().

14 Returns: The previous value of width().

## 30.5.3.3 ios_base functions [ios.base.locales]

```
locale imbue(const locale& loc);
```

1 Effects: Calls each registered callback pair (fn, index) (30.5.3.6) as (*fn)(imbue_event, *this, index) at such a time that a call to ios_base::getloc() from within fn returns the new locale value loc.

2 Returns: The previous value of getloc().

3 Postconditions: loc == getloc().

```
locale getloc() const;
```

4 Returns: If no locale has been imbued, a copy of the global C++ locale, locale(), in effect at the time of construction. Otherwise, returns the imbued locale, to be used to perform locale-dependent input and output operations.

## 30.5.3.4 ios_base static members [ios.members.static]

```
bool sync_with_stdio(bool sync = true);
```

1 Returns: true if the previous state of the standard iostream objects (30.4) was synchronized and otherwise returns false. The first time it is called, the function returns true.

2 Effects: If any input or output operation has occurred using the standard streams prior to the call, the effect is implementation-defined. Otherwise, called with a false argument, it allows the standard streams to operate independently of the standard C streams.

3 When a standard iostream object str is synchronized with a standard stdio stream f, the effect of inserting a character c by fputc(f, c); is the same as the effect of str.rdbuf()->sputc(c); for any sequences of characters; the effect of extracting a character c by c = fgetc(f); is the same as the effect of c = str.rdbuf()->sbumpc(); for any sequences of characters; and the effect of pushing back a character c by ungetc(c, f); is the same as the effect of str.rdbuf()->sputbackc(c); for any sequence of characters. 292)

## 30.5.3.5 ios_base storage functions [ios.base.storage]

```
static int xalloc();
```

- 1 Returns: index++.

- 2 Remarks: Concurrent access to this function by multiple threads shall not result in a data race (4.7).

```
long& iword(int idx);
```

- 3 Effects: If iarray is a null pointer, allocates an array of long of unspecified size and stores a pointer to its first element in iarray. The function then extends the array pointed at by iarray as necessary to include the element array[idx]. Each newly allocated element of the array is initialized to zero. The reference returned is invalid after any other operations on the object. 339 However, the value of the storage referred to is retained, so that until the next call to copyfmt, calling iword with the same index yields another reference to the same value. If the function fails, 334 and *this is a base class subobject of a basic_ios<> object or subobject, the effect is equivalent to calling basic_ios<>::setstate(badbit) on the derived object (which may throw failure).

- 4 Returns: On success iarray[idx]. On failure, a valid long initialized to 0.

```
void** pword(int idx);
```

- 5 Effects: If iarray is a null pointer, allocates an array of pointers to void of unspecified size and stores a pointer to its first element in parray. The function then extends the array pointed at by parray as necessary to include the element parray[idx]. Each newly allocated element of the array is initialized to a null pointer. The reference returned is invalid after any other operations on the object. However, the value of the storage referred to is retained, so that until the next call to copyfmt, calling pword with the same index yields another reference to the same value. If the function fails, 395 and *this is a base class subobject of a basic_ios<> object or subobject, the effect is equivalent to calling basic_ios<>::setstate(badbit) on the derived object (which may throw failure).

- 6 Returns: On success parray[idx]. On failure a valid void* initialized to 0.

- 7 Remarks: After a subsequent call to pword(int) for the same object, the earlier return value may no longer be valid.

292) This implies that operations on a standard iostream object can be mixed arbitrarily with operations on the corresponding stdio stream. In practical terms, synchronization usually means that a standard iostream object and a standard stdio object share a buffer.
293) An implementation is free to implement both the integer array pointed at by iarray and the pointer array pointed at by parray as sparse data structures, possibly with a one-element cache for each.
294) For example, because it cannot allocate space.
295) For example, because it cannot allocate space.

