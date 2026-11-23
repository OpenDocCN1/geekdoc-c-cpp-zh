# # Input Manipulators

The built-in input manipulators, described in the list that follows, can be sent to an input stream to customize the way that data is read.

+   - **boolalpha** and **noboolalpha**: If `boolalpha` is used, the string `false` will be interpreted as the Boolean value `false`; anything else will be treated as the Boolean value `true`. If `noboolalpha` is set, zero will be interpreted as `false`, anything else as `true`. The default is `noboolalpha`.

+   - **hex**, **oct**, and **dec**: Reads numbers in hexadecimal, octal, and base 10, respectively.

+   - **skipws** and **noskipws**: Tells the stream to either skip white space when tokenizing, or to read in white space as its own token. The default is `skipws`.

+   - **ws**: A handy manipulator that simply skips over the current series of white space at the current position in the stream.

+   - **get_money**: A parameterized manipulator that reads a monetary value from a stream.

+   - **get_time**: A parameterized manipulator that reads a formatted time from a stream.

+   - **quoted**: A parameterized manipulator that reads a string enclosed with quotes and in which embedded quotes are escaped.

Input is locale aware. For example, the following code enables your system locale for `cin`. Locales are discussed in Chapter 19:

```
```cpp
cin.imbue(locale(""));
int i;
cin >> i;
```
```

If your system locale is U.S. English, you can enter `1,000` and it will be parsed as `1000`. If you would enter `1.000`, it will be parsed as `1`. On the other hand, if your system locale is Dutch Belgium, you can enter `1.000` to get the value of `1000`, but entering `1,000` will result in `1`. In both cases, you can also just enter `1000` without any digit separators to get the value `1000`.

# # Input and Output with Objects

You can use the `<<` operator to output a C++ `string` even though it is not a basic type. In C++, objects are able to prescribe how they are output or input. This is accomplished by overloading the `<<` and `>>` operators to understand a new type or class.

Why would you want to overload these operators? If you are familiar with the `printf()` function in C, you know that it is not flexible in this area. `printf()` knows about several types of data, but there really isn’t a way to give it additional knowledge. For example, consider the following simple class:

```
```cpp
class Muffin
{
    public:
    virtual ~Muffin() = default;

    string_view getDescription() const;
    void setDescription(string_view description);
};
```
```