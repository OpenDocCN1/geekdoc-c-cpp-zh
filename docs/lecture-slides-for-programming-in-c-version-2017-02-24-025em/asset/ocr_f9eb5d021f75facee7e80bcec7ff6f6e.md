# # The dynamic_cast Operator

+   - often need to upcast and downcast (as well as cast sideways) in inheritance hierarchy

+   - **dynamic_cast** can be used to safely perform type conversions on pointers and references to classes

+   - syntax: **dynamic_cast**<T>(_expr_)

+   - types involved must be *polymorphic* (i.e., have at least one virtual function)

+   - inspects run-time information about types to determine whether cast can be safely performed

+   - if conversion is valid (i.e., _expr_ can validly be cast to T), casts _expr_ to type T and returns result

+   - if conversion is not valid, cast fails

+   - if _expr_ is of pointer type, **nullptr** is returned upon failure

+   - if _expr_ is of reference type, `std::bad_cast` exception is thrown upon failure (where exceptions are discussed later)