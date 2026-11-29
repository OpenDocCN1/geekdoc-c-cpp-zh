The notion of invariants is central to the design of classes, and preconditions serve a similar role in the design of functions. Invariants

+   • helps us to understand precisely what we want

+   • forces us to be specific; that gives us a better chance of getting our code correct (after debugging and testing).

The notion of invariants underlies C++’s notions of resource management supported by constructors (§2.3.2) and destructors (§3.2.1.2, §5.2). See also §13.4, §16.3.1, and §17.2.

# 2.4.3.3 Static Assertions

Exceptions report errors found at run time. If an error can be found at compile time, it is usually preferable to do so. That's what much of the type system and the facilities for specifying the interfaces to user-defined types are for. However er, we can also perform simple checks on other properties that are known at compile time and report failures as compiler error messages. For example: static_assert(4<=sizeof(int), "integers are too small"); // check integer size This will write integers are too small if 4<=sizeof(int) does not hold, that is, if an int on this system does not have at least 4 bytes. We call such statements of expectations assertions.

The static_assert mechanism can be used for anything that can be expressed in terms of constant expressions (§2.2.3, §10.4). For example:

```
constexpr double C = 299792.458;
```

```
// km/s
```

```
void f(double speed)
```

```
{
```