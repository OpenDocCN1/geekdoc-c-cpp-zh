**402** There are four kinds of scopes: function, file, block, and function prototype.

# **Commentary**

File scope is also commonly called *global scope*, not a term defined by the standard. Objects declared at file scope are sometimes called *global objects*, or simply *globals*.

Block scope is also commonly called *local scope*, not a term defined by the standard. Objects declared in block scope are sometimes called *local objects*, or simply *locals*. A block scope that is nested within another block scope is often called a *nested scope*.

The careful reader will have noticed a subtle difference between the previous two paragraphs. Objects were declared “at” file scope, while they were declared “in” block scope. Your author cannot find any good reason to break with this common developer usage and leaves it to English majors to rant against the irregular usage.

Identifiers defined as macro definitions are also said to have a scope.

# **C++**

The C++ Standard does not list the possible scopes in a single sentence. There are subclauses of 3.3 that discuss the five kinds of C++ scope: function, namespace, local, function prototype, and class. A C declaration at file scope is said to have *namespace scope* or *global scope* in C++. A C declaration with block scope is said to have *local scope* in C++. Class scope is what appears inside the curly braces in a structure/union declaration (or other types of declaration in C++).

Given the following declaration, at file scope:

```
~~~
1    struct S {
2        int m; /* has file scope */
3        // has class scope
4    } v;       /* has file scope */
5               // has namespace scope
~~~
```

# **Other Languages**

File and block scope are concepts that occur in many other languages. Some languages only allow definitions within functions to occur in the outermost block (e.g., Pascal); this may or may not be equated to function scope. Function prototype scope is unique to C (and C++).

# **Coding Guidelines**

Many developers are aware of file and block scope, but not the other two kinds of scope. Is anything to be gained by educating developers about these other scopes? Probably not. There are few situations where they are significant. These coding guidelines concentrate on the two most common cases—file and block scope (one issue involving function prototype scope is discussed elsewhere).

**403** (A function prototype is a declaration of a function that declares the types of its parameters.)

# **Commentary**

This defines the term *function prototype*; it appears in parentheses because it is not part of the main subject of discussion in this subclause. A function prototype can occur in both a function declaration and a function definition. Function prototype scope only applies to the parameters in a function prototype that is purely a declaration. The parameters in a function prototype that is also a definition have block scope.

**404** A label name is the only kind of identifier that has *function scope*.