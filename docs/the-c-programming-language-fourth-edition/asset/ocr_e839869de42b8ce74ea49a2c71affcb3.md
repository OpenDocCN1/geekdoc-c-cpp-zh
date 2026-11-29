}

As long as we manage to pick distinct namespace names, such as Graph_lib and Te xt_lib (§14.4.2), ptg10564057

we can now compile the two sets of declarations together without name clashes.

A namespace should express some logical structure: the declarations within a namespace should together provide facilities that unite them in the eyes of their users and reflect a common set of design decisions. They should be seen as a logical unit, for example, “the graphics library” or

“the text manipulation library,” similar to the way we consider the members of a class. In fact, the entities declared in a namespace are referred to as the members of the namespace.

A namespace is a (named) scope. You can access members defined earlier in a namespace from later declarations, but you cannot (without special effort) refer to members from outside the namespace. For example:

```
class Glyph { /* ... */ };

class Line { /* ... */ };

namespace Text_lib {
class Glyph { /* ... */ };

class Word { /* ... */ };

// sequence of Glyphs
```