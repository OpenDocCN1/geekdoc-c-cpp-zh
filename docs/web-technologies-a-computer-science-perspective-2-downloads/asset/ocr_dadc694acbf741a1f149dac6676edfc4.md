As you're probably aware, lexicographic comparisons of String objects in Java cannot be performed with relational or equality operators, but instead are normally performed with calls to methods such as equals() and compareTo(). For example, if str1 and str2 are two Java String objects, then to compare strings lexicographically we would normally use code such as

```
if (str1.equals(str2)) { ... }
```

On the other hand, if str3 and str4 are JavaScript variables containing String values, JavaScript's automatic type conversion feature allows us to instead write

```
if (str3 == str4) { ... }
```

The type conversion rules for the == and != operators generally follow the pattern we have seen earlier: if the operands are not both of type String, then both are typically converted to Number for comparison purposes. However, there are several exceptions. First, the value of the Undefined type (the type of a declared variable that has not been assigned a value) is considered equal to null, the one value of the Null type. Also, if one of the operands is an Object value and this object is an instance of the Date built-in object (described in Section 4.12.3), then the Object is converted to String instead of Number. Finally, if one of the operands is an Object value representing a host object rather than a native object, then the type conversion of the object is implementation dependent.

To allow for (in)equality comparisons without type conversion, JavaScript provides the two strict operators. The strict equality (===) operator evaluates to true only if both operands are of the same type (without conversion) and have exactly the same value. The strict inequality (!==) operator is of course just the logical NOT of strict equality. For values of type Object, the values are “the same” only if both operands are references to exactly the same object. If you’re not quite sure what an object reference is, this concept is covered in detail in Section 4.10.4. For now, it’s enough to know that this is how Java defines its == operator when applied to two Java objects (and in fact the JavaScript == operator also behaves this way when applied to two Object values).

Certain other operators perform natural automatic conversions. For example, each of the unary + and – operators converts its operand to Number (this is in fact all that the unary + operation does). Likewise, the logical AND, logical OR, and logical negation (!) operators will all convert their operands to Boolean as needed. (Technically, the logical AND and OR operators behave somewhat differently than this. But you can only use them in the normal way—within the condition expression of statements such as an if or while statement—then they will effectively behave as just described.)

# 4.7.3 Bit Operators

A JavaScript programmer cannot access the internal bit representation of a Number value. However, JavaScript does supply the same bit-level operators found in Java: bitwise ones complement (~); the bitwise AND, XOR, and OR operators; and the shift operators (Table 4.6). The JavaScript operators first convert their operands to 32-bit twos-complement integers by converting them to Number (Table 4.4) if needed, then truncating decimal values