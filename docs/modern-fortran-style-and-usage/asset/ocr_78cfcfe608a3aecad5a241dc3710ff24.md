```
```fortran
subroutine Sub_a (argi, argr)
    implicit none
    integer, intent (in) :: argi
    real, intent (in out) :: argr
    ... code to calculate argr
end subroutine Sub.a
```
```

In every location in the program from which Sub.a is called, be it from a module subprogram or from another external procedure, an interface should be provided. One method of doing so is to include an interface block in the specification section of the calling unit.

```
```fortran
subroutine Sub.b
    implicit none
    integer :: int1
    real :: real1
    interface
        subroutine Sub.a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub.a
    end interface
    ...
    call Sub.a (int1, real1)
    ...
end subroutine Sub.b
```
```

If the interface changes, all such interface blocks must be changed accordingly. A better method is to gather all such interface blocks into modules and use the modules where needed. The module would appear as shown in the following code. This method is the preferred manner in which to package a library of external procedures. The source code is placed in one or more files, and a module containing the interfaces to all the procedures is provided.

```
```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub.a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub.a
    ... additional blocks for other procedures
    end interface
end module Interface_mod
```
```

```
```fortran
subroutine Sub.b
    implicit none
    integer :: int1
```
```