integer: 0 for NORTH, 1 for EAST, 2 for SOUTH, and 3 for WEST. Turning right from one of these compass points corresponds to adding one to the underlying value, with the exception of turning right from WEST, when it is necessary to cycle back to the value 0 to indicate the direction NORTH. As is so often the case in situations that involve cyclical structures, using the % operator eliminates the need for special-case testing. Before it returns, however, the function must use a type cast to convert the result of the arithmetic expression to the Direction value that rightFrom is defined to return.

As a cautionary reminder about the dangers of using % with negative numbers, the leftFrom function cannot be defined as

```
Direction leftFrom(Direction dir) {
    return Direction((dir - 1) % 4);
}
```

![](bbox=[0.55, 0.31, 0.61, 0.35])

The problem with this implementation arises when you call leftFrom(NORTH). When dir has the value NORTH, the expression

```
(dir - 1) % 4
```

has the value -1 on most machines, which is not a legal Direction. Fortunately, it is easy to fix the problem by coding leftFrom like this:

```
Direction leftFrom(Direction dir) {
    return Direction((dir + 3) % 4);
}
```

# Exporting constant definitions

In addition to functions and types, interfaces often export constant definitions so that several clients can share that constant without redefining it in every source file. If, for example, you are writing programs that involve geometrical calculations, it is useful to have a definition of the mathematical constant π, which, given the usual conventions for constants, would presumably be named PI. If you declare PI as a constant in the fashion introduced in Chapter 1, you would write

```
const double PI = 3.14159265358979323846;
```

In C++, constants written in this form are private to the source file that contains them and cannot be exported through an interface. To export the constant PI, you need to add the keyword extern to both its definition and the prototype declaration in the interface. This strategy is illustrated by the gmath.h interface in Figure 2-8, which exports PI along with some simple functions that simplify working with angles in degrees. The corresponding implementation appears in Figure 2-9.