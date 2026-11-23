# # LAMBDA EXPRESSIONS

C++11 adds a new feature called *lambda expressions*. This allows you to write anonymous functions inline, removing the need to write a separate function or to write a function object, and makes code easier to understand.

# ## Syntax

The syntax of a lambda expression is as follows:

```
`[capture_block](parameters) mutable exception_specification -> return_type (body)`
```

A lambda expression contains the following parts:

+   > **Capture block:** specifies how variables from the enclosing scope are captured and made available in the body of the lambda. Explained in the next section.

+   > **Parameters:** (optional) a list of parameters for the lambda expression. You can only omit this list if you do not need any parameters and you do not specify `mutable`, an exception specification and a return type. Omitting the return type is only allowed in certain cases as explained under the return_type bullet.

+   > For example: `[] (return 10);`

The parameter list is similar to the parameter list for normal functions with the following differences:

+   > Parameters cannot have default values.

+   > Variable-length argument lists are not allowed.

+   > Unnamed parameters are not allowed.

+   > **Mutable:** (optional) if variables from the enclosing scope are captured by value, a copy of those variables will become available in the body of the lambda expression. Those copies are marked as `const` by default, meaning the lambda body cannot change the value of those copies. If the lambda expression is marked as `mutable`, those copies are not `const` and the body can modify those local copies.

+   > **exception specification:** (optional) can be used to specify which exceptions the body of the lambda expression can throw.

+   > **return_type:** (optional) the type of the returned value. If the `return_type` part is omitted, the compiler will decide the return type as follows:

+   > If the body of the lambda expression is of the following form:
+   `{ return expression; }`
+   the type of `expression` will become the `return_type` of the lambda expression.

+   > Otherwise the `return_type` is `void`.

The following example demonstrates that you can create a lambda expression and immediately execute it. The line defines a lambda expression without return type and without any parameters.