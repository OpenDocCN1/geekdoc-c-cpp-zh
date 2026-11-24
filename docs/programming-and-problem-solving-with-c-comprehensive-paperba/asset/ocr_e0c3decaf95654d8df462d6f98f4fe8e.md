# Incrementation

Suppose that you want to “increment” the value in `inPatient` so that it becomes the next value in the domain:

```
inPatient = inPatient + 1; // Error
```

This statement is illegal for the following reason. The right-hand side is acceptable because implicit type coercion lets you add `inPatient` to 1; the result is an `int` value. But the assignment operation is not valid because you can’t store an `int` value into `inPatient`. The statement

```
inPatient++; // Error
```

is also invalid because the compiler considers it to have the same semantics as the earlier assignment statement. However, you can escape the type coercion rule by using an explicit type conversion—a type cast—as follows:

```
inPatient = static_cast<Animals>(inPatient + 1); // Correct
```

When you use the type cast, the compiler assumes that you know what you are doing and allows it.

The ability to increment a variable of an enumeration type is very useful in loops. Sometimes we need a loop that processes all the values in the domain of the type. We might try the following For loop:

```
Animals patient;
for (patient=RODENT; patient <= SHEEP; patient++) // Error
:
```

However, as we explained earlier, the compiler will complain about the expression `patient++`. To increment patient, we must use an assignment expression and a type cast:

```
for (patient=RODENT; patient <= SHEEP;
patient=static_cast<Animals>(patient + 1))
:
```

The only caution here is that when control exits the loop, the value of `patient` is 1 greater than the lastest value in the domain (SHEEP). If you want to use `patient` outside the loop, you must reassign it a value that is within the appropriate range for the `Animals` type.

# Comparison

The operation most commonly performed on values of enumeration types is comparison. When you compare two values, their ordering is determined by the order in which you listed the enumerators in the type declaration. For instance, the expression

```
inPatient <= BIRD
```

has the value true if `inPatient` contains the value RODENT, CAT, DOG, or BIRD.

You can also use values of an enumeration type in a Switch statement. Because RODENT, CAT, and so on are literals, they can appear in case labels: