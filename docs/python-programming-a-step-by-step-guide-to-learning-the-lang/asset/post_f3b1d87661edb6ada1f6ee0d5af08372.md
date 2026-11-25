
```
p1 = Point(1, 2)
p2 = Point(3, 4)
p3 = p1 - p2
print(p3.x, p3.y)
```

In this example, the `__sub__` method is used to subtract two Point objects. The `-` operator is applied to two Point instances, p1 and p2, and the result is a third Point instance, p3, that represents the difference of the two.

## 12.3 Overloading Bitwise Operators

In Python, you can overload the bitwise operators such as `&`, `|`, `^`, `~`, `<<`, and `>>` by defining special methods in your class. The special methods for bitwise operations are `__and__`, `__or__`, `__xor__`, `__invert__`, `__lshift__`, and `__rshift__`, respectively.

### Code 12.3 Overloading Bitwise operator in Python

```
class BitwiseOps:
    def __init__(self, value):
        self.value = value
    def __and__(self, other):
        return self.value & other.value
    def __or__(self, other):
        return self.value | other.value
    def __xor__(self, other):
        return self.value ^ other.value
    def __invert__(self):
        return ~self.value
    def __lshift__(self, shift):
        return self.value << shift
    def __rshift__(self, shift):
        return self.value >> shift
```

```
b1 = BitwiseOps(5)
b2 = BitwiseOps(3)
print(b1 & b2)
print(b1 | b2)
print(b1 ^ b2)
print(~b1)
print(b1 << 2)
print(b1 >> 1)
```

In this example, the BitwiseOps class overloads the bitwise operators. Instances of the BitwiseOps class are created and the bitwise operations are applied to those instances. The results of the operations are printed.

## 12.4 Overloading Relational Operators

In Python, you can overload relational operators such as `<`, `>`, `<=`, `>=` and `==` using special methods called `__lt__`, `__gt__`, `__le__`, `__ge__` and `__eq__` respectively.

These methods allow you to define custom comparison behavior for your classes, allowing you to compare objects based on specific attributes or conditions.

To overload a relational operator, you simply need to define the corresponding special method in your class and implement the desired comparison behavior.

### Code 12.4 Illustration of overloading '<' operator in Python

```
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def __lt__(self, other):
        return self.area() < other.area()
```

```
# Create two rectangles
rect1 = Rectangle(4, 5)
rect2 = Rectangle(3, 6)
# Compare the rectangles using the '<' operator
if rect1 < rect2:
    print("Rectangle 1 has a smaller area than Rectangle 2")
else:
    print("Rectangle 1 has a larger area than Rectangle 2")
```

In this program, we define a class Rectangle with attributes width and height, and methods area and `__lt__`. The area method calculates the area of the rectangle by multiplying the width and height. The `__lt__` method overloads the `<` operator and compares the areas of two rectangles.

We then create two instances of the Rectangle class and use the `<` operator to compare them. The output of the program will depend on the dimensions of the rectangles we create. If rect1 has a smaller area than rect2, the program will print "Rectangle 1 has a smaller area than Rectangle 2", otherwise it will print "Rectangle 1 has a larger area than Rectangle 2".

## 12.5 Summary

In Python, we can customize the behavior of operators for our own classes by overloading them with special methods. We can overload various operators such as the addition and subtraction operators, bitwise operators, and relational operators. To overload the addition operator `+`, we use the special method `__add__`, and for the subtraction operator `-`, we use the `__sub__` method. For the bitwise operators `&`, `|`, `^`, and `~`, we can overload them with the `__and__`, `__or__`, `__xor__`, and `__invert__` methods respectively. We can also overload the relational operators such as `<`, `>`, `<=`, `>=`, and `==` by defining the `__lt__`, `__gt__`, `__le__`, `__ge__`, and `__eq__` methods respectively. By overloading operators, we can define custom behavior for our classes that can simplify the code and make it more intuitive to use.

## Review Questions

- 1. What is operator overloading in Python?
- 2. How can we overload the addition operator `+` in Python?
- 3. What is the special method used to overload the subtraction operator `-` in Python?
- 4. How can we overload the bitwise operator `&` in Python?
- 5. What is the special method used to overload the relational operator `<` in Python?
- 6. Can we overload multiple operators in a single class in Python?
- 7. What is the benefit of overloading operators in Python?
- 8. How can we define custom behavior for our classes using operator overloading in Python?
- 9. What is the difference between the `__add__` and `__radd__` methods in Python?
- 10. Can we overload operators for built-in classes in Python?
- 11. Which special method is used to overload the addition operator `+` in Python?
  - (a) `__add__`
  - (b) `__sub__`
  - (c) `__and__`
  - (d) `__or__`
- 12. Which operator can we overload using the `__eq__` method in Python?
  - (a) +
  - (b) –
  - (c) &
  - (d) ==

## Appendix-1

### List of Python Standard Modules

| Module Name | Description |
| :--- | :--- |
| array | Efficient arrays of numeric values |
| atexit | Register functions to be called when a program closes |
| audioop | Manipulate raw audio data |
| base64 | Encode and decode binary data using Base64 representation |
| bdb | Debugger framework |
| binascii | Convert between binary and ASCII representations |
| bisect | Binary search and insertion into sorted lists |
| builtins | Built-in functions, exceptions, and attributes |
| cmath | Complex math functions |
| collections | Container datatypes |
| contextlib | Utilities for with-statement contexts |
| copy | Shallow and deep copy operations |
| csv | CSV file reading and writing |
| datetime | Basic date and time types |
| difflib | Helpers for computing deltas |
| dis | Disassembler for Python bytecode |
| email | Package for handling email messages |
| encodings | Encodings and Unicode handling |
| enum | Enumeration types |
| fileinput | Iterate over lines from multiple input sources |
| fnmatch | Unix-style filename pattern matching |
| fractions | Rational numbers |
| functools | Higher-order functions and operations on callable objects |
| gc | Garbage collector for Python |
| getpass | Portable password input |
| glob | Unix-style pathname pattern expansion |
| gzip | Support for gzip files |
| hashlib | Secure hash and message digest algorithms |
| heapq | Heap queue algorithm |
| html | Package for working with HTML |
| http | HTTP client and server |
| imaplib | IMAP email protocol client |
| imghdr | Determine the type of an image |
| importlib | Package for programmatically importing modules |
| inspect | Inspect live objects |
| io | Core tools for working with streams |
| ipaddress | IPv4/IPv6 manipulation library |
| itertools | Functions creating iterators for efficient looping |
| json | JSON encoder and decoder |
| logging | Flexible event logging system |
| lzma | Support for LZMA compression |
| math | Mathematical functions |
| mimetypes | Map filenames to MIME types |
| mmap | Memory-mapped file support |
| multiprocessing | Process-based parallelism |
| netrc | Read and write netrc files |
| nntplib | NNTP protocol client |
| numbers | Numeric abstract base classes |
| os | Miscellaneous operating system interfaces |
| pathlib | Object-oriented filesystem paths |
| pdb | Python debugger |
| pickle | Python object serialization |
| pkgutil | Package utilities |
| platform | Access to underlying platform's identifying data |
| plistlib | Generate and parse Mac OS X property lists |
| poplib | POP3 protocol client |
| pprint | Pretty-print data structures |
| profile | Performance analysis of Python programs |
| pstats | Statistics for Python programs |
