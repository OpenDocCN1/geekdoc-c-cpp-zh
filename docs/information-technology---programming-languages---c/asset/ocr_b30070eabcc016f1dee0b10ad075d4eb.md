Effects: Reads characters from in, interpreting them according to str.flags(), use_facet<ctype<charT> >(loc), and use_facet< numpunct<charT> >(loc), where loc is str.getloc().

The details of this operation occur in three stages

+   - Stage 1: Determine a conversion specifier
+   - Stage 2: Extract characters from in and determine a corresponding char value for the format expected by the conversion specification determined in stage 1.
+   - Stage 3: Store results

The details of the stages are presented below.

# Stage 1: The function initializes local variables via

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & ios_base::basefield);
fmtflags uppercase = (flags & ios_base::uppercase);
fmtflags boolalpha = (flags & ios_base::boolalpha);
```

For conversion to an integral type, the function determines the integral conversion specifier as indicated in Table 85. The table is ordered. That is, the first line whose condition is true applies.

| State | stdio equivalent |
| :--- | :--- |
| basefield == oct | %o |
| basefield == hex | %X |
| basefield == 0 | %i |
| signed integral type | %d |
| unsigned integral type | %u |

For conversions to a floating type the specifier is %g.

For conversions to void* the specifier is %p.

A length modifier is added to the conversion specification, if needed, as indicated in Table 86.

| Type | Length modifier |
| :--- | :--- |
| short | h |
| unsigned short | h |
| long | l |
| unsigned long | l |
| long long | ll |
| unsigned long long | ll |
| double | l |
| long double | L |

# Stage 2: If in==end then stage 2 terminates. Otherwise a charT is taken from in and local variables are initialized as if

```
char_type ct = *in ;
char c = src[find(atoms, atoms + sizeof(src) - 1, ct) - atoms] ;
```

§ 22.4.2.1.2