| I/O Manipulators from <ios> (continued) (§iso.27.5.6, §iso.27.7.4) |
|---|
| s<<internal | Pad where marked in formatting pattern |
| s<<left | Pad after value |
| s<<right | Pad before value |
| s<<dec | Integer base is 10 |
| s<<hex | Integer base is 16 |
| s<<oct | Integer base is 8 |
| s<<fixed | Floating-point format dddd.ddd |
| s<<scientific | Scientific format d.ddddEdd |
| s<<hexfloat | Use base 16 for mantissa and exponent, using p to start an exponent, e.g., A.1BEp-C and a.bcdf |
| s<<defaultfloat | Use the default floating point format |
| s>>skipws | Skip whitespace |
| s>>noskipws | s.unsetf(ios_base::skipws) |

Each of these operations returns a reference to its first (stream) operand, s. For example:

```
cout << 1234 << ',' << hex << 1234 << ',' << oct << 1234 << '\n'; // print 1234,4d2,2322
```

We can explicitly set the output format for floating-point numbers:

```
contexpr double d = 123.456;
cout << d << ',' << '\n';
<< scientific << d << ',' << '\n';
<< hexfloat << d << ',' << '\n';
<< fixed << d << ',' << '\n';
<< defaultfloat << d << '\n';
```

This produces:

```
123.456; 1.234560e+002; 0x1.edd2f2p+6; 123.456000; 123.456
```

The floating-point format is “sticky”; that is, it persists for subsequent floating-point operations.

| I/O Manipulators from <ostream> (§iso.27.5.6, §iso.27.7.4) |
|---|
| os<<endl | Put '\n' and flush |
| os<<ends | Put '\0' |
| os<<flush | Flush stream |

An ostream is flushed when it is destroyed, when a tie(d)stream needs input (§38.4.4), and when the implementation finds it advantageous. Explicitly flushing a stream is very rarely necessary. Similarly, <<endl can be considered equivalent to <<'\n', but the latter is probably a bit faster. I find cout << "Hello, World\n"; easier to read and write than

```
cout << "Hello, World!" << endl;
```

If you have a genuine need for frequent flushing, consider cerr and unitbuf.