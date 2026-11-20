To demonstrate this point, consider this simple example:

```
System.out.printIn("First Parallel stream: ");
spells.parallelStream()
        .forEach(s -> System.out.printIn(s));
System.out.printIn("\nSecond Parallel stream: ");
spells.parallelStream()
        .forEach(s -> System.out.printIn(s));
```

When you execute this code, the results will look something like this:

First parallel stream:
Fidelius
Finite Incantatum
Engorgio
Locomotor Mortis
Aparecium
Avis

Second parallel stream:
Fidelius
Engorgio
Finite Incantatum
Locomotor Mortis
Avis
Aparecium

Notice that although the same spells are printed for each of the streams,
they are printed in a different order.