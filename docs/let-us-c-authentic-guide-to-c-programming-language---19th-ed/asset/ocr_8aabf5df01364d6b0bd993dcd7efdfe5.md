Decimal -5 is same as binary 11111011
-5 right shift 1 gives 11111101
-5 right shift 2 gives 11111110
-5 right shift 3 gives 11111111

# Utility of << Operator

The left shift operator is often used to create a number with a particular bit in it set to 1. For example, we can create a number with its 3rd bit set to 1 by using the expression 1 << 3. Binary value of 1 is 00000001. On left-shifting this by 3 we get 00001000. Thus, we are able to create a number with its 3rd bit set to 1. Such operations are frequently required while writing programs that interact with hardware or while building embedded systems or IoT systems. Hence it is often done using a macro as shown below.

```
# define _BV(x) ( 1 << x )
```

The _BV macro stands for Bit Value. Its argument indicates which bit in the number would be set when this macro is used. As you must have guessed, during processing the macro _BV( 3 ) would get expanded to 1 << 3, yielding 00001000.

# Bitwise AND, OR and XOR Operators

These operators are represented using &, | and ^ respectively. All of them operate on two operands of same type (either char or int). The second operand is often called a mask. These operators operate on pairs of bits to yield resultant bits. The rules that decide the values of resultant bits are given by Truth Tables shown in Figure 21.5.

![](bbox=[0.24, 0.65, 0.75, 0.76])

Figure 21.5 Truth tables of &, | and ^ operators.

The examples given below show what happens when these operators are used on the same operands. The rules given in the Figure 21.5 are