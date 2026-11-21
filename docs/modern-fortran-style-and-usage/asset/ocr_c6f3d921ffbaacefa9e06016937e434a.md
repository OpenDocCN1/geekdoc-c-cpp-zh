```
contains
! ... procedures that reference the function
! ... Comp.Components in submodule Vector_submod.
end module ModA.mod
```

If you modify the implementation of Comp.components in submodule Vector.submod, but do not modify the interface, module ModA.mod need not be recompiled because it does not use Vector.submod.

When using an application building tool, such as make, in the specification used to build the application, compilation of the parent module is the prerequisite for compilation of the submodules. It should also be the prerequisite for all program units that need access to the public entities and interfaces of the module; compilation of the submodules should not be the prerequisite to these units. For this reason, you should define all public objects, not just the interfaces, in the parent module. The named constant UNIT.VECTORS in module Vector.mod in the previous example is an example as is the type vector.t. With most make programs, you will need to place the parent module and each of its submodules in a separate file to prevent the unneeded compilation (see Rule 120).