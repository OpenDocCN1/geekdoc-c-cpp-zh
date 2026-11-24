
## Exercise 7.4

Provide a show function for the sequence abstract type.

## Exercise 7.5

Assuming that the underlying type for an abstract data type is a three number tuple (day, month, year), provide functions to display the day and month in US format (month, day), UK format (day, month) and to display the month as a string, such as "Jan" or "Feb".

## 7.3 Further examples of abstract types

This section now presents two more examples of the use of abstract types. The first example collects together the functions over a binary tree and presents an elegant method for providing a generic package for trees. The second, larger, example shows how an array data structure might be implemented in more than one way without affecting the way it is used in existing programs.

### 7.3.1 Trees as abstract types—generic packaging

The major disadvantage of defining a polymorphic search tree is that the ordering function must always be passed as an explicit parameter to the interface functions for tree modification and manipulation. This difficulty can be overcome by incorporating the ordering function into the data structure definition; thus, it is only necessary to specify the ordering function when a tree is first created and thereafter all other interface functions can find the ordering function by inspecting the data structure. The advantage of using an abstype in this situation is that, once the tree has been established, the user of the interface functions need not be aware of the embedded ordering function.

```
ordering * = (* -> * -> bool)
tree * ::= Tnil
       | Tree (tree *) * (tree *)
orderedTree * ::= OrderedTree (ordering *) (tree *)

abstype absTree *
with
  newtree   :: ordering * -> absTree *
  insertleaf :: absTree * -> * -> absTree *
  flatten   :: absTree * -> [*]

absTree * == orderedTree *

newtree order = OrderedTree order Tnil

insertleaf (OrderedTree order anytree) item
  = OrderedTree order (insert anytree)
  where
    insert Tnil = Tree Tnil item Tnil
    insert (Tree ltree node rtree)
      = Tree (insert ltree) node rtree,
        if (order item node)
      = Tree ltree node (insert rtree),
        otherwise

flatten (OrderedTree order anytree)
  = inorder anytree
  where
    inorder Tnil = []
    inorder (Tree ltree node rtree)
      = inorder ltree ++ [node] ++ inorder rtree
```

Instances of this absTree can be created by passing the appropriate sorting function, for example:

```
lessthan :: num -> num -> bool
lessthan = (<)

num_absTree :: absTree num
num_absTree = newtree lessthan
```

Thus, an absTree in increasing numeric order might be as shown in Figure 7.1.

![](img/d831436b9f95930c835de712844f45fb_208_0.png)

Figure 7.1 Sample absTree.

## Exercise 7.6

An alternative representation of the absTree would be:

```
abstype other_tree *
with
|| declarations

ordering * == * -> * -> * -> bool
other_tree * ::= Anil (ordering *) (other_tree *) (other_tree *)
| ATree (ordering *)
```

What would be the consequences for the abstract type implementation?

### 7.3.2 Arrays as abstract types—alternative implementations

The following example demonstrates the usefulness of concealing a particular representation of an abstract type from the programmer. The first implementation of array could be replaced by an implementation as a list of tuples, without altering its public interface.

### An array as a list of lists

This implementation shows an abstract type representation of a two-dimensional array, where an array may be defined as a fixed size aggregate data structure whose elements may be changed or retrieved by reference to an index.

A two-dimensional array data structure can very easily be represented as a list of lists (where the innermost lists represent the rows of the array). The function definitions are fairly straightforward but rely upon the existence of some of the list handling functions introduced in Chapter 3 and some of the higher order functions of Chapter 4. As recommended for larger programs, the implementation is presented as a literate script:

```
>|| List of lists array representation. (Page 1 of 2)
>
> abstype array *
> with
> num_rows :: array * -> num
> num_cols :: array * -> num
> init_array :: num -> num -> * -> array *
> change_item :: array * -> num -> num -> * -> array *
> get_item :: array * -> num -> num -> *
>
> array * == [[*]]
>
> num_rows anarray = # anarray
>
> num_cols [] = 0
> num_cols anarray = # (hd anarray)
```

replace applies a function ff to an item in a list
giving an identical list except that the item is
replaced by the result of the function application

```
> replace :: num -> (**->*) -> [*] -> [*]
> replace pos ff anylist
> = error "replace: illegal position",
> if (pos > # anylist) \/ (pos <= 0)
> = (take (pos - 1) anylist)
> ++ [ff (get_nth pos anylist)]
> ++ (drop pos anylist), otherwise
>
> get_nth :: num -> [*] -> *
> get_nth n anylist
> = anylist ! (n - 1)
```

- init_array produces an initial array from:
  - i. how many rows and columns the array should have
  - ii. and a starting value for all the elements.

repeat creates a list of the right length to represent a row, and also constructs an array of many such rows.

```
> init_array nrows ncols first_val
> = error "init_array: negative rows",
> if nrows < 0
> = error "init_array: negative columns",
> if ncols < 0
> = hd [a | b <- [take nrows (repeat x)];
> a <- [take ncols (repeat b)]], otherwise
```

change_item returns the input array with an altered item.
replace's outer application finds the appropriate row and
its inner application is applied to that row to replace
the item in the column position with a new value using the
built-in combinator const (cf cancel as shown in Chapter 4).
The inner use of replace is a partial application, it is
not fully evaluated until the appropriate row has been
selected.

```
> change_item anarray row column newvalue
> = error "change_item: illegal position",
> if (row <= 0) \/ (column <= 0)
> \/ (row > num_rows anarray)
> \/ (column > num_cols anarray)
> = replace row (replace column (const newvalue)) anarray,
> otherwise
```

```
> get_item anarray row column
> = error "get_item: illegal position",
> if (row <= 0) \/ (column <= 0)
> \/ (row > num_rows anarray)
> \/ (column > num_cols anarray)
> = get_nth column (get_nth row anarray), otherwise
```

The array primitives can now be used directly in programs and also to build more complex utilities:

```
> get_col :: array * -> num -> [*]
> get_col anarray column
>   = error "get_col: illegal column number",
>   if (column <= 0) \/ (column > num_cols anarray)
>   = map (converse (get_item anarray) column)
>       [1..(num_rows anarray)], otherwise
>
> get_row :: array * -> num -> [*]
> get_row anarray row
>   = error "get_row: illegal row number",
>   if (row <= 0) \/ (row > num_rows anarray)
>   = map (get_item anarray row)
>       [1..(num_cols anarray)], otherwise
```

### An array as a list of tuples

The first implementation of the array can now be replaced with an implementation as a list of tuples, without changing the interface function signatures and therefore without the need to change any part of any program that uses such an array type.

```
>|| list of tuples array representation.  (Page 1 of 2)
> abstype array *
> with
>   num_rows :: array * -> num
>   num_cols :: array * -> num
>   init_array :: num -> num -> * -> array *
>   change_item :: array * -> num -> num -> * -> array *
>   get_item :: array * -> num -> num -> *
>
> array * == (num,num,*,[[num,num,*]])
```

The array is represented by its dimensions (nrows * ncols),
a value (default) for all items that have not been updated,
together with a list of tuples representing the row and
column position and new value of any updated item "changes"

```
> num_rows (nrows, ncols, default, changes) = nrows
> num_cols (nrows, ncols, default, changes) = ncols
```
