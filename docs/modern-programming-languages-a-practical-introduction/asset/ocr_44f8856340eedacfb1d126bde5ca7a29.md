A block associates definitions with a particular region of the program text. This makes it easy to figure out which definition of a name governs the binding for a given occurrence of that name. There is only one hitch: what happens if a block contains another block and both the outer and inner blocks have definitions of the same name? For example, what should the value of this ML expression be?

```
let
  val n = 1
in
  let
    val n = 2
  in
    n
  end
end
```

In ML, the value of that expression is 2. In the inner block, the inner definition of n overrides the outer definition.

As already noted, most modern languages have blocks of some kind. Indeed, most modern languages have blocks that can be nested, and most allow names to be defined in an outer block and then redefined in an inner block. So most modern languages have exactly the same problem as the previous ML example and solve it using the same rule, or some minor variation of it. This might be called the classic block scope rule:

> The scope of a definition is the block containing that definition, from the point of definition to the end of the block, minus the scopes of any redefinitions of the same name in interior blocks.

There are, as always, many minor variations. For example, Scheme (a modern dialect of Lisp) has three slightly different block constructs like ML's let, called let, let*, and letrec, that differ only in the exact starting point of the scope of the definitions. C++ has a C-like block structure, but allows variable definitions and statements to be interleaved. In C all the definitions must come at the beginning of a block. Java has a C++-like block structure, but prohibits redefinitions in inner blocks on the grounds that they are confusing for people to read. Ada has an interesting way for inner blocks to access definitions from outer blocks, even when the names have been redefined.