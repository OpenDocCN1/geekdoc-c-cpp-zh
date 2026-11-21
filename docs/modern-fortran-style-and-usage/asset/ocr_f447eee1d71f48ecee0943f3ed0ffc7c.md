```
submodule (Vector_mod) Vector_submod
implicit none
contains
module procedure Comp_components
   ret_vals = this%vec_len * this%dir_cos
end procedure Comp_components
end submodule Vector_submod
```

The submodule statement specifies the module that the submodule is associated with. Here it is module Vector.mod. The module procedure statement states that the interface from the parent module is to be used. In this case, it is function Comp_components. The argument list and various declarations do not need to be repeated, so there is no opportunity for error. The submodule code for this can, and, in fact, should, reside in a separate file from the parent module, so that it can be developed independently of the interface.

A drawback of this manner of writing the procedure code in submodules is that you do not see the interface when you are looking at the source code listing; you need to refer to the listing of the parent module as well. The submodule that follows, however, would also work. Its uses removes this disadvantage by repeating the interface. The compiler is required to compare the two interfaces and issue an error if they differ. However, the previous form is still preferable because the code specifying the interface exists solely in one place, the parent module. If you need to change the interface, you can make all changes to the interface code in it alone.

```
submodule (Vector_mod) Vector_submod
contains
function Comp_components (this) result (ret_vals)
   type (vector_t), intent (in) :: this
   real :: ret_vals (3)
   ret_vals = this%vec_len * this%dir_cos
end function Comp_components
end submodule Vector_submod
```

The parent module is the one specified in use statements in other program units to obtain access both to the module procedure interfaces and to objects whose scope is the module.

```
module ModA_mod
use Vector.Mod, only : Comp_components, vector_t
implicit none
private
public :: ! ... list of public entities
```