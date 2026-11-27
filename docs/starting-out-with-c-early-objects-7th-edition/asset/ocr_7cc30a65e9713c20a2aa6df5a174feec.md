```
cost < a.getValue();
}
```

and then pass it an int when we call it:

```
paramValue(5);
```

The compiler will use the convert constructor to convert the integer 25 into an object of the IntClass class, and will then pass the object to the function. The compiler will not invoke the convert constructor if the formal parameter is a pointer or a reference to an IntClass object. convert constructors are used only when the formal parameter passes by value.

+   4. A function that declares a return value of the class type actually returns a value of the convert constructor's parameter type. For example, the compiler will accept the following function:

```
IntClass foo (intValue)
{
    return intValue;
}
```

Note that the function returns a value of type integer, even though IntClass is declared as its return type. Again, the compiler will implicitly call the convert constructor to convert the integer into an IntClass object. It is this object which is returned from the function.

The following program illustrates the action of convert constructors.