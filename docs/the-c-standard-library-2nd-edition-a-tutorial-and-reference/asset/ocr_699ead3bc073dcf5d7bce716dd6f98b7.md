Another nasty problem results from using the index of the string. That is, if you omit the cast of begIdx to int, this program might run in an endless loop or might crash. Similar to the first example program, the problem is that string::size_type is an unsigned integral type. Without the cast, the signed value i is converted automatically into an unsigned value because it is compared with a unsigned type. In this case, the following expression always yields true if the current word starts at the beginning of the line:

```
i>=begIdx
```

The reason is that begIdx is then 0, and any unsigned value is greater than or equal to 0. So, an endless loop results that might get stopped by a crash due to an illegal memory access. For this reason, I don't like the concept of string::size_type and string::npos. See Section 13.2.12, page 681, for a workaround that is safe, but not perfect.

The last statement of the inner loop reinitializes begIdx to the beginning of the next word, if any:

```
begIdx = line.find_first_not_of (delims, endIdx);
```

Here, unlike with the first call of find_first_not_of() in the example, the end of the previous word is passed as the starting index for the search. If the previous word was the rest of the line, endIdx is the index of the end of the line. This simply means that the search starts from the end of the string, which returns string::npos.

Let's try this "useful and important" program. Here is some possible input.4

```
pots & pans
I saw a reed
deliver no pets
nametag on diaper
```

The output for this input is as follows:

```
stop & snap
I was a deer
reviled on step
gateman no repaid
```

# 13.2 Description of the String Classes

# 13.2.1 String Types

# Header File

All types and functions for strings are defined in the header file <string>:

```
#include <string>
```

As usual, it defines all identifiers in namespace std.

4 Thanks to Sean Okeefe for providing the last two lines.