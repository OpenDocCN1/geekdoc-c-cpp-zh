# 14.3.2 Implementations

What will the code look like once it has been modularized? That depends on how we decide to access code in other namespaces. We can always access names from “our own” namespace exactly as we did before we introduced namespaces. However, for names in other namespaces, we have to choose among explicit qualification, using declarations, and using directives.

`Parser::prim()` provides a good test case for the use of namespaces in an implementation because it uses each of the other namespaces (except `Driver`). If we use explicit qualification, we get:

```
```cpp
double Parser::prim(bool get)        // handle primaries
{
    if (get) Lexer::ts.get();

    switch (Lexer::ts.current().kind) {
    case Lexer::Kind::number:        // floating-point constant
    {
        double v = Lexer::ts.current().number_value;
        Lexer::ts.get();
        return v;
    }
    case Lexer::Kind::name:
    {
        double& v = Table::table[Lexer::ts.current().string_value];
        if (Lexer::ts.get().kind == Lexer::Kind::assign) v = expr(true); // = seen: assignment
        return v;
    }
    case Lexer::Kind::minus:        // unary minus
        return -prim(true);
    case Lexer::Kind::lp:
    {
        double e = expr(true);
        if (Lexer::ts.current().kind != Lexer::Kind::rp) return Error::error("')' expected");
        Lexer::ts.get();            // eat ')'
        return e;
    }
    default:
        return Error::error("primary expected");
    }
}
```
```

I count 14 occurrences of `Lexer::`, and (despite theories to the contrary) I don’t think the more explicit use of modularity has improved readability. I didn’t use `Parser::` because that would be redundant within namespace `Parser`.

If we use using-declarations, we get:

```
```cpp
using Lexer::ts;        // saves eight occurrences of "Lexer::"
using Lexer::Kind;      // saves six occurrences of "Lexer::"
using Error::error;     // saves two occurrences of "Error::"
using Table::table;     // saves one occurrence of "Table::"
```
```