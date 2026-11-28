are stored as groups of characters. When you write a program you must determine what types of information it will be likely to encounter.

If you are writing a program to calculate the number of miles to a distant star, you'll need variables that can hold very large numbers. If you are designing software to record microscopic dimensions, you'll need to store very small and precise numbers. Additionally, if you are writing a program that must perform thousands of intensive calculations, you'll want data stored in variables that can be processed quickly. The data type of a variable determines all of these factors.

Although C++ offers many data types, in the very broadest sense there are only two: numeric and character. Numeric data types are broken into two additional categories: integer and floating-point, as shown in Figure 2-3.

# Figure 2-3 Basic C++ Data Types

![](bbox=[0.375, 0.352, 0.615, 0.442])

Integers are whole numbers like –2, 19, and 24. Floating-point numbers have a decimal point like –2.35, 19.0, and 0.024. Additionally, the integer and floating-point data types are broken into even more classifications.

Your primary considerations for selecting the best data type for a numeric variable are the following:

+   - whether the variable needs to hold integers or floating-point values,
+   - the largest and smallest numbers that the variable needs to be able to store,
+   - whether the variable needs to hold signed (both positive and negative) or only unsigned (just zero and positive) numbers, and
+   - the number of decimal places of precision needed for values stored in the variable.

Let's begin by looking at integer data types. C++ has six different data types for storing integers. On most computers each of these has either two or four bytes of memory. The number of bytes a data type can hold is called its size. Typically, the larger the size a data type is, the greater the range of values it can hold.

Recall from Chapter 1 that a byte is made up of 8 bits. So a data type that stores data in two bytes of memory can hold 16 bits of information. This means it can store 2^16 bit patterns, which is 65,536 different combinations of zeros and ones. A data type that uses 4 bytes of memory has 32 bits, so it can hold 2^32 different bit patterns, which is 4,294,967,296 different combinations. What these different combinations are used for depends on the data type. For example, the unsigned short data type, which is for storing non-negative integers such as ages or weights, uses its 16 bits to represent the values 0 through +65,535. The short data type, on the other hand, stores both positive and negative numbers, so it uses its 16 bits to represent the values from –32,768 to +32,767. Figure 2-4 shows how numbers are stored in an unsigned short variable.