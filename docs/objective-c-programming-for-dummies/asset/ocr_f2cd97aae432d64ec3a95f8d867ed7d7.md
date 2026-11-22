Variables are nothing more than convenient names that refer to a specific piece of data, such as a number, that is stored in memory.

To use a variable in Objective-C, you must first declare it by specifying which data type you want it to be and give it a name — called an identifier — and, optionally, an initial value. Here is an Objective-C statement (that is, a line of code) where the type of the variable is specified, along with a name and an initial value:

```
int anInteger = 42;
```

# Data types

When you ask some memory to store data, the compiler has to know what kind of data you want to store. The compiler needs to know that to determine how much memory you need and how that variable can be used (how to do math with it is one example). The kind of data you are requesting memory for is called a data type, and this concept will become important because not only can you use what are known as built-in types, which I explain in this section, but you can also create your own types, which I explain in Chapters 5 and 6.

While the minimum amount of memory that your computer can manage is 1 byte, the data types you will be working with will range from that 1 byte up to 8 bytes (or more for your own types or some of the types defined in the frameworks you will be using).

Table 4-1 shows the basic data types.

| Type | What it is | Example | Size, bytes |
|---|---|---|---|
| char | A character | N or g | 1 |
| int | An integer — a whole number | 42, -42, 1234 | 4 |
| float | Single-precision floating-point number | 1.99999 | 4 |
| double | Double-precision floating-point number | 1.9999999999 | 8 |

Figure 4-1 illustrates an example of the amount of memory allocated to a char and an int, respectively. Each numbered box represents one byte, with each number representing the unique position of that byte in memory.