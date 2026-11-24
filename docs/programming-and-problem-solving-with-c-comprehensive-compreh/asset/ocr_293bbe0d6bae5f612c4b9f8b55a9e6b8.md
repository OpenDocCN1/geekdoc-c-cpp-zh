actually happening to gamma.

The second difference between reference and pointer variables is that the compiler treats a reference variable as if it were a constant pointer. Thus the value of this variable cannot be reassigned after being initialized. That is, we cannot assign intRef to point to another variable. Any attempt to do so just assigns the new value to the variable to which intRef points. It should also be noted that a reference variable cannot be initialized to 0 or NULL; a reference has to point to something that actually exists. In contrast, a pointer can be set to NULL to indicate that it points to nothing.

By now, you have probably noticed that the ampersand (&) has several meanings in the C++ language. To avoid errors, it is critical to recognize these distinct meanings. The following table summarizes the different uses of the ampersand. Note that a prefix operator precedes its operand(s), an infix operator lies between its operands, and a postfix operator comes after its operand(s).

| Position | Usage | Meaning |
|---|---|---|
| Prefix | &Variable | Address-of operation |
| Infix | Expression & Expression | Bitwise AND operation (See Appendix B) |
| Infix | Expression && Expression | Logical AND operation |
| Postfix | DataType& | Data type (specifically, a reference type) Exception: To declare two variables of a reference type, the & must be attached to each variable name: int &var1, &var2; |

# Problem-Solving Case Study

# Stylistical Analysis of Text

**PROBLEM:** Earlier in this chapter, we rewrote the Rich Uncle case study program, implementing