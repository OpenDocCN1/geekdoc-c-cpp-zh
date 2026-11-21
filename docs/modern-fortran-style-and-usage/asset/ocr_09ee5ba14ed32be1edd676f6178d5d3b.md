# 148. Be aware of the situations where finalization occurs.

Just as objects can be created in ways that may not be obvious, the finalizer can be invoked in less than obvious ways. The standard lists seven situations where finalization occurs and two additional situations where its occurrence is processor-dependent (see Reference [399]).

To avoid unexpected behavior, three of the more unusual situations where finalization occurs are important for the programmer to be aware of:

+   If the target of a pointer has a finalizer, the target is finalized when the pointer is deallocated.

```
type (mesh_t), target :: obj_mesh_t
type (mesh_t), pointer :: mesh_ptr
...
mesh_ptr => obj_mesh_t
...
deallocate (mesh_ptr, stat=alloc_stat)
```

+   If an object of a derived type has a finalizer and if it is the actual argument corresponding to a dummy argument of a subprocedure that has the intent (out) attribute, the object is finalized on entry into the subprocedure.

Here, the intent of argument this in subroutine mesh-generate in Rule 147 is changed to intent (out). The call to mesh.generate will cause a reference to the finalizer of object mesh_1, closing file mesh_1%unit.number if it is open:

```
subroutine Mesh_generate (this)
type (mesh_t), intent (out) :: this
end subroutine Mesh_generate
...
type (mesh_t) :: mesh_1
...
call mesh_generate (mesh_1)
...
```

+   Another situation is an intrinsic assignment. In the following code snippet, variable obj.mesh.t is of type mesh.t. The dummy argument will be finalized before the assignment:

```
subroutine Mesh_generate (this)
type (mesh_t), intent (in out) :: this
...
type (mesh.t) :: obj_mesh.t
...
this = obj_mesh.t
end subroutine Mesh_generate
```