standard library function defined to accept such a value, or assigned to another object that is used for that purpose.

762 55) The macro NULL is defined in `<stddef.h>` (and other headers) as a null pointer constant; see 7.17.

**Commentary** It is also defined in the headers `<locale.h>`, `<stdio.h>`, `<stdint.h>`, `<string.h>`, `<time.h>`, and `<wchar.h>`.

**Other Languages** Many languages defined a reserved word to represent the null pointer constant. The word nil is often used.

**Coding Guidelines** Some existing source code provides its own definition of this macro rather than #includeing the appropriate header. Given that the value of the null pointer constant is defined by the standard this usage would appear to be harmless.

763 56) The mapping functions for converting a pointer to an integer or an integer to a pointer are intended to be consistent with the addressing structure of the execution environment.

**Commentary** Allowing conversions between pointers and integers is of no practical use unless implementations are willing to go along with developers' expectations of being able to convert pointers in some meaningful way. One, formally validated, C90 implementation[692] represents pointers as an index into an array (the array holding the base address of the actual object and the offset within it). In this implementation a pointer-to-integer conversion yielded the value of the array index, not the actual address of the object. While presence of this footnote does not prevent such an implementation from conforming to C99, its behavior might limit the number of product sales made.

**C++** [Note: it is intended to be unsurprising to those who know the addressing structure of the underlying machine. ]

Is an unsurprising mapping the same as a consistent one? Perhaps an unsurprising mapping is what C does. :-)

**Other Languages** While languages do not get involved in this level of detail, their implementations often pander to developer expectations.

**Common Implementations** The intended execution environments addressing structure is the one visible to an executing program. The extent to which the underlying hardware addressing is visible to programs varies between target processors. A processor may have a linear address space at the physical level, but at the logical level the addressing structure could be segmented. It is likely to be in vendors' commercial interest for their implementations to support some form of meaningful mapping. Some of the issues involved in representing the null point constant in a consistent manner are discussed elsewhere.

**Coding Guidelines** This footnote expresses the assumption that C developers might want to convert between integer and pointer types in some meaningful way. Such usage is making use of representation information and is covered by a guideline recommendation.