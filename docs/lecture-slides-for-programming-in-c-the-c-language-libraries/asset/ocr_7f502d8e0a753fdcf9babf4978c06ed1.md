# Pointers to Members

+   - pointer to member is offset-like construct that provides means to indirectly refer to member of class

+   - type corresponding to pointer to member of class T written as T :: *

+   - pointer to member m in class T can be obtained by applying address-of operator to T :: m (i.e., using expression &T :: m)

+   - given object x of type T, can access member through pointer to member ptm by applying member-selection operator .* to x using expression x .* ptm

+   - given pointer p to object of type T, can access member through pointer to member ptm by applying member-selection operator ->* to p using expression p ->* ptm

+   - null pointer can be assigned to pointer to member to represent no member

+   - one can approximately think of pointer to member as offset from start of object to particular member

+   - pointer to member needs to be used in conjunction with object