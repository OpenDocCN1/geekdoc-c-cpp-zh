# # 15 Exception handling [except]

1 Exception handling provides a way of transferring control and information from a point in the execution of a thread to an exception handler associated with a point previously passed by the execution. A handler will be invoked only by a throw-expression invoked in code executed in the handler's try block or in functions called from the handler's try block .

```
try-block:
    try compound-statement handler-seq
function-try-block:
    try ctor-initializer_opt compound-statement handler-seq
handler-seq:
    handler handler-seq_opt
handler:
    catch ( exception-declaration ) compound-statement
exception-declaration:
    attribute-specifier-seq_opt type-specifier-seq declarator
    attribute-specifier-seq_opt type-specifier-seq abstract-declarator_opt
    ...
throw-expression:
    throw assignment-expression_opt
```

The optional attribute-specifier-seq in an exception-declaration appertains to the formal parameter of the catch clause (15.3).

2 A try-block is a statement (Clause 6). A throw-expression is of type void. Code that executes a throw-expression is said to “throw an exception;” code that subsequently gets control is called a “handler.” [Note: Within this Clause “try block” is taken to mean both try-block and function-try-block. — end note ]

3 A goto or switch statement shall not be used to transfer control into a try block or into a handler.

```
[Example:
void f() {
    goto 11;        // Ill-formed
    goto 12;        // Ill-formed
    try {
        goto 11;    // OK
        goto 12;    // Ill-formed
    } catch (...) {
        12: ;
        goto 11;    // Ill-formed
        goto 12;    // OK
    }
}
```

— end example] A goto, break, return, or continue statement can be used to transfer control out of a try block or handler. When this happens, each variable declared in the try block will be destroyed in the context that directly contains its declaration. [Example: