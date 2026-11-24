```
primary();
// ...
}
```

```
double expression()
{
// ...
term();
// ...
}
```

We can order those four functions any way we like; there will always be one call to a function defined below it. Somewhere, we need a “forward” declaration. Therefore, we declared expression() before the definition of primary() and all is well. Such cyclic calling patterns are very common.

Why does a name have to be declared before it is used? Couldn’t we just require the language implementation to read the program (just as we do) and find the definition to see how a function must be called? We could, but that would lead to “interesting” technical problems, so we decided against that. The C++ definition requires declaration before use (except for class members; see §9.4.4). After all, this is already the convention for ordinary (non-program) writing: when you read a textbook, you expect the author to define terminology before using it; otherwise, you have to guess or go to the index all the time. The “declaration before use” rule simplifies reading for both humans and compilers. In a program, there is a second reason that “declare before use” is important. In a program of thousands of lines (maybe hundred of thousands of lines), most of the functions we want to call will be defined “elsewhere.” That “elsewhere” is often a place we don’t really want to know about. Having to know the declarations only of what we use saves us (and the compiler) from looking through huge amounts of program text.

# 8.2.1 Kinds of declarations

There are many kinds of entities that a programmer can define in C++. The most interesting are

+   • Variables
+   • Constants
+   • Functions (see §8.5)
+   • Namespaces (see §8.7)
+   • Types (classes and enumerations; see Chapter 9)
+   • Templates (see Chapter 19)