```
// Te xt_lib:
class Glyph { /* ... */ };
class Word { /* ... */ };
// sequence of Glyphs
class Line { /* ... */ };
// sequence of Words
class Text { /* ... */ };
// sequence of Lines
File* open(const char*); // open text file
Word operator+(const Line&, const Line&);
// concatenate
```

For the moment, let us ignore the specific design issues for graphics and text manipulation and just consider the problems of using Graph_lib and Te xt_lib together in a program.

Assume (realistically enough) that the facilities of Graph_lib are defined in a header (§2.4.1), Graph_lib.h, and the facilities of Te xt_lib are defined in another header, Te xt_lib.h. Now, I can “innocently” #include both and try to use facilities from the two libraries:

```
#include "Graph_lib.h"
#include "Text_lib.h"
// ...
```