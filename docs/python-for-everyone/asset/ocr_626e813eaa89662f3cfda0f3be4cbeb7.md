# # 9.10 Object References

An object reference specifies the location of an object.

In Python, a variable does not actually hold an object. It merely holds the memory location of an object. The object itself is stored elsewhere (see Figure 5).

We use the technical term object reference to denote the memory location of an object. When a variable contains the memory location of an object, we say that it refers to an object. For example, after the statement reg1 = CashRegister()

the variable reg1 refers to the CashRegister object that was constructed. Technically speaking, the constructor returns a reference to the new object, and that reference is stored in the reg1 variable.

![](bbox=[0.33, 0.32, 0.73, 0.45])

Figure 5 An Object Variable Containing an Object Reference

# ## 9.10.1 Shared References

Multiple object variables can contain references to the same object.

You can have two (or more) variables that store references to the same object, for example by assigning one to the other.

```
reg2 = reg1
```

Now you can access the same CashRegister object both as reg1 and reg2, as shown in Figure 6.

![](bbox=[0.07, 0.65, 0.23, 0.73])

![](bbox=[0.33, 0.66, 0.73, 0.78])

Figure 6 Two Object Variables Referring to the Same Object

When you copy an object reference, both the original and the copy are references to the same object (see Figure 7):

```
reg1 = CashRegister()  1
reg2 = reg1   2
reg2.addItem(2.95)   3
```