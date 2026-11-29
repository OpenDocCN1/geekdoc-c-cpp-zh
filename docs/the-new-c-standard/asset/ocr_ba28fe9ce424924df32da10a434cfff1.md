The guideline recommendations applicable to assignment include those given for conversions.

If the value being stored in an object is read from another object that overlaps in any way the storage of the first object, then the overlap shall be exact and the two objects shall have qualified or unqualified versions of a compatible type;

# Commentary

This requirement (on programs) is needed because implementations may choose to perform an assignment by copying values from the right operand to the left operand a byte at a time. It would be surprising if the assignment x+=x did not always deliver the expected result (an unchanged x; unless it is declared with the volatile qualifier).

For a given implementation it is possible for two types to have the same size and to overlap exactly, but not be compatible (e.g., types int and long). The conformance status of a program cannot depend on the implementation, hence the additional requirement on compatible types. The issue of overlapping objects is primarily of importance when assigning members of an object having a union type.

```
1 union {
2     int m_1;
3     long m_2;
4     int m_3;
5     struct {
6         char m_4;
7         long m_5;
8     } m_6;
9 };
10
11 void f(void)
12 {
13     m.x.m_1=m.x.m_2; /* Not compatible types. */
14     m.x.m_1=m.m_3; /* Covered by this requirement. */
15     x.m_2=x.m_6.m_5; /* Overlap (if it exists) not exact. */
16 }
```

Requiring that all overlapping assignments work as expected would sometimes involve the use of temporary storage locations. Such an overhead during program execution was considered to be excessive. It would require the use of the memcpy library function rather than the memcpy library function.

# C++

The C++ Standard requires (5.18p8) that the objects have the same type. Even though the rvalue may have the same type as the lvalue (perhaps through the use of an explicit cast), this requirement is worded in terms of the object type. The C++ Standard is silent on the issue of overlapping objects.

```
1 enum E {E1, E2};
2 union {
3     int m_1;
4     enum E m_2;
5 } x;
6
7 void f(void)
8 {
9     x.m_1 = (int)x.m_2; /* does not change the conformance status of the program */
10    // not defined?
11 }
```

# Other Languages

Some languages treat the value of the right operand as being independent of the object referred to by the left operand. In these languages if there is any possibility of overlap and the generated machine code has to