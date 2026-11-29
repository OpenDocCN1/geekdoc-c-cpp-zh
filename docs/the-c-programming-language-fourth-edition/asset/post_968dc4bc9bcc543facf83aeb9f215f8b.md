
## ios_base Operations (§iso.27.5.3.5, §iso.27.5.3.6)

| Operation | Description |
| :--- | :--- |
| i=xalloc() | i is the index of a new (iword, pword) pair |
| static r=iob.iword(i) | r is a reference to the ith long |
| r=iob.pword(i) | r is a reference to the ith void* |
| iob.register_callback(fn,i) | Register callback fn to iword(i) |

Sometimes, people want to add to the state of a stream. For example, one might want a stream to "know” whether a complex should be output in polar or Cartesian coordinates. Class `ios_base` provides a function `xalloc()` to allocate space for such simple state information. The value returned by `xalloc()` identifies a pair of locations that can be accessed by `iword()` and `pword()`.

Sometimes, an implementer or a user needs to be notified about a change in a stream’s state. The `register_callback()` function “registers” a function to be called when its “event” occurs. Thus, a call of `imbue()`, `copyfmt()`, or “ios_base()” will call a function “registered” for an `imbue_event`, `copyfmt_event`, or `erase_event`, respectively. When the state changes, registered functions are called with the argument `i` supplied by their `register_callback()`.

The event and event_callback types are defined in `ios_base`:

```cpp
enum event {
    erase_event,
    imbue_event,
    copyfmt_event
};
using event_callback = void (*)(event, ios_base&, int index); // 38.4.5
```

### 38.4.5 Formatting

The format of stream I/O is controlled by a combination of object type, stream state (§38.4.4), format state (§38.4.5.1), locale information (Chapter 39), and explicit operations (e.g., manipulators; §38.4.5.2).

#### 38.4.5.1 Formatting State

In `<ios>`, the standard library defines a set of formatting constants of an implementation-defined bitmask type `fmtflags` as members of class `ios_base`:

**ios_base Formatting `fmtflags` Constants (§iso.27.5.3.1.2)**

- **boolalpha**: Use symbolic representation of true and false
- **dec**: Integer base is 10
- **hex**: Integer base is 16
- **oct**: Integer base is 8
- **fixed**: Floating-point format dddd. dd
- **scientific**: Scientific format d. ddddEdd
- **internal**: Pad between a prefix (such as +) and the number
- **left**: Pad after the value
- **right**: Pad before the value
- **showbase**: On output, prefix octal numbers by 0 and hexadecimal numbers by 0x
- **showpoint**: Always show the decimal point (e.g., 123. )
- **showpos**: Show + for positive numbers (e.g., +123)
- **skipws**: Skip whitespace on input
- **unitbuf**: Flush after each output operation
- **uppercase**: Use uppercase in numeric output, e.g., 1.2E10 and 0X1A2
- **adjustfield**: Set a value's placement in its field: left, right, or internal
- **basefield**: Set the integer's base: dec, oct, or hex
- **floatfield**: Set the floating-point format: scientific or fixed

Curiously, there are no `defaultfloat` or `hexfloat` flags. To get the equivalent, use manipulators `defaultfloat` and `hexfloat` (§38.4.5.2), or manipulate the `ios_base` directly:

```cpp
ios::unsetf(ios_base::floatfield); // use the default floating-point format
ios.setf(ios_base::fixed | ios_base::scientific, ios_base::floatfield);
// use hexadecimal floats
```

An iostream's format state can be read and written (set) by operations provided in its `ios_base`:

**ios_base Formatting `fmtflags` Operations (§iso.27.5.3.2)**

| Operation | Description |
| :--- | :--- |
| f=ios.flags() | f is ios's formatting flags |
| f2=ios.flags(f) | Set ios's formatting flags to f; f2 is the old value of the flags |
| f2=ios.setf(f) | Set ios's formatting flags to f; f2 is the old value of the flags |
| f2=ios.setf(f,m) f2=ios.setf(f&m) | (Note: OCR text suggests two related operations or a typo in original, preserving text as "f2=ios.setf(f,m) f2=ios.setf(f&m)") |
| ios.unsetf(f) | Clear the flags f in ios |
| n=ios.precision() | n is ios's precision |
| n2=ios.precision(n) | Set ios's precision to n; n2 is the old precision |
| n=ios.width() | n is ios's width |
| n2=ios.width(n) | Set ios's width to n; n2 is the old width |

Precision is an integer that determines the number of digits used to display a floating-point number:

- The general format (`defaultfloat`) lets the implementation choose a format that presents a value in the style that best preserves the value in the space available. The precision specifies the maximum number of digits.
- The scientific format (`scientific`) presents a value with one digit before a decimal point and an exponent. The precision specifies the maximum number of digits after the decimal point.
- The fixed format (`fixed`) presents a value as an integer part followed by a decimal point and a fractional part. The precision specifies the maximum number of digits after the decimal point. For example, see §38.4.5.2.

Floating-point values are rounded rather than just truncated, and `precision()` doesn't affect integer output. For example:

```cpp
cout.precision(8);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << '\n';
cout.precision(4);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << '\n'; // This
```

Produces:

```
1234.5679 1234.5679 123456
1235 1235 123456
```

The `width()` function specifies the minimum number of characters to be used for the next standard-library `<<` output operation of a numeric value, bool, C-style string, character, pointer, string, and bitset (§34.2.2). For example:

```cpp
cout.width(4);
cout << 12; // print 12 preceded by two spaces
```

The “padding” or “filler” character can be specified by the `fill()` function. For example:

```cpp
cout.width(4);
cout.fill('#');
cout << "ab"; // print ##ab
```

The default fill character is the space character, and the default field size is 0, meaning “as many characters as needed.” The field size can be reset to its default value like this:

```cpp
cout.width(0); // “as many characters as needed”
```

A call `width(n)` sets the minimum number of characters to `n`. If more characters are provided, they will all be printed. For example:

```cpp
cout.width(4);
cout << "abcdef"; // print abcdef
```

It does not truncate the output to `abcd`. It is usually better to get the right output looking ugly than to get the wrong output looking just fine.

A `width(n)` call affects only the immediately following `<<` output operation. For example:

```cpp
cout.width(4);
cout.fill('*');
cout << 12 << ':' << 13; // print **12:13
```

This produces `**12:13`, rather than `**12****:***13`.

If the explicit control of formatting options through many separate operations becomes tedious, we can combine them using a user-defined manipulator (§38.4.5.3).

An `ios_base` also allows the programmer to set an iostream’s locale (Chapter 39):

**ios_base locale Operations (§iso.27.5.3.3)**

| Operation | Description |
| :--- | :--- |
| loc2=ios.imbu(loc) | Set ios’s locale to loc; loc2 is the old value of the locale |
| loc=ios.getloc() | loc is ios’s locale |

### 38.4.5.2 Standard Manipulators

The standard library provides manipulators corresponding to the various format states and state changes. The standard manipulators are defined in `<ios>`, `<istream>`, `<ostream>`, and `<iomanip>` (for manipulators that take arguments):

**I/O Manipulators from `<ios>` (§iso.27.5.6, §iso.27.7.4)**

| Manipulator | Description |
| :--- | :--- |
| s<<boolalpha | Use symbolic representation of true and false (input and output) |
| s<<noboolalpha | s.unsetf(ios_base::boolalpha) |
| s<<showbase | On output prefix octal numbers by 0 and hexadecimal numbers by 0x |
| s<<noshowbase | s.unsetf(ios_base::showbase) |
| s<<showpoint | Always show decimal point |
| s<<noshowpoint | s.unsetf(ios_base::showpoint) |
| s<<showpos | Show + for positive numbers |
| s<<noshowpos | s.unsetf(ios_base::showpos) |
| s<<uppercase | Use uppercase in numeric output, e.g., 1.2E10 and 0X1A2 |
| s<<nouppercase | Use lowercase in numeric output, e.g., 1.2e10 and 0x1a2 |
| s<<unitbuf | Flush after each output operation |
| s<<nounitbuf | Do not flush after each output operation |
| s<<internal | Pad where marked in formatting pattern |
| s<<left | Pad after value |
| s<<right | Pad before value |
| s<<dec | (Continues on next page, likely followed by other base manipulators) |

