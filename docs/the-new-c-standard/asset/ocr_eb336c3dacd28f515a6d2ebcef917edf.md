this equivalence relationship is purely a specification detail in the C Standard, this would not correspond to how many developers think about array subscripting. This stated equivalence shows the extent to which the use of pointers, rather than arrays, are embedded within the C language. Coding guidelines that simply recommend against the use of pointer arithmetic are generally unworkable in practice. If developers are using C, guidelines need to work within the framework of that language.

Because of the conversion rules that apply to the binary + operator, if E1 is an array object (equivalently, a pointer to the initial element of an array object) and E2 is an integer, E1[E2] designates the E2-th element of E1 (counting from zero).

# Commentary

It is sometimes claimed that having arrays zero based results in more efficient machine code being generated. Basing the array at zero can result in a small efficiency improvement for those cases where the address of the array is not known at translation (or link) time (machine code does not need to be generated to subtract one from the index expression). However, this analysis ignores the impact of the algorithm on the index expression. Any algorithm which naturally uses an array indexed from one, requires the developer to either adjust the index expression to make it zero-based or to ignore the zero'th element (the array will contain an unused element). Whether more algorithms are naturally one-based rather than zero-based is not known.

Given the general interchangeability of arrays and allocated storage, the only practical option is for arrays to be zero-based. Arrays based at one would require that all allocated storage also have an implied base of one. In a language supporting pointer arithmetic, nonzero based arrays and pointers would significantly complicate the generated machine code and the developer's conception of where pointers actually pointed.

```
void f(void)
{
    char a[10];
    char *p = a;
    a[1] = 'q';

    p[1] = 'q';
    *p = 'q';
    *p++;
    *p = 'q';
}
```

# Other Languages

Some languages base their array on one (e.g., Fortran). Languages in the Algol family allow the developer to specify both the lower and upper bounds of an array. For instance, in Pascal the definition [a: .4 .9] : Integer; would define an array of integers that was to be subscripted with values between four and nine, inclusive (the underlying implementation would be zero-based, the translator generating code to subtract four from the index expression).

# Coding Guidelines

Off-by-one coding errors may be the most common problems associated with array subscripting. This problem seems to be generic to all programming languages, independent of whether arrays start at zero, one, or a user defined value.

Successive subscript operators designate an element of a multidimensional array object.

# Commentary

Just like using the structure member selection operator (. ) to access successive members of a nested structure, the [ ] operator can be used to select successive elements of a multidimensional array. A two-dimensional array can be thought of as adjacent slices of a single dimension array. As suggested by the mathematical