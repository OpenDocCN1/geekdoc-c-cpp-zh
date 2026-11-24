# Showing polymorphic abstypes

If the **abstype** involved is polymorphic then the new “show” function must take an extra argument, which is a function: that is, a function which knows how to “show” an object of the polymorphic type. In practice, the programmer never has to provide this additional function when **show** is applied because it is automatically provided by Miranda; however, the definition of the new “show” must assume that the function is passed as the first argument and must use that function appropriately. For example, consider an **abstype** which mirrors the built-in list type:

```
abstype list *
with
    empty       :: list *
    add_to_list :: * -> list * -> list *
    showlist    :: (* -> [char]) -> list * -> [char]

alglist * ::= Nil_list | List * (alglist *)

list * == alglist *

empty = Nil_list

add_to_list x y = List x y

showlist f Nil_list       = "[]"
showlist f (List x y) = "(" ++ (f x) ++ " : "
                      ++ (showlist y) ++ ")"
```

The general rule is as follows. Let “foo” be an abstract type name. To make objects of type “foo” printable, it is necessary to define a “showfoo” such that:

```
if foo is a simple type (not polymorphic)
showfoo :: foo -> [char]

if foo is polymorphic in one type variable (foo *)
showfoo :: (* -> [char]) -> foo * -> [char]

if foo is polymorphic in two type variables (foo **)
showfoo :: (* -> [char]) -> (** -> [char]) -> foo ** -> [char]
```

...and so on. Note that the show function must be declared in the signature of the abstract type, and that the name of the function is significant—if it were to be called _banana_ rather than _showfoo_ then it would not have any effect on the