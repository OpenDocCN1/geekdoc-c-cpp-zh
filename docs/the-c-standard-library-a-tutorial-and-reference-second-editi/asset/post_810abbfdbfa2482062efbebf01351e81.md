
| Manipulator | Effect | Page |
| :--- | :--- | :--- |
| endl | Writes a newline character and flushes the output | 776 |
| ends | Writes a (terminating) null character | 774 |
| flush | Flushes the output | 774 |
| ws | Reads and ignores whitespaces | 774 |
| skipws | Skips leading whitespaces with operator >> | 789 |
| noskipws | Does not skip leading whitespaces with operator >> | 789 |
| unitbuf | Flushes the output buffer after each write operation | 789 |
| nounitbuf | Does not flush the output buffer after each write operation | 789 |
| setiosflags (flags) | Sets flags as format flags | 780 |
| resetiosflags(m) | Clears all flags of the group identified by mask m | 780 |
| setw(val) | Sets the field width of the next input and output to val | 783 |
| setfill(c) | Defines c as the fill character | 783 |
| left | Left-adjusts values | 783 |
| right | Right-adjusts values | 783 |
| internal | Left-adjusts signs and right-adjusts values | 783 |
| boolalpha | Forces textual representation for Boolean values | 781 |
| noboolalpha | Forces numeric representation for Boolean values | 781 |
| showpos | Forces writing a positive sign on positive numbers | 784 |
| noshowpos | Forces not writing a positive sign on positive numbers | 784 |
| uppercase | Forces uppercase letters for numeric values | 784 |
| nouppercase | Forces lowercase letters for numeric values | 784 |
| oct | Reads and writes integral values octal | 785 |
| dec | Reads and writes integral values decimal | 785 |
| hex | Reads and writes integral values hexadecimal | 785 |
| showbase | Indicates numeric base of numeric values | 786 |
| noshowbase | Does not indicate numeric base of numeric values | 786 |
| showpoint | Always writes a decimal point for floating-point values | 788 |
| noshowpoint | Does not require a decimal point for floating-point values | 788 |
| setprecision(val) | Sets val as the new value for the precision of floating-point values | 788 |
| fixed | Uses decimal notation for floating-point values | 788 |
| scientific | Uses scientific notation for floating-point values | 788 |
| hexfloat | Uses hexadecimal scientific notation for floating-point values | 788 |
| defaultfloat | Uses normal floating-point notation | 788 |
| put_time(val, fmt) | Writes a date/time value according to the format fmt | 890 |
| get_time(val, fmt) | Reads a date/time value according to the format fmt | 890 |
| put_money(val) | Writes a monetary value using the local currency symbol | 882 |
| put_money(val, intl) | Writes a monetary value using the currency symbol according to intl | 882 |
| get_money(val) | Reads a monetary value using the local currency symbol | 882 |
| get_money(val, intl) | Reads a monetary value using the currency symbol according to intl | 882 |

## 15.6.2 How Manipulators Work

Manipulators are implemented using a very simple trick that not only enables the convenient manipulation of streams but also demonstrates the power provided by function overloading. Manipulators are nothing more than functions passed to the I/O operators as arguments. The functions are then called by the operator. For example, the output operator for class `ostream` is basically overloaded like this:

```
ostream& ostream::operator << ( ostream& (*op) (ostream&) )
{
    // call the function passed as parameter with this stream as the argument
    return (*op)(*this);
}
```

The argument op is a pointer to a function that takes ostream as an argument and returns ostream (it is assumed that the ostream given as the argument is returned). If the second operand of operator << is such a function, this function is called with the first operand of operator << as the argument.

This may sound very complicated, but it is relatively simple. An example should make it clearer. The manipulator — that is, the function — endl() for ostream is implemented basically like this:

```
std::ostream& std::endl ( std::ostream& strm )
{
    // write newline
    strm.put('\n');

    // flush the output buffer
    strm.flush();

    // return strm to allow chaining
    return strm;
}
```

You can use this manipulator in an expression such as the following:

```
std::cout << std::endl;
```

Here, operator << is called for stream cout with the endl() function as the second operand. The implementation of operator << transforms this call into a call of the passed function with the stream as the argument:

```
std::endl (std::cout)
```

The same effect as "writing" the manipulator can also be achieved by calling this expression directly. An advantage to using the function notation is that it is not necessary to provide the namespace for the manipulator:

```
endl (std::cout);
```

The reason is that, according to ADL (argument-dependent lookup, also known as Koenig lookup), functions are looked up in the namespaces where their arguments are defined if they are not found otherwise.

Because the stream classes are class templates parametrized with the character type, the real implementation of `endl()` looks like this:

```cpp
template <typename charT, typename traits>
std::basic_ostream<charT,traits>&
std::endl (std::basic_ostream<charT,traits>& strm)
{
  strm.put(strm.widen('\n'));
  strm.flush();
  return strm;
}
```

The member function `widen()` is used to convert the newline character into the character set currently used by the stream. See Section 15.8, page 790, for more details.

How the manipulators with arguments work exactly is implementation dependent, and there is no standard way to implement user-defined manipulators with arguments (see the next section for an example).

## 15.6.3 User-Defined Manipulators

To define your own manipulator, you simply need to write a function such as `endl()`. For example, the following function defines a manipulator that ignores all characters until end-of-line:

```cpp
// io/ignore1.hpp
#include <istream>
#include <limits>

template <typename charT, typename traits>
inline
std::basic_istream<charT,traits>&
ignoreline (std::basic_istream<charT,traits>& strm)
{
  // skip until end-of-line
  strm.ignore(std::numeric_limits<std::streamsize>::max(),
              strm.widen('\n'));

  // return stream for concatenation
  return strm;
}
```

The manipulator simply delegates the work to the function `ignore()`, which in this case discards all characters until end-of-line (`ignore()` was introduced in Section 15.5.1, page 770).

The application of the manipulator is very simple:

```
// ignore the rest of the line
std::cin >> ignore;
```

Applying this manipulator multiple times enables you to ignore multiple lines:

```
// ignore two lines
std::cin >> ignoreLine >> ignoreLine;
```

This works because a call to the function ignore(max, c) ignores all characters until the c is found in the input stream, or max characters are read or the end of the stream was reached. However, this character is discarded, too, before the function returns.

As written, there are multiple ways to define your own manipulator taking arguments. For example, the following code ignores n lines:

```cpp
// io/ignore2.hpp
#include <istream>
#include <limits>

class ignoreLine
{
private:
    int num;
public:
    explicit ignoreLine (int n=1) : num(n) {
    }

template <typename charT, typename traits>
friend std::basic_istream<charT,traits>&
operator>> (std::basic_istream<charT,traits>& strm,
            const ignoreLine& ign)
{
    // skip until end-of-line num times
    for (int i=0; i<ign.num; ++i) {
        strm.ignore(std::numeric_limits<std::streamsize>::max(),
                    strm.widen('\n'));
    }

    // return stream for concatenation
    return strm;
}
};
```

Here, the manipulator ignoreLine is a class, which takes the argument to get initialized, and the input operator is overloaded for objects of this class.

## 15.7 Formatting

Two concepts influence the definition of I/O formats: Most obviously, there are format flags that define, for example, numeric precision, the fill character, or the numeric base. Apart from this, there exists the possibility of adjusting formats to meet special national conventions. This section introduces the format flags. Section 15.8, page 790, and Chapter 16 describe the aspects of internationalized formatting.

### 15.7.1 Format Flags

The classes ios_base and basic_ios<> have several members that are used for the definition of various I/O formats. For example, some members store the minimum field width or the precision of floating-point numbers or the fill character. A member of type ios::fmtflags stores configuration format defining, for example, whether positive numbers should be preceded by a positive sign or whether Boolean values should be printed numerically or as words.

Some of the format flags form groups. For example, the flags for octal, decimal, and hexadecimal formats of integer numbers form a group. Special masks are defined to make dealing with such groups easier.

| Member Function | Meaning |
| :--- | :--- |
| setf(flags) | Sets flags as additional flags and returns the previous state of all flags |
| setf(flags, grp) | Sets flags as the new flags of the group identified by grp and returns the previous state of all flags |
| unsetf(flags) | Clears flags |
| flags() | Returns all set format flags |
| flags(flags) | Sets flags as the new flags and returns the previous state of all flags |
| copyfmt(stream) | Copies all format definitions from stream |

Several member functions can be used to handle all the format definitions of a stream (see Table 15.10). The functions setf() and unsetf() set or clear, respectively, one or more flags. You can manipulate multiple flags at once by combining them, using the “binary or” operator; that is, operator |. The function flags() can take a mask as the second argument to change all flags in a group before setting the flags of the first argument, which are also limited to a group. This does not happen with the version of setf() that takes only one argument. For example:

```
// set flags showpos and uppercase
std::cout.setf (std::ios::showpos | std::ios::uppercase);

// set only the flag hex in the group basefield
std::cout.setf (std::ios::hex, std::ios::basefield);

// clear the flag uppercase
std::cout.unsetf (std::ios::uppercase);
```
