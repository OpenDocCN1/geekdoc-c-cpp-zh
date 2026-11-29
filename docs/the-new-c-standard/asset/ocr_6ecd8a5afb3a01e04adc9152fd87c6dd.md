![](bbox=[0.28, 0.05, 0.68, 0.27])

**Figure 299.1:** Number of structure and union type definitions containing the given number nested members that are textually structure and union type definitions (i.e., definitions using { } not typedef names). Based on the visible form of the .c and .h files.

300 An implementation is required to document all the limits specified in this subclause, which are specified in the headers <limits.h> and <float.h>.

numerical limits

# Commentary

Telling developers to look at the contents of the headers <limits.h> and <float.h> could well suffice as documentation.

# C90

> > A conforming implementation shall document all the limits specified in this subclause, which are specified in the headers <limits.h> and <float.h>.

# C++

> > Header <climits> (Table 16): ... The contents are the same as the Standard C library header <limits.h>.

18.2.2p2

> > Header <cfloat> (Table 17): ... The contents are the same as the Standard C library header <float.h>.

18.2.2p4

# Other Languages

Many languages provide no means of obtaining such information about an implementation. The size of all scalar data types is predefined in Java. There are no implementation decisions to be made. The Java classes—java.lang.Character, java.lang.Integer and java.lang.Long—contain members giving minimum and maximum values of those types. There is no such class for the type short.

# Common Implementations

There are two main kinds of implementations. Those in which int is 16 bits and those in which int is 32 bits. A third kind might be added, those in which int is not one of these two values (24 and 40 have been used). Processors supporting 128-bit integer types, where int might naturally be 64 bits, are beginning to appear.[29]

301 Additional limits are specified in <stdint.h>.