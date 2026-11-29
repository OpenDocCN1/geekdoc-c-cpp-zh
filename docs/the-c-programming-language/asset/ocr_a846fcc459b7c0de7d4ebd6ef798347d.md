| I/O Manipulators from `cioS` (continued) ("so.27.5.6, "so.27.7.4) | |
|---|---|
| `s<<internal` | Pad where marked in formatting pattern |
| `s<<def` | Pad after value |
| `s<<right` | Pad before value |
| `s<<dec` | Integer base is 10 |
| `s<<hex` | Integer base is 16 |
| `s<<oct` | Integer base is 8 |
| `s<<fixed` | Floating-point format dddd.dd |
| `s<<scientific` | Scientific format d.ddddddd |
| `s<<hexfloat` | Use base 16 for mantissa and exponent, using p to start an exponent, e.g., A.1BEp-C and a.bcdef |
| `s<<defaultfloat` | Use the default floating point format |
| `s>>skipws` `s>>noskipws` | Skip whitespace `s.unsetf(io_base::skipws)` |

Each of these operations returns a reference to its first (stream) operand, s. For example:

```
cout << 1234 << ',' << hex << 1234 << ',' << oct << 1234 << '\n';     // print 1234, 4d2, 2322
```

We can explicitly set the output format for floating-point numbers:

```
constexpr double d = 123.456;
```

```
cout << d << ";" 
 << scientific << d << ";" 
 << hexfloat << d << ";" 
 << fixed << d << ";" 
 << defaultfloat << d << \n;"
```

This produces:

```
123.456; 1.234560e+002; 0x1.1edd2f2p+6; 123.456000; 123.456
```

The floating-point format is “sticky”; that is, it persists for subsequent floating-point operations.

| I/O Manipulators from `ostream` ("so.27.5.6, "so.27.7.4) | |
|---|---|
| `os<<endl` | Put '\n' and flush |
| `os<<ends` | Put '0' |
| `os<<flush` | Flush stream |

An ostream is flushed when it is destroyed, when a tied() istream needs input ("38.4.4), and when the implementation finds it advantageous. Explicitly flushing a stream is very rarely necessary. Similarly, `<<endl` can be considered equivalent to `<<'\n'`, but the latter is probably a bit faster. I find \"Hello, World!\n\" easier to read and write than

```
cout << "Hello, World!" << endl;
```

If you have a genuine need for frequent flushing, consider cerr and unitbuf.