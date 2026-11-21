![](bbox=[0.4, 0.15, 0.58, 0.49])

In this illustration, the main block is loaded at address 20, the fred block at address 60, and the 1 block at address 80. The actual addresses are irrelevant; what is important is that each piece is loaded somewhere and all references to that piece are resolved. Now the program is directly executable by the hardware.

To summarize, this is the classical sequence of language-system steps:

![](bbox=[0.25, 0.61, 0.75, 0.7])

All of the steps after the compiler may be shared by several different languages. If a system is designed with this kind of compatibility in mind, compilers for different languages may generate code that can be assembled, linked, and loaded together. This allows different parts of a program to be developed in different languages.

1. Conventionally, memory is drawn with low addresses at the bottom of an illustration and high addresses at the top. But to remain consistent with the previous illustrations, this illustration reverses that convention.