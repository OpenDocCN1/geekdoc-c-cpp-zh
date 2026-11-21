```
- "bibity" ^ "bobity" ^ "boo";
val it = "bibitybobityboo" : string
```

Then there are the ordering comparison operators: less than (<), greater than (>), less than or equal to (<=), and greater than or equal to (>=). They can be applied to pairs of strings, characters, integers, or real numbers.

```
- 2 < 3;
val it = true : bool
- 1.0 <= 1.0;
val it = true : bool
- #"a" >= #"a";
val it = true : bool
- "abc" >= "abd";
val it = false : bool
```

Applied to strings, the comparisons test alphabetical order. Since "abc" would come before "abd" in the dictionary, the expression "abc" >= "abd" is false.

The two more fundamental comparison operators are the equality test (=) and the inequality test (<>). Some, but not all, of ML's types can be tested for equality or inequality using those operators; these are called the equality types. All the types we have seen so far are equality types except the real numbers. Real numbers cannot be tested for equality in ML. The reason is that most real arithmetic in computers is rounded to the limited precision of the computer hardware. Because of this rounding, two computations that should produce equal values mathematically often produce slightly different values on the computer. This means that it is usually a mistake (in any programming language) to compare two real numbers to see if they are exactly equal. This mistake is more difficult to make in ML, since ML does not allow you to compare real values for equality directly. (If you are really sure you want to, you can still accomplish it indirectly by combining a <= test with a >= test.)

For boolean values, ML has operators for logical or (orelse), logical and (andalso), and logical complement (not). For example:

```
- 1 < 2 orelse 3 > 4;
val it = true : bool
- 1 < 2 andalso not (3 < 4);
val it = false : bool
```

The orelse and andalso operators do not evaluate the second operand if the first one is enough to decide the result. If the first operand of an orelse is true, the whole result is true, so ML does not bother to evaluate the second operand. This is more than just an optimization. It is easy to write a program to test whether both