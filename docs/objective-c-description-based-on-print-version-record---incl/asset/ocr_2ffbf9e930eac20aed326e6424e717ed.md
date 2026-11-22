# # Working with Data Types

Objective-C comes with some built-in data types that you can use to create variables. For example, you’ll already see the int type, which you can use to create integer variables.

The int type is called a primitive in Objective-C, because it’s built in to the language and it’s a simple type. Table 1.2 shows the primitive types in Objective-C.

In this task, we’ll create a program named datatype.m that has four variables: a character, an integer, a long, and a float variable:

```
```
char c = 'a';
int i = 4;
long l = 123454321;
float f = 3.1415926;
```
```

The code will display the values of them all:

```
```
The character is 'a'.
The integer is 4.
The long is 123454321.
The float is 3.141593.
```
```

| Type | Description | Size |
|---|---|---|
| char | A character of the local character set | 1 byte (8 bits) |
| double float | Double precision | 8 bytes |
| float | Floating-point number (for example, 3.1415926) | 4 bytes (32 bits) |
| int | An integer (whole numbers; for example, -100, 100, 34) | 4 bytes (32 bits) |
| long | A double short | 4 bytes |
| long long | A double long | 8 bytes |
| short | A short integer | 2 bytes |