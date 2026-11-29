|  |  |  |
|---|---|---|
| bool | 1 byte | true or false |
| char | 1 byte | −128 to 127 |
| short int (short) | 2 bytes | −32,768 to 32,767 |
| int | 4 bytes | −2,147,483,648 to 2,147,483,647 |
| long int (long) | 4 bytes | −2,147,483,648 to 2,147,483,647 |
| float | 4 bytes | See “Floating-point Types” below |
| double | 8 bytes | See “Floating-point Types” below |
| long double | 8 bytes¹ | See “Floating-point Types” below |

Table 9.1: Common data types and their ranges of values

| Type | Size | Range of Values |
|---|---|---|
| long long int (long long) | 8 bytes | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

Table 9.2: C++11’s long long int data type

# ## 9.1 Floating-point types

Floating-point types are used to represent numbers that are not whole integers. For example:

```
```
float f = 3.35;
```
```

Variables of type `float` and of type `double` store these numbers in similar components as scientific notation, so the above value could be represented as 335 × 10^−2. The first part, 335, (sometimes called the *coefficient* or *significand*) is stored separately from the second part, −2, (called the *exponent*). The types can represent

¹A `long double` might be stored as an 80-bit extended precision type, but this is dependent on the compiler. Variables of this type will be at least as large as a `double`.