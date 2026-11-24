# Mid-test Loops

Finally, as we noted in Section 6.2.1, it is sometimes appropriate to test the terminating condition in the middle of a loop. In many languages this “mid-test” can be accomplished with a special statement nested inside a conditional: exit in Ada, break in C, last in Perl. In Section 6.4.2 we saw a somewhat unusual use of break to leave a C switch statement. More conventionally, C also uses break to exit the closest for, while, or do loop.

EXAMPLE 6.77 break statement in C

```
```c
for (;;) {
    line = read_line(stdin);
    if (all_blanks(line)) break;
    consume_line(line);
}
```
```

Here the missing condition in the for loop header is assumed to always be true. (C programmers have traditionally preferred this syntax to the equivalent while (1), presumably because it was faster in certain early C compilers.)

EXAMPLE 6.78 Exiting a nested loop in Ada

In some languages, an exit statement takes an optional loop-name argument that allows control to escape a nested loop. In Ada we might write

```
```ada
outer: loop
    get_line(line, length);
    for i in 1..length loop
        exit outer when line(i) = '$';
        consume_char(line(i));
    end loop;
end loop outer;
```
```

EXAMPLE 6.79 Exiting a nested loop in Perl

In Perl this would be

```
```perl
outer: while (<>) {             # iterate over lines of input
    foreach $c (split //) {     # iterate over remaining chars
        last outer if $c == "\\\"; # exit main loop if we see a $ sign
        consume_char($c);
    }
}
```
```

Java extends the C/C++ break statement in a similar fashion, with optional labels on loops.

# CHECK YOUR UNDERSTANDING

+   28. Describe three subtleties in the implementation of enumeration-controlled loops.

+   29. Why do most languages not allow the bounds or increment of an enumeration-controlled loop to be floating-point numbers?