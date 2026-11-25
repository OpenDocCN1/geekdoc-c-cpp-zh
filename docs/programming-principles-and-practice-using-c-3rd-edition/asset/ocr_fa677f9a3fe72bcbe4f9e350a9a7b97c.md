This Date is initialized (constructed) the first time its function is called (only). Note that we returned a reference to eliminate unnecessary copying. In particular, we returned a const reference to prevent the calling function from accidentally changing the value. The arguments about how to pass an argument (§7.4.6) also apply to returning values.

# 7.6 Namespaces

We use blocks to organize code within a function (§7.3). We use classes to organize functions, data, and types into a type (Chapter 8). A function and a class both do two things for us:

+   - They allow us to define a number of “entities” without worrying that their names clash with other names in our program.
+   - They give us a name to refer to what we have defined.

What we lack so far is something to organize classes, functions, data, and types into an identifiable and named part of a program without defining a type. The language mechanism for such grouping of declarations is a namespace. For example, we might like to provide a graphics library with classes called Color, Shape, Line, Function, and Text (see Chapter 11):

```
namespace Graph_lib {
struct Color { ... };
struct Shape { ... };
struct Line { Shape { ... } };
struct Function : Shape { ... };
struct Text : Shape { ... };
// ...
int gui_main() { ... }
}
```

Most likely somebody else in the world has used those names, but now that doesn’t matter. You might define something called Text, but our Text doesn’t interfere. Graph_lib::Text is one of our classes and your Text is not. We have a problem only if you have a class or a namespace called Graph_lib with Text as its member. Graph_lib is a slightly ugly name; we chose it because the “pretty and obvious” name Graphics had a greater chance of already being used somewhere.

Let’s say that your Text was part of a text manipulation library. The same logic that made us put our graphics facilities into namespace Graph_lib should make you put your text manipulation facilities into a namespace called something like TextLib:

```
namespace TextLib {
class Text { ... };
class Glyph { ... };
class Line { ... };
// ...
}
```

Had we both used the global namespace, we could have been in real trouble. Someone trying to use both of our libraries would have had really bad name clashes for Text and Line. Worse, if we both had users for our libraries, we would not have been able to change our names, such as Line and Text, to avoid clashes. We avoided that problem by using namespaces; that is, our Text is