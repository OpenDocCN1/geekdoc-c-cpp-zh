# Constraints

No initializer shall attempt to provide a value for an object not contained within the entity being initialized.

# Commentary

This constraint can apply to any initializer where a designator is not used and more values are given than are available to be initialized in the type. It can also apply to an array being initialized with a designator that specifies an element not contained within the array type (structure member designators are covered by another constraint).

# C90

> There shall be no more initializers in an initializer list than there are objects to be initialized.

Support for designators in initializers is new in C99 and a generalization of the wording is necessary to cover the case of a name being used that is not a member of the structure or union type, or an array index that does not lie within the bounds of the object array type.

# C++

The C++ Standard wording has the same form as C90, because it does not support designators in initializers.

> An initializer-list is ill-formed if the number of initializers exceeds the number of members or elements to initialize.

The type of the entity to be initialized shall be an array of unknown size or an object type that is not a variable length array type.

# Commentary

An array of unknown size is an incomplete type and therefore not an object type.

There is no mechanism for specifying a repeat factor for initializers in C, the number of elements is known at translation time. By the nature of their intended usage and likely to vary between different instances of type instantiation during program executions, a degree of complexity that is probably not worth the cost. It is not possible to specify a single initial value, in the declaration of an object having a variable length array type, as a means of implicitly causing all other elements to be initialized to zero.

# C90

Support for variable length array types is new in C99.

All the expressions in an initializer for an object that has static storage duration shall be constant expressions or string literals.

# Commentary

This requirement ensures that the initial value of objects is known at translation time. This simplifies program startup and avoids the complications involved in deducing dependencies between initialization values (needed to define an order of static initialization, on program startup, that gives consistent behavior).

# C90