Suppose you want to list just the spells, not the charms or curses. Using a traditional for-each loop, you'd do it like this:

```
for (Spell spell : spells)
{
   if (spell.type == Spell.SpellType.SPELL)
      System.out.println(spell.name);
}
```

Here an if statement selects just the spells so that the charms and curses aren't listed.

Here's the same thing using streams:

```
spells.stream()
   .filter(s -> s.type == Spell.SpellType.SPELL)
   .forEach(s -> System.out.println(s));
```

In this example, the stream method converts the ArrayList to a stream. Then the stream's filter method is used to select just the SPELL items. Finally, the forEach method sends the selected items to the console. Notice that Lambda expressions are used in both the forEach method and the filter method.

The filter method of the Stream class returns a Stream object. Thus, it is possible to apply a second filter to the result of the first filter, like this:

```
spells.parallelStream()
   .filter(s -> s.type == Spell.SpellType.SPELL)
   .filter(s -> s.name.toLowerCase().startsWith("a"))
   .forEach(s -> System.out.println(s));
```

In this example, just the spells that start with the letter A are listed.

![](bbox=[0.135, 0.68, 0.225, 0.75])

The term pipeline is often used to describe a sequence of method calls that start by creating a stream, then manipulate the stream in various ways by calling methods such as filter, and finally end by calling a method that does not return another stream object, such as forEach.

# Looking Closer at the Stream Interface

The Stream interface defines about 40 methods. In addition, three related interfaces — DoubleStream, IntStream, and LongStream — extend the Stream interface to define operations that are specific to a single date type: double, int, and long. Table 6-1 lists the most commonly used methods of these interfaces.