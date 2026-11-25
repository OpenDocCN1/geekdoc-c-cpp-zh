
We can represent the difference between definitions and declarations that are not definitions graphically:

![](img/6af7720f6819df1efc73b9c641320024_195_0.png)

Why does C++ offer both declarations and definitions? The declaration/definition distinction reflects the fundamental distinction between what we need to use something (an interface) and what we need for that something to do what it is supposed to (an implementation). For a variable, a declaration supplies the type but only the definition supplies the object (the memory). For a function, a declaration again provides the type (argument types plus return type) but only the definition supplies the function body (the executable statements). Note that function bodies are stored in memory as part of the program, so it is fair to say that function and variable definitions consume memory, whereas declarations don't.

The declaration/definition distinction allows us to separate a program into many parts that can be compiled separately. The declarations allow each part of a program to maintain a view of the rest of the program without bothering with the definitions in other parts. As all declarations (including the one definition) must be consistent, the use of names in the whole program will be consistent. We'll discuss that further in §7.7. Here, we'll just remind you of the expression parser from Chapter 5: expression() calls term() which calls primary() which calls expression(). Since every name in a C++ program has to be declared before it is used, there is no way we could just define those three functions:

```
double expression();    // just a declaration, not a definition

double primary()
{
    // ...
    expression();
    // ...
}

double term()
{
    // ...
    primary();
    // ...
}

double expression()
{
    // ...
    term();
    // ...
}
```

We can order those four functions any way we like; there will always be one call to a function defined below it. Somewhere, we need a “forward” declaration. Therefore, we declared expression() before the definition of primary() and all is well. Such cyclic call chains are very common.

Why does a name have to be declared before it is used? Couldn’t we just require the language implementation to read the program (just as we do) and find the definition to see how a function must be called? We could, but that would lead to “interesting” technical problems, especially in large programs, so we decided against that. The C++ definition requires declaration before use (except for class members; see §8.4.4). Also, this is the convention for ordinary (non-program) writing: when you read a textbook, you expect the author to define terminology before using it; otherwise, you have to guess or go to the index all the time. Having to know the declarations only of what we use saves us (and the compiler) from looking through huge amounts of program text.

## 7.2.1 Kinds of declarations

There are many kinds of entities that a programmer can define in C++. The most interesting are

- Variables and constants (§7.2.2)
- Functions (§7.4)
- Namespaces (§7.6)
- Modules (§7.7)
- Types (classes and enumerations; Chapter 8)
- Templates (Chapter 18)
- Concepts (§18.1.3)

## 7.2.2 Variable and constant declarations

The declaration of a variable or a constant specifies a name, a type, and optionally an initializer:

```
int a;        // no initializer
double d = 7; // initializer using the = syntax
vector<int> vi(10); // initializer using the ( ) syntax
vector<int> vi2 {1, 2, 3, 4}; // initializer using the { } syntax
```

Constants have the same declaration syntax as variables. They differ in having const or constexpr as part of their type and requiring an initializer (§3.3.1):

```
const int x = 7; // initializer using the = syntax
const int x2 {9}; // initializer using the { } syntax
const int y;     // error: no initializer
```

The reason for requiring an initializer for a const is obvious: how could a const be a constant if it didn’t have a value? It is almost always a good idea to initialize variables also; an uninitialized variable is a recipe for obscure bugs. For example:

```
void f(int z)
{
    int x;            // uninitialized
    ...
    x = 7;            // give x a value
    ...
}
```

This looks innocent enough, but what if the first ... included a use of x? For example:

```
void f(int z)
{
    int x;            // uninitialized
    // ... no assignment to x here ...
    if (z > x) {
        ...
    }
    x = 7;            // give x a value
    ...
}
```

Because x is uninitialized, the result of executing z > x would be undefined. The comparison z > x could give different results on different machines and different results in different runs of the program on the same machine. In practice, z > x might cause the program to terminate with a hardware error, but most often that doesn't happen. Instead we get unpredictable results.

Naturally, we wouldn't do something like that deliberately, but if we don't consistently initialize variables it will eventually happen by mistake. Remember, most "silly mistakes" (such as using an uninitialized variable before it has been assigned to) happen when you are busy or tired. Compilers try to warn, but in complicated code – where such errors are most likely to occur – compilers are not smart enough to catch all such errors. There are people who are not in the habit of initializing their variables. Some refrain because they learned to program in languages that didn't allow or encourage consistent initialization. Others are used to languages where every variable is initialized to a default value (which may or may not be appropriate in all cases). Therefore, you'll see examples of uninitialized variables in other people's code. Please just don't add to the problem by forgetting to initialize the variables you define yourself.

We have a preference for the = syntax for initializations that just copy a value and for the { } initializer syntax for initializations that do more complex construction.

## 7.2.3 Default initialization

You might have noticed that we often don't provide an initializer for strings and vectors. For example:

```
vector<string> v;
string s;
while (cin >> s)
    v.push_back(s);
```

This is not an exception to the rule that variables must be initialized before use. What is going on here is that string and vector are defined so that variables of those types are initialized with a default value whenever we don't supply one explicitly. Thus, v is empty (it has no elements) and s is the empty string ("") before we reach the loop. The mechanism for guaranteeing default initialization is called a default constructor (§8.4.2).

Unfortunately, the language doesn't allow us to make such guarantees for built-in types. However, uninitialized variables are a significant bug source and the Core Guidelines ban them [CG: ES.20]. You have been warned!

## 7.3 Scope

A scope is a region of program text. A name is declared in a scope and is valid (is “in scope”) from the point of its declaration until the end of the scope in which it was declared. For example:

```
void f()
{
    g();        // error: g() isn't (yet) in scope
}
```

```
void g()
{
    f();        // OK: f() is in scope
}
```

```
void h()
{
    int x = y;  // error: y isn't (yet) in scope
    int y = x;  // OK: x is in scope
    g();        // OK: g() is in scope
}
```

Names in a scope can be seen from within scopes nested within it. For example, the call of f() is within the scope of g() which is “nested” in the global scope. The global scope is the scope that’s not nested in any other. The rule that a name must be declared before it can be used still holds, so f() cannot call g().

- The global scope: the area of text outside any other scope
- A module scope: the area of text within a module (§7.7.1)
- A namespace scope: a named scope nested in the global scope or in another namespace (§7.6)
- A class scope: the area of text within a class (§8.2)
- A local scope: between { ... } braces of a block or in a function argument list
- A statement scope: e.g., in a for-statement

The main purpose of a scope is to keep names local, so that they won’t interfere with names declared elsewhere. For example:
