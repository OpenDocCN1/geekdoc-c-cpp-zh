![](bbox=[0.35, 0.15, 0.69, 0.34])

A method that can get a checked exception is not permitted to ignore it. It must either catch the checked exception or declare that it does not catch it. You have already seen how to catch an exception: put the code that can throw it inside a try statement with a catch part for that exception type. Alternatively, a method may declare that it does not catch the exception. This is done using a throws clause.

```
void z() throws OutOfGas {
    throw new OutOfGas("You have run out of gas.", 19);
}
```

A throws clause lists one or more exception types, separated by commas. The method z always throws an OutOfGas exception. In general, however, the throws clause should not be taken to mean that the method actually does throw the given exceptions. A method is permitted, not required, to throw the checked exceptions declared in its throws clause.

Every checked exception that a method might throw must be listed in the throws clause, even if the exception is thrown indirectly, by calling another method that throws and does not catch it. Consider this method f:

```
void f() {
    try {
        g();
    }
    catch (OutOfGas e) {
        System.out.println(e.getMessage());
        System.out.println("Odometer: " + e.getMiles());
    }
}
```

This f calls a method g. Suppose that g calls h, and h calls i, and so on, so that at runtime there is a stack of activation records like this: