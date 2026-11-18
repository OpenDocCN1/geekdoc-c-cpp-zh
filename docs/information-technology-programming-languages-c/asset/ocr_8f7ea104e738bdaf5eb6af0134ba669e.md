expected by the conversion specification determined in stage 1.

+   (2.3) — Stage 3: Store results

3 The details of the stages are presented below.

# Stage 1: The function initializes local variables via

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & ios_base::basefield);
fmtflags uppercase = (flags & ios_base::uppercase);
fmtflags boolalpha = (flags & ios_base::boolalpha);
```

For conversion to an integral type, the function determines the integral conversion specifier as indicated in Table 73. The table is ordered. That is, the first line whose condition is true applies.

# Table 73 — Integer conversions

| Type | stdio equivalent |
| :--- | :--- |
| basefield == oct | %o |
| basefield == hex | %X |
| basefield == 0 | %i |
| signed integral type | %d |
| unsigned integral type | %u |

For conversions to a floating type the specifier is %g.

For conversions to void* the specifier is %p.

A length modifier is added to the conversion specification, if needed, as indicated in Table 74.

# Table 74 — Length modifier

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

# Stage 2: If in == end then stage 2 terminates. Otherwise a charT is taken from in and local variables are initialized as if by

```
char_type ct = *in;
char c = src[find(atoms, atoms + sizeof(src) - 1, ct) - atoms];
if (ct == use_facet<numpunct<charT> >(loc).decimal_point())
    c = '.';
bool discard =
    ct == use_facet<numpunct<charT> >(loc).thousands_sep()
    && use_facet<numpunct<charT> >(loc).grouping().length() != 0;
```

where the values src and atoms are defined as if by:

```
static const char src[] = "0123456789abcdefxABCDEFX+";
char_type atoms[sizeof(src)];
use_facet<ctype<charT> >(loc).widen(src, src + sizeof(src), atoms);
```