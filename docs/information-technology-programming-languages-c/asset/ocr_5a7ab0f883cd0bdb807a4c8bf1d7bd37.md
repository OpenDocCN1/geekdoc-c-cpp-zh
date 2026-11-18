For conversion from a floating-point type, the function determines the floating-point conversion specifier as indicated in Table 76.

| State | stdio equivalent |
| :--- | :--- |
| floatfield == ios_base::fixed | %f |
| floatfield == ios_base::scientific && !uppercase | %e |
| floatfield == ios_base::scientific | %E |
| floatfield == (ios_base::fixed | ios_base::scientific) && !uppercase | %a |
| floatfield == (ios_base::fixed | ios_base::scientific) | %A |
| !uppercase | %g |
| otherwise | %G |

For conversions from an integral or floating-point type a length modifier is added to the conversion specifier as indicated in Table 77.

| Type | Length modifier |
| :--- | :--- |
| long | l |
| long long | ll |
| unsigned long | l |
| unsigned long long | ll |
| long double | L |
| otherwise | none |

The conversion specifier has the following optional additional qualifiers prepended as indicated in Table 78.

| Type(s) | State | stdio equivalent |
| :--- | :--- | :--- |
| an integral type | showpos | + |
| | showbase | # |
| a floating-point type | showpos | + |
| | showpoint | # |

For conversion from a floating-point type, if floatfield != (ios_base::fixed | ios_base::scientific), str.precision() is specified as precision in the conversion specification. Otherwise, no precision is specified.

For conversion from void* the specifier is %p.

The representations at the end of stage 1 consists of the char's that would be printed by a call of printf(s, val) where s is the conversion specifier determined above.

Stage 2: Any character c other than a decimal point(.) is converted to a charT via use_facet<ctype<charT>>(loc).widen( c )

A local variable punct is initialized via const numpunct<charT>& punct = use_facet<numpunct<charT>>(str.getloc());