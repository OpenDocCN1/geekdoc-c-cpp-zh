# TABLE 7 AN EXAMPLE OF CONSTRUCTOR INVOCATION

```
Class CC{
    public SC methodCC1(){
        ...
        return new SC();
    }
}
```

# TABLE 8 CONSTRUCTOR INVOCATION

| | | SC is unstable |
| | | Invoke/realize methods
(Access to interface) |
| SC is non-native to CC | CC accesses constructors in class SC | class CC /* the following expression pattern appears in CC */
new SC1(); // case 1
/* the following expression pattern appears in CC */
new MyOuter()[new SC1()]; // case 2
} |

# 3.6 Extension 6: Enumeration Constants

As far as an enumeration object, e.g. CoffeeSize size = CoffeeSize.BIG, in Java, it can be considered as a static variable, its usage is the same as the static member in Java. Therefore, it is categorized into the extension in the same situation with static members. In addition, when the modifier of the Enumeration is public, all the classes in any other package can access it. Therefore, this extension type is non-native. Table 9 shows an example of this extension type.

# TABLE 9 ENUMERATION CONSTANTS

| | | SC is unstable |
| | | Access to attributes, enum constants or getters
(Access to implementation) |
| SC is non-native to CC | CC accesses enum constants in class SC | class CC /* SC is an enum, */
/* the following expression pattern appears in CC */
SC.attributeSC1;
} |