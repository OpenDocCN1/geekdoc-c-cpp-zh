```
...
end subroutine Proc.b1
end module B.mod
```

```
module C.mod
  use B.mod, only : Proc.b1
  implicit none
  private
  public :: Proc.c1
contains
  subroutine Proc.c1 (arg.c1, arg.c2)
    integer, intent (in out) :: arg.c1
    real,    intent (out)    :: arg.c2
    ...
    call Proc.b1 (arg.c2)
    ...
  end subroutine Proc.c1
end module C.mod
```

Note that the subroutine Proc.a1 is not made public in module B.mod. If in module C.mod it was necessary to call it from subroutine Proc.c1, C.mod should explicitly use it as shown here:

```
module C.mod
  use A.mod, only : Proc.a1
  use B.mod, only : Proc.b1
  implicit none
  private
  public :: Proc.c1
contains
  subroutine Proc.c1 (arg.c1, arg.c2)
    integer, intent (in out) :: arg.c1
    real,    intent (out)    :: arg.c2
    ...
    call Proc.b1 (arg.c2)
    ...
    call Proc.a1 (arg.c2)
    ...
  end subroutine Proc.c1
end module C.mod
```

The contents of some categories of modules make the inclusion of the private statement optional. One example is a module that contains only named constants. The program cannot modify the values of named constants, so it is logical to allow all items in a module such as this to have the default public attribute.

```
module Global_par.mod
  implicit none
```