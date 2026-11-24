Multiple termination points complicate the semantics of loops, so some languages (like Pascal) prohibit them. A typical idiom in C is to indicate the presence of internal termination points (which might otherwise be overlooked) by writing 1 (or true in C++ or Java) for the test in a while-loop:

```
while (1) /* always succeeds */
{
    ...
    if ( ... ) break;
}
```

This same effect is achieved in Ada by simply omitting the while at the beginning of a loop:

```
loop S1... exit when e; ... Sn end loop;
```

A common special case of a looping construct is the for-loop of C/C++/Java:

```
for ( e1; e2; e3 ) S;
```

This is completely equivalent in C to:

```
e1;
while (e2)
{
    S;
    e3;
}
```

The expression e1 is the initializer of the for-loop, e2 is the test, and e3 is the update. Typically, a for-loop is used in situations where we want an index to run through a set of values from first to last, as in processing the elements of an array:

```
for ( i = 0; i < size; i++)
    sum += a[i];
```

Note that the index variable i is declared outside of the for-loop. C++, Java, and the 1999 ISO C Standard offer the additional feature that a for-loop initializer may contain declarations, so that a loop index can be defined right in the loop:

```
for ( int i = 0; i < size; i++)
    sum += a[i];
```

The scope of such declarations is limited to the rest of the loop; it is as if the for-loop code were inside its own block:9

9Many C++ compilers as of this writing do not implement this correctly.