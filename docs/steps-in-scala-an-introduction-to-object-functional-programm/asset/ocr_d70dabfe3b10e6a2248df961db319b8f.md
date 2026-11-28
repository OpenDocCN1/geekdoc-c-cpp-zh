By default Scala assumes that an integer literal, that is, a sequence of digits possibly prefixed by a plus or minus sign, is of type Int:

```
scala> var x=3
x: Int = 3
```

An integer literal that is suffixed by an L or an l is assumed to be of type Long:

```
scala> var x=3l
x: Long = 3
```

Mixing an Int with a Long results in a Long:

```
scala> var y=x+1
y: Long = 5
```

In general, numbers can be written as decimal, octal or hexadecimal numerals. Octal numerals must be prefixed by the digit zero:

```
scala> 0755
res0: Int = 493
```

Hexadecimal numbers must be prefixed by 0x or 0X, that is, the digit zero and either the letter x or the letter X:

```
scala> 0x2009
res1: Int = 8201
```

Obviously, if one suffixes an octal or a hexadecimal numeral with an L or an l, then it is assumed to be of type Long:

```
scala> 0755l
res2: Long = 493
```

```
scala> 0x2009L
res3: Long = 8201
```

Under certain circumstances, every integer number is automatically transformed to its floating point equivalent:

```
scala> var x = 1
x: Float = 1.0
```

A floating point number consists of an integral part and an optional decimal point (represented by a period character) that may be followed by an optional fractional part, an optional exponent and an optional type suffix. The exponent starts with either the letter E or the letter e and is followed by a signed integer, that is, an