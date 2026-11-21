![](bbox=[0.085, 0.055, 0.225, 0.165])

> > Memory is necessary for all the operations of reason.
> > BLAISE PASCAL, Pensées

# ## INTRODUCTION

A _pointer_ is a construct that gives you more control of the computer's memory. This chapter shows how pointers are used with arrays and introduces a new form of array called a _dynamic array_. Dynamic arrays are arrays whose size is determined while the program is running, rather than being fixed when the program is written.

# ## PREREQUISITES

Section 9.1, which covers the basics of pointers, uses material from Chapters 2 through 6. It does not require any of the material from Chapters 7 or 8. Section 9.2, which covers dynamic arrays, uses material from Section 9.1, and Chapters 2 through 7. It does not require any of the material from Chapter 8.

# ## 9.1 POINTERS

> > Do not mistake the pointing finger for the moon.
> > ZEN SAYING

A **pointer** is the memory address of a variable. Recall that the computer's memory is divided into numbered memory locations (called bytes) and that variables are implemented as a sequence of adjacent memory locations. Recall also that sometimes the C++ system uses these memory addresses as names for the variables. If a variable is implemented as, say, three memory locations, then the address of the first of these memory locations is sometimes used as a name for that variable. For example, when the variable is used as a call-by-reference argument, it is this address, not the identifier name of the variable, that is passed to the calling function.

An address that is used to name a variable in this way (by giving the address in memory where the variable starts) is called a _pointer_ because the address can be thought of as "pointing" to the variable. The address "points" to the variable because it identifies the variable by telling _where_ the variable is, rather than telling what the variable's name is. A variable that is, say, at location number 1007 can be pointed out by saying "it's the variable over there at location 1007."