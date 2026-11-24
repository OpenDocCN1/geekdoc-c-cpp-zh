positive number and noticed that modulus was still 16. Note that the sign bit was also flipped and added by 1. Hence, the range of signed four-digit binary integers is -2^4 to 2^4-1. Similarly, we can figure out the range of signed n-digit binary integers.

Think and discuss: Does [1010] represent -6 or +10 in a signed four-digit binary integer system? Discussion: The range of such a system is -23 to 23-1, namely -8 to +7, which doesn't include +10. Hence, [1010]2 represents -6.

# 3.2.2 Basic data types in C

Data types indicate the size of the space that data need. We can figure out the domain and operations allowed of data by examining data type. There are three basic types: integer, real numbers, and characters as shown in Figure 3.24.

Unsigned integers have no sign bit, so they only represent positive integers. Real numbers are represented in a different way, which will be covered in remaining later.

Each data type is of a certain size and has its own domain. It is worth noting that the size of long in C is always defined as word length of the machine, where word length is the maximum number of bits of binary data a computer can process in an integer operation. PC nowadays usually uses 32 bits for integers.

Int, float, and char are the most frequently used basic types. Although the size of types varies in different computers, there are still some patterns and rules, which are given below.

+   Rules of data types
+   (1) The minimum length of a storage unit is 8 bits, which can be used for one character. One byte is equal to 8 bits. Lengths of other storage units are multiples of 8 bits.
+   (2) The storage unit of pointer records the “number of a storage unit”, which is an integer, thus it has the same length as integers.
+   (3) Floating-point numbers are usually 2 N times (N is an integer) the length of integers as shown in Figure 3.25.
+   (4) There are two types of storage rules: integers, characters, and pointers follow integer rules, whereas floating-point numbers have their own rules.

Think and discuss: How do we test the size of types? We mentioned that the size of types might vary in different systems. How do we know the size of a type in the system we are using? Discussion: C provides the sizeof operator for testing type sizes. sizeof is an operator in C / C++, which returns number of bytes an object or a type takes up in memory.