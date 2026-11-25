development environments insist, so please use this convention for your source code.

In principle, #include "file.h" simply copies the declarations from file.h into your file at the point of the #include. For example, we could write a header f.h:

```
if f.h:
int f(int);
```

and include it in our file user.cpp:

```
// user.cpp
#include "f.h"
int g(int i)
{
    return f(i);
}
```

When compiling user.cpp the compiler would do the #include and compile

```
int f(int);
int g(int i)
{
    return f(i);
}
```

Since #includes logically happen before anything else a compiler does, handling #includes is part of what is called preprocessing (§A.17).

To case consistency checking, we #include a header both in source files that use its declarations and in source files that provide definitions for those declarations. That way, the compiler catches errors as soon as possible. For example, imagine that the implementer of Token_stream::putback() made mistakes:

```
Token Token_stream::putback(Token t)
{
    buffer.push_back(t);
    return t;
}
```

This looks innocent enough. Fortunately, the compiler catches the mistakes because it sees the (mangled) declaration of Token_stream::putback(). Comparing that declaration with our definition, the compiler finds that putback() should not return a Token and that buffer is a Token, rather than a vector<Token>, so we