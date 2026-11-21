# Object Creation Expressions

```
<creation-expression> ::= new <class-name> (<parameter-list>)
```

The keyword `new` is used to create a new object—a new instance of a class. When a new object is created, a special kind of instance method called a `constructor` is called to initialize it. Just like an instance method, a constructor expects a list of zero or more parameters. A class definition ordinarily includes definitions of one or more of these constructors. Here are some object creation expressions that use the constructors of the `String` class:

| Java Expression | Value |
|---|---|
| `new String()` | A new String of length zero |
| `new String(s)` | A new String that contains a copy of String `s` |
| `new String(chars)` | A new String that contains the char values from the `chars` array |

In some languages, allocated memory stays allocated until the program explicitly deallocates it. In C++, for every use of `new`, there must eventually be a corresponding use of `delete` to free up the allocated memory. But Java (like ML) uses garbage collection to reclaim allocated memory. A program does not have to take explicit steps to announce to the language system that it is finished with an object. When the language system sees that the program no longer has any references to the object, it cleans up the object automatically. Chapter 14 will discuss garbage collection further.

# Associativity, Precedence, Coercion, and All That

All Java operators are left associative, except for the assignment operators, as was already noted. The operators of Java are grouped into 15 precedence levels, but the details are not important here. Some of the precedence orderings are obvious (`*` has higher precedence than `+`) and others less obvious (`<` has higher precedence than `=`). In general, unless the orderings are obvious, it is a good plan to use parentheses rather than rely on precedence. It makes your code more readable.

Unlike ML, Java performs coercions. It takes many pages of the Java language specification to define exactly how coercion works. Java coerces `null` to any reference type; if `x` is a reference variable, you can always use the expression `x=null`. It coerces any value to type `String` for concatenation, as was already discussed. It coerces one reference type to another under certain circumstances—Chapter 15 will have more about that kind of coercion.