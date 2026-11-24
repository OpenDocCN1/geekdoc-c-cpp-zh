until some Boolean condition (which must generally depend on values altered in the loop) changes value. Most (though not all) languages provide separate constructs for these two varieties of loop.

# 6.5.1 Enumeration-Controlled Loops

Enumeration-controlled iteration originated with the do loop of Fortran I. Similar mechanisms have been adopted in some form by almost every subsequent language, but syntax and semantics vary widely. Even Fortran's own loop has evolved considerably over time. The modern Fortran version looks something like this:

```
**EXAMPLE 6.56**
Fortran 90 do loop

do i = 1, 10, 2
...
endo
```

Variable i is called the index of the loop. The expressions that follow the equals sign are i's initial value, its bound, and the step size. With the values shown here, the body of the loop (the statements between the loop header and the endo delimiter) will execute five times, with i set to 1, 3, ..., 9 in successive iterations.

```
**EXAMPLE 6.57**
Modula-2 for loop

say
FOR i := first TO last BY STEP DO
...
END
```

By choosing different values of first, last, and step, we could arrange to iterate over an arbitrary arithmetic sequence of integers, namely i = first, first + step, ..., first + ([last - first]/step) x step.

Following the lead of Clu, many modern languages allow enumeration-controlled loops to iterate over much more general finite sets--the nodes of a tree, for example, or the elements of a collection. We consider these more general iterators in Section 6.5.3. For the moment we focus on arithmetic sequences. For the sake of simplicity, we use the name "for loop" as a general term, even for languages that use a different keyword.

# Code Generation for for Loops

```
**EXAMPLE 6.58**
Obvious translation of a for loop

Naively, the loop of Example 6.57 can be translated as
r1 := first
r2 := start
r3 := last
L1: if r1 > r3 goto L2     -- loop body; use r1 for i
...
r1 := r1 + r2
goto L1
L2:
```