# Table 2-6 Integer Data Types, Sizes, and Ranges

| Data Type | Size | Range |
| :--- | :--- | :--- |
| short | 2 bytes | -32,768 to +32,767 |
| unsigned short | 2 bytes | 0 to 65,535 |
| int | 4 bytes | -2,147,483,648 to +2,147,483,647 |
| unsigned int | 4 bytes | 0 to 4,294,967,295 |
| long | 4 bytes | -2,147,483,648 to +2,147,483,647 |
| unsigned long | 4 bytes | 0 to 4,294,967,295 |

Here are some examples of integer variable definitions. Notice that an unsigned int variable can also be defined using only the word unsigned, as shown below.

```
short count;
unsigned int payday;
long speed;
unsigned long days; // These two definitions
unsigned long days; // are equivalent.
unsigned long seconds;
```

Notice also that in Table 2-6 the int and long data types have the same sizes and ranges, and the unsigned int data type has the same size and range as the unsigned long data type. This is not always true because the size of integers is dependent on the type of system you are using.

+   Here are the only guarantees:
+   * Short integers are at least as big as short integers.
+   * Long integers are at least as big as short integers.
+   * Unsigned short integers are the same size as short integers.
+   * Unsigned integers are the same size as integers.
+   * Unsigned long integers are the same size as long integers.

Later in this chapter you will learn to use the