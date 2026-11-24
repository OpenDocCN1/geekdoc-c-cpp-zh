Fields can also be used for floating-point numbers and strings. For example:

```
cout << 12345 << "|" << setw(4) << 12345 << "|"
<< setw(8) << 12345 << "|" << 12345 << "|\n";
cout << 1234.5 << "|" << setw(4) << 1234.5 << "|"
<< setw(8) << 1234.5 << "|" << 1234.5 << "|\n";
cout << "asdfg" << "|" << setw(4) << "asdfg" << "|"
<< setw(8) << "asdfg" << "|" << "asdfg" << "|\n";
```

This prints

```
12345|12345| 12345|12345|
1234.5|1234.5| 1234.5|1234.5|
asdfgasdfg| asdfgasdfg|
```

Note that the field width "doesn't stick." In all three cases, the first and the last values are printed in the default "as many characters as it takes" format. In other words, unless you set the field width immediately before an output operation, the notion of "field" is not used.

# TRY THIS

Make a simple table including the last name, first name, telephone number, and email address for yourself and at least five of your friends. Experiment with different field widths until you are satisfied that the table is well presented.

# 11.3 File opening and positioning

As seen from C++, a file is an abstraction of what the operating system provides. As described in §10.3, a file is simply a sequence of bytes numbered from 0 upward:

```
0: 1: 2:
[ ] [ ] [ ] ... [ ] [ ] [ ]
```

The question is how we access those bytes. Using iostreams, this is largely determined when we open a file and associate a stream with it. The properties of a stream determine what operations we can perform after opening the file, and their meaning. The simplest example of this is that if we open an istream for a file, we can read from the file, whereas if we open a file with an ostream, we can write to it.