

An ostream converts typed objects to a stream of characters (bytes):

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1202_0.png)

An istream converts a stream of characters (bytes) to typed objects:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1202_1.png)

An iostream is a stream that can act as both an istream and an ostream. The buffers in the diagrams are “stream buffers” (streambufs). Look them up in an expert-level textbook if you ever need to define a mapping from an iostream to a new kind of device, file, or memory.

There are three standard streams:

| Standard I/O streams | |
|---|---|
| cout | the standard character output (often by default a screen) |
| cin | the standard character input (often by default a keyboard) |
| cerr | the standard character error output (unbuffered) |

## B.7.1 I/O streams hierarchy

An istream can be connected to an input device (e.g., a keyboard), a file, or a string. Similarly, an ostream can be connected to an output device (e.g., a text window), a file, or a string. The I/O stream facilities are organized in a class hierarchy:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1203_0.png)

A stream can be opened either by a constructor or by an open() call:

| Stream types | |
|---|---|
| stringstream(m) | Make an empty string stream with mode m. |
| stringstream(s,m) | Make a string stream containing string s with mode m. |
| fstream() | Make a file stream for later opening. |
| fstream(s,m) | Open a file called s with mode m and make a file stream to refer to it. |
| fs.open(s,m) | Open a file called s with mode m and have fs refer to it. |
| fs.is_open() | Is fs open? |

For file streams, the file name is a C-style string. You can open a file in one of several modes:

| Stream modes | |
|---|---|
| ios_base::app | append (i.e., add to the end of the file) |
| ios_base::ate | “at end” (open and seek to the end) |
| ios_base::binary | binary mode — beware of system-specific behavior |
| ios_base::in | for reading |
| ios_base::out | for writing |
| ios_base::trunc | truncate the file to 0 length |

In each case, the exact effect of opening a file may depend on the operating system, and if an operating system cannot honor a request to open a file in a certain way, the result will be a stream that is not in the good() state.

An example:

```
void my_code(ostream& os); // my code can use any ostream
ostrstream os; // o for "output"
ofstream of("my_file");
if (!of) error("couldn't open 'my_file' for writing");
my_code(os); // use a string
my_code(of); // use a file
```

See §11.3.

## B.7.2 Error handling

An iostream can be in one of four states:

| Stream states | |
|---|---|
| good() | The operations succeeded. |
| eof() | We hit end of input ("end of file"). |
| fail() | Something unexpected happened (e.g., we looked for a digit and found 'x'). |
| bad() | Something unexpected and serious happened (e.g., a disk read error). |

By using s.exceptions(), a programmer can request an iostream to throw an exception if it turns from good() into another state (see §10.6).

Any operation attempted on a stream that is not in the good() state has no effect; it is a “no op”.

An iostream can be used as a condition. In that case, the condition is true (succeeds) if the state of the iostream is good(). That is the basis for the common idiom for reading a stream of values:

```
for (X buf; cin>>buf; ) { // buf is an “input buffer” for holding one value of type X
// ... do something with buf ...
}
// we get here when >> couldn't read another X from cin
```

## B.7.3 Input operations

Input operations are found in <istream> except for the ones reading into a string: those are found in <string>:

| Formatted input | |
|---|---|
| in >> x | Read from into x according to x's type. |
| getline(in,s) | Read a line from in into the string s. |

Unless otherwise stated, an istream operation returns a reference to its istream, so that we can “chain” operations, for example, cin >> x >> y;.

| Unformatted input | |
|---|---|
| x=in.get() | Read one character from in and return its integer value. |
| in.get(c) | Read a character from in into c. |
| in.get(p,n) | Read at most n characters from in into the array starting at p. |
| in.get(p,n,t) | Read at most n characters from in into the array starting at p; consider t a terminator. |
| in.getline(p,n) | Read at most n characters from in into the array starting at p; remove the terminator from in. |
| in.getline(p,n,t) | Read at most n characters from in into the array starting at p; consider t a terminator; remove the terminator from in. |
| in.read(p,n) | Read at most n characters from in into the array starting at p. |
| x=in.gcount() | x is the number of characters read by the most recent unformatted input operation on in. |
| in.unget() | Back up the stream so that the next character read is the same as the previous read. |
| in.putback(x) | Put x “back” into the stream so that it will be the next character read. |

The get() and getline() functions place a \0 at the end of the characters (if any) written to p[0] ... getline() removes the terminator (t) from the input, if found, whereas get() does not. A read(p,n) does not write a \0 to the array after the characters read. Obviously, the formatted input operators are simpler to use and less error-prone than the unformatted ones.

## B.7.4 Output operations

Output operations are found in <ostream> except for the ones writing out a string; those are found in <string>:

| Output operations | |
|---|---|
| out << x | Write x to out according to x's type. |
| out.put(c) | Write the character c to out. |
| out.write(p,n) | Write the characters p[0], p[n-1] to out. |

Unless otherwise stated, an ostream operation returns a reference to its ostream, so that we can "chain" operations, for example, cout << x << y;

## B.7.5 Formatting

The format of stream I/O is controlled by a combination of object type, stream state, locale information (see <locale>), and explicit operations. Chapters 10 and 11 explain much of this. Here, we just list the standard manipulators (operations modifying the state of a stream) because they provide the most straightforward way of modifying formatting.

Locales are beyond the scope of this book.

## B.7.6 Standard manipulators

The standard library provides manipulators corresponding to the various format states and state changes. The standard manipulators are defined in <ios>, <iostream>, <ostream>, <sstream>, and <iomanip> (for manipulators that take arguments):

| Manipulator | Description |
|---|---|
| s<<boolalpha | Use symbolic representation of true and false (input and output). |
| s<<noboolalpha | s.unsetf(ios_base::boolalpha). |
| s<<showbase | On output prefix oct by 0 and hex by 0x. |
| s<<noshowbase | s.unsetf(ios_base::showbase). |
| s<<showpoint | Always show the decimal point. |
| s<<noshowpoint | s.unsetf(ios_base::showpoint). |
| s<<showpos | Show + for positive numbers. |
| s<<noshowpos | s.unsetf(ios_base::showpos). |
| s>>skipws | Skip whitespace. |
| s>>noskipws | s.unsetf(ios_base::skipws). |
| s<<uppercase | Use upper case in numeric output, e.g., 1.2E10 and 0X1A2 rather than 1.2e10 and 0x1a2. |
| s<<nouppercase | x and e rather than X and E. |
| s<<internal | Pad where marked in the formatting pattern. |
| s<<left | Pad after the value. |
| s<<right | Pad before the value. |
| s<<dec | Integer base is 10. |
| s<<hex | Integer base is 16. |
| s<<oct | Integer base is 8. |
| s<<fixed | Floating-point format dddd.dd. |
| s<<scientific | Scientific format d.ddddEdd. |
| s<<defaultfloat | Whatever format gives the most precise floating-point output. |
| s<<endl | Put '\n' and flush. |
| s<<ends | Put '\0'. |
| s<<flush | Flush the stream. |
| s>>ws | Eat whitespace. |
| s<<resetiosflags(f) | Clear flags f. |
| s<<setiosflags(f) | Set flags f. |
| s<<setbase(b) | Output integers in base b. |
| s<<setfill(c) | Make c the fill character. |
| s<<setprecision(n) | Precision is n digits. |
| s<<setw(n) | Next field width is n characters. |

Each of these operations returns a reference to its first (stream) operand, s. For example:

```
cout << 1234 << 'l' << hex << 1234 << 'l' << oct << 1234 << endl;
```

produces

1234,4d2,2322

