```
# include "q-char-sequence" new-line
```

causes the replacement of that directive by the entire contents of the source file identified by the specified sequence between the " delimiters. The named source file is searched for in an implementation-defined manner. If this search is not supported, or if the search fails, the directive is reprocessed as if it read

```
# include <h-char-sequence> new-line
```

with the identical contained sequence (including > characters, if any) from the original directive.

+   4 A preprocessing directive of the form
+   # include pp-tokens new-line
+   (that does not match one of the two previous forms) is permitted. The preprocessing tokens after #include in the directive are processed just as in normal text (i.e., each identifier currently defined as a macro name is replaced by its replacement list of preprocessing tokens). If the directive resulting after all replacements does not match one of the two previous forms, the behavior is undefined.147 The method by which a sequence of preprocessing tokens between a < and a > preprocessing-token pair or a pair of " characters is combined into a single header name preprocessing token is implementation-defined.

+   5 The implementation shall provide unique mappings for sequences consisting of one or more nondigits or digits (2.10) followed by a period (.) and a single nondigit. The first character shall not be a digit. The implementation may ignore distinctions of alphabetical case.

+   6 A #include preprocessing directive may appear in a source file that has been read because of a #include directive in another file, up to an implementation-defined nesting limit.

+   7 [Note: Although an implementation may provide a mechanism for making arbitrary source files available to the <c> search, in general programmers should use the < > form for headers provided with the implementation, and the " " form for sources outside the control of the implementation. For instance:
+   #include <stdio.h>
+   #include <mystd.h>
+   #include "useful.h"
+   #include "myprog.h"
+   —end note]

+   8 [Example: This illustrates macro-replaced #include directives:
+   #if VERSION == 1
+   #define INCFILE "vers1.h"
+   #elif VERSION == 2
+   #define INCFILE "vers2.h" // and so on
+   #else
+   #define INCFILE "versN.h"
+   #endif
+   #include INCFILE
+   —end example]

# 16.3 Macro replacement [cpp.replace]

+   1 Two replacement lists are identical if and only if the preprocessing tokens in both have the same number, ordering, spelling, and white-space separation, where all white-space separations are considered identical.

+   2 An identifier currently defined as an object-like macro (see below) may be redefined by another #define preprocessing directive provided that the second definition is an object-like macro definition and the two replacement lists are identical, otherwise the program is ill-formed. Likewise, an identifier currently defined as

147) Note that adjacent string literals are not concatenated into a single string literal (see the translation phases in 2.2); thus, an expansion that results in two string literals is an invalid directive.