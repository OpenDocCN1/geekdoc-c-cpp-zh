| Precedence (highest at the top) |
|---|
| other special characters |
| * / % |
| + - |
| : |
| = ! |
| < > |
| & |
| ^ |
| | |
| all letters |
| assignment operators |

TABLE 16.1: This table shows the precedence rules for operators in Scala. The precedence is based on the first character of the operator.

are also completely valid. As with so many things in life, just because you can use symbolic operator names for methods does not mean that you should. They have their place, but if you abuse them it can lead to code that is very difficult to read. As a general rule, you should only use symbolic names when they make sense. Changing from text names that people can read to arbitrary symbol sequences will make it nearly impossible for you, or others, to understand what is going on.

When you call a method using the normal method notation, the order in which things happen is obvious. This is because the argument to the method is found inside of parentheses and the parentheses determine the order. When you use operator notation, there have to be PRECEDENCE rules. You already know that 2+3*4 is 14, not 20. That is because multiplication has higher precedence than addition. This is true in Scala as it is in math. However, the + and * are simply names for methods in Int in this expression. So how does Scala decide that the * should happen before, or have higher precedence than, the +? When methods are used in operator notation, Scala uses the first character in the name to determine precedence. Table 16.1 lists the different levels of precedence that are used.

In the case of + and *, the first character happens to be the only character. The table tells us that * has higher precedence than + so it is done first. If you put methods called *** and +++ in a class, the *** would have higher precedence by virtue of starting with *. If you also put a method named "**" it would have lower precedence than either of the other two because of the low precedence of ~. These types of precedence rules exist in most other programming languages as well. The only difference with Scala is that you have the capability of defining our own methods that can be used as operators and have the appropriate precedence.

What if two operators are at the same level of precedence? Which comes first? For example, is 5-3-2 equal to 4 or 0? If the - happens first we get 4. If the + happens first you get 0. The order in which operators of the same precedence occur depends on ASSOCIATIVITY. You are used to operators being LEFT-ASSOCIATIVE. This means that the furthest left operator of a given precedence is done first. Such is the case of + and - and hence the value of the expression 5-3-2 is 4. However, there are some operations that should be RIGHT-ASSOCIATIVE. An example of this from standard math is exponentiation. For example 3^3 = 3^(3^3). The numbers are grouped from right to left, not the normal left to right of other operations.

An operator in Scala is right-associative if it ends with a :. In addition to being right-associative, it is called on the object to the right side of it and the value on the left side