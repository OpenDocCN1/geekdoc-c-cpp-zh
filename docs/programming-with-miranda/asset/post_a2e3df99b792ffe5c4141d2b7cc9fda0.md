
## From list to tree

Just as with the function isort in Chapter 4, it is possible to make use of a higher order function to grow a tree from a list without explicit recursion:

```
list_to_tree :: ordering * -> [*] -> tree *
list_to_tree order itemlist
  = foldl (insertleaf order) Tnil itemlist
```

Or, more concisely:

```
list_to_tree :: ordering * -> [*] -> tree *
list_to_tree order
  = foldl (insertleaf order) Tnil
```

## From tree to list

The complementary function tree_to_list also follows directly from the tree definition. In effect, the constructor Tree has been replaced by the function tree_to_list and the tuple notation has been replaced by the append operator ++:

```
tree_to_list :: tree * -> [*]
tree_to_list Tnil = []
tree_to_list (Tree (ltree, node, rtree))
  = tree_to_list ltree ++ [node] ++ tree_to_list rtree
```

Because the tree's branching nature has been eliminated, this function is often known as the flattens.

- **Exercise 6.4**
  Explain why it is not sensible to attempt to mirror the tree data structure using nested lists.

- **Exercise 6.5**
  A number of useful tree manipulation functions follow naturally from the specification of a binary tree. Write functions to parallel the list manipulation functions map and # (in terms of the number of nodes in the tree).

- **Exercise 6.6**
  What would have been the consequence of writing the function list_to_tree as:
  ```
  list_to_tree order
  = reduce (insertleaf order) Tnil
  ```

- **Exercise 6.7**
  Write a function to remove an element from a sorted tree and return a tree that is still sorted.

## 6.5 Placeholder types

This section introduces _placeholder types_, which are used to allow programmers to defer decisions concerning the type a function or set of functions should have. This may be useful, in that, at different stages in program development, the programmer deals with different problems or different levels of abstraction. Thus, at one stage, the programmer may be concerned with process design rather than data structure design.

For example, early in the design process, it may be decided that a function needs to process data of a given type, perhaps returning a count of the number of items in an aggregate type. At this level of abstraction it is more important that the type is aggregate than its actual representation, which could be a string, a user-defined set, ordered tree or whatever. The choice of aggregate type can better be made after more detailed consideration of the rest of the program.

As a temporary measure, the designer could select any arbitrary type that does not give an error, but then they will have to _remember to change_ the type if the detailed specification requires it. Alternatively, the designer could choose a polymorphic representation, but this may also prove to be inappropriate or to be too general for the eventual specification. In this case, it is better to defer the decision by _declaring_ a new type, using a _placeholder_ and to _define_ the type later (either by reusing an existing type or using constructors to create an entirely new type). Placeholder types are similar to type synonyms, except that:

- 1. The symbol `::` is used rather than `=`.
- 2. The actual type representation has not yet been decided and instead the word `type` is used.

The above situation can now be represented using placeholders:

```
items :: type
number_of_items :: items -> num
main_function:: items -> num
main_function x = (number_of_items x) + 5
```

This function can now be processed by Miranda to check for type consistency. If all is well, Miranda will report that functions such as `number_of_items` are SPECIFIED BUT NOT DEFINED but there will be no actual type errors.

Notice that, unlike a type synonym, Miranda treats `items` as a new type:

```
Miranda number_of_items ::
items->num
```

At a later stage in the program development, the actual type will be determined and the code completed:

```
items == [char]

number_of_items :: items -> num
number_of_items x = # x

main_function :: items -> num
main_function x = (number_of_items x) + 5
```

Miranda has now been given a type synonym; hence the actual type of the function which accesses the data becomes clear:

```
Miranda number_of_items ::
[char]->num
```

Placeholder types are not particularly useful for small programs, but can be useful to check the type consistency within larger programs—without the need to make a full implementation decision.

## 6.6 Summary

The strong type system, as presented in Chapter 1, provides a means for enforcing correct usage of Miranda's base, aggregate and function types. The strengths of such a type system are that it promotes good programming style and detects many errors early in the software design cycle. The weakness of such a simple type system is that it imposes strict limitations on what may be expressed.

The first important step towards providing more expressive power was the ability to define functions with polymorphic types, discussed in Chapter 2. In this chapter, the type system was further expanded, using algebraic types, so that the programmer is no longer restricted to the basic Miranda types, but may build new types from the old ones and may expect the type system to apply the same rigour to the new types as to the old.

Finally, this chapter introduced placeholder types, which let the programmer defer the choice of a function's type whilst the program is still in the design stage.

## Abstract Types

This chapter concludes the presentation of Miranda's type system by introducing the abstract type mechanism, which allows the definition of a new type, together with the type expressions of a set of “interface” or “primitive” operations which permit access to a data item of the type. The definitions of these primitives are hidden, providing an abstract view of both code and data; this leads to a better appreciation of a program’s overall meaning and structure.

The use of type expressions as a design tool and documentary aid has already been encouraged in previous chapters. The abstype construct (also known as an “abstract data type” or “ADT”¹) defines the type expressions for a set of interface functions without specifying the function definitions; the benefits include the separation of specifications from implementation decisions and the ability to provide programmers with the same view of different code implementations. In summary, Miranda’s abstype mechanism provides the following two new programming benefits:

- 1. Encapsulation.
- 2. Abstraction.

¹However, there is a subtle difference between Miranda’s abstype mechanism and traditional ADTs—see Section 7.1.2.

### Encapsulation

There are considerable benefits if each programmer or programming team can be confident that their coding efforts are not going to interfere inadvertently with other programmers and that other programmers are not going to inadvertently affect their implementation details. This can be achieved by packaging a new type together with the functions which may manipulate values of that type.

Furthermore if all the code required to manipulate the new type is collected in one place it is easier to test, modify or maintain and to make accessible to other programmers.

### Abstraction

The set of type expressions in an **abstype** is called the _signature_ of the **abstype**. The purpose of the interface signature in an **abstype** is to provide a high-level specification of the types of functions which operate on a new type. By using an interface signature, it is possible to “abstract” away from the decision of what underlying type the actual implementation will use. This has the bonus of allowing the implementor considerable freedom to alter the underlying representation at a later time without needing to change a single line of code in the rest of the program (as long as the type and the purpose of each interface function remain the same and the program is recompiled).²

For example, if one programmer develops a number of functions that manipulate a data item (perhaps the functions `validate_date` and `days_between_dates` which manipulate `dates`) then it is wasteful for other programmers to develop the same functions. Furthermore, as long as they know the type signatures of the functions and what actions the functions perform then it is unnecessary for other programmers to understand how the functions are implemented.

If these operations are linked with the creation of a new type then the advantages of built-in type validation are also available.

### Syntax

The syntax for using an **abstype** is given by the following general template:

```
abstype type_declaration
with   function_type_signature1
       ...
       function_type_signatureN

type_declaration_instantiation

function_definition1
...
function_definitionN
```
