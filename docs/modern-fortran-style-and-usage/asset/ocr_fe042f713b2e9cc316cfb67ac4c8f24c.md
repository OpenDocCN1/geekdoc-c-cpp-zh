Be especially aware that, even though the => operator is used in both the associate statement and in pointer assignments, the name assigned is not a pointer; rather, it is an alias.

The selector can be a variable or an expression, such as a function. It can be an array. It cannot be the name of a subroutine. Furthermore, the selector can be allocatable, but, in this case, the associate name is not allocatable. The same applies if the selector is a pointer; the associate-name does not acquire the pointer attribute. This means that if you have the following derived type:

```
type , public :: element_t
    real , allocatable :: real_array(:)
end type element_t
```

you can use the following associate construct:

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
... code using real_item
end associate
```

But the following code is not valid because real_item is not allocatable:

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
    if (allocated (real_item) ) then
    ... code using real_item
    end if
end associate
```