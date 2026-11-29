Within a function, a `using`-directive can be safely used as a notational convenience, but care should be taken with global `using`-directives because overuse can lead to exactly the name clashes that namespaces were introduced to avoid.  For example:

```
namespace Graph_lib {
    class Shape { /* ... */ };
    class Line : Shape { /* ... */ };
    class Poly_line : Shape { /* ... */ };    // connected sequence of lines
    class Text : Shape { /* ... */ };         // text label

    Shape operator+(const Shape&, const Shape&);   // compose

    Graph_reader open(const char*); // open file of Shapes
}
```

```
namespace Text_lib {
    class Glyph { /* ... */ };
    class Word { /* ... */ };              // sequence of Glyphs
    class Line { /* ... */ };              // sequence of Words
    class Text { /* ... */ };            // sequence of Lines

    File* open(const char*); // open text file

    Word operator+(const Line&, const Line&);   // concatenate
}
```

```
using namespace Graph_lib;
using namespace Text_lib;

Glyph g1;                     // Text_lib::Glyph
vector<Shape> vs;             // Graph_lib::Shape
```

So far, so good.  In particular, we can use names that do not clash, such as `Glyph` and `Shape`.  However, name clashes now occur as soon as we use one of the names that clash -- exactly as if we had not used namespaces.  For example:

```
Text txt;                              // error: ambiguous
File* fp = open("my_precious_data");  // error: ambiguous
```

Consequently, we must be careful with `using`-directives in the global scope.  In particular, don't place a `using`-directive in the global scope in a header file except in very specialized circumstances (e.g., to aid transition) because you never know where a header might be `#included`.

# 14.2.4  Argument-Dependent Lookup

A function taking an argument of user-defined type `X` is more often than not defined in the same namespace as `X`.  Consequently, if a function isn't found in the context of its use, we look in the namespaces of its arguments.  For example: