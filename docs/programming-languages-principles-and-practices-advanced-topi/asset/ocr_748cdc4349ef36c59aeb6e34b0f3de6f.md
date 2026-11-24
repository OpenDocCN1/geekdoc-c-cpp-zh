then a Haskell interpreter will respond as follows when we try to display or compare tree.15

```
> tree
ERROR: Cannot find "show" function for:
*** Expression : tree
*** Of type    : Tree [Char]
> tree == tree
ERROR: Illegal Haskell 98 class constraint in inferred type
*** Expression : tree == tree
*** Type       : Eq (BST [Char]) => Bool
```

In order to make a user-defined data type useful, we typically must define it to be an instance of Eq and Show. Note that Show requires a function show that converts the data type in question into a String so that it can be displayed. For example:

```
instance Eq a => Eq (BST a)
where
  Nil == Nil = True
  Node x a b == Node y c d = x == y && a == c && b == d
  _ == _     = False

instance Show a => Show (BST a) where show = ...
```

Note in particular how the definition of equality for a BST depends on the membership of the type parameter a in Eq, because otherwise the equality of the stored data cannot be tested.

It is often necessary to define a new data type to be a member of certain classes like Eq, Show, and Ord, so Haskell offers a way to automatically generate these definitions. Haskell simply assumes that the “natural” definitions are desired. A data type is shown by printing it out as a string, and equality is defined component-wise. To accomplish this, a deriving clause is added to the data definition:

```
data BST a = Nil | Node (a BST a) (BST a)
         deriving (Show, Eq)
```

With this definition of BST, Haskell has no trouble displaying a BST or comparing two BSTs for equality:

```
> tree
Node "horse" (Node "cow" Nil (Node "dog" Nil Nil))
             (Node "zebra" (Node "yak" Nil Nil) Nil)
> tree == tree
True
```

15This is the output from the HUGS Haskell interpreter—see the Notes and References.