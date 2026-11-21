
series of between one to five digits with the stop statement. The default exit status for successful termination is the digit “0.” This allows for a shell script to detect different cases of termination and take appropriate actions.

The following is a segment of code showing an error termination. It is followed by a POSIX compliant shell script showing access to the exit status of a process by using the question mark (?) environment variable:

```fortran
use ISO_FORTRAN_ENV, only : ERROR_UNIT

...

open (MYDATA_UNIT, file=DATA_FILE_NAME, status='old', &
     access='read', iostat=ioerr, iomsg=msgxt)
if (ioerr /= 0) then
   write (ERROR_UNIT,*) &
      'Error encountered opening: ', DATA_FILE_NAME
   write (ERROR_UNIT,*) ' message: ', trim (msgxt)
   stop 1
end if
```

```sh
# sh shell script to run the program
meltdown.sim
if [ $? = 0 ]; then
   echo Successful execution;
else
   echo Exit status was: $?;
fi
```

It is generally better to return an error status to the caller of a procedure than to abort the program. This allows the caller to decide upon an appropriate action to take. It also allows the procedure to be more readily unit tested. Example:

```fortran
if ( present ( error_status ) ) then
   error_status = ERROR_CODE
   return
else
   write (ERROR_UNIT, *) "Procedure xyz: Error ..."
   stop 1
end if
```

## Packaging Conventions

### 9.1 Files

- 120. Place each program unit in a separate file.

Program units in Fortran are the main program, external subroutines, modules, and submodules. Placing each unit in a separate file makes the program easier to maintain. Shorter files tend to compile faster. You can locate different program components in files more easily. When a team of programmers is collaborating on a project, smaller files make it less likely that the work of one programmer will conflict with that of others.

It is crucial that you place submodules in files separate from their parent modules. Doing so prevents "compilation cascade," a phenomena where a change in the implementation of a submodule needlessly causes the recompilation of other program units (see Rule 124).

- 121. Whenever possible, use the module name, the type name, the subprogram name, or the program name as the file name.

This rule makes it easier to maintain programs. This is especially true if you code in conformance to Rule 133 and place each derived type in its own module, and you also choose to use either a prefix or suffix attached to a common base name when naming derived types and the modules that contain them. In that case, name the file according to the base name. For instance, you might have a type called pixel_t defined in module pixel_mod, and you can name the file pixel_t.f03 (see Section 4.2).

### 9.2 External Procedures

External procedures are those that do not reside in a module or are an internal procedure within a main program. An explicit interface is not defined unless one is created by using interface blocks. Examples of external procedures are older FORTRAN 77 code, and code written in other languages, such as C.

- 122. Group the interface blocks for all user-defined external procedures in one or more modules. Use these modules in all procedures where these external procedures are referenced.

Using this rule allows an interface to be easily changed. Say you have an external subroutine contained in its own file:

```fortran
subroutine Sub_a (argi, argr)
    implicit none
    integer, intent (in) :: argi
    real, intent (in out) :: argr
    ... code to calculate argr
end subroutine Sub_a
```

In every location in the program from which Sub_a is called, be it from a module subprogram or from another external procedure, an interface should be provided. One method of doing so is to include an interface block in the specification section of the calling unit.

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    end interface
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

If the interface changes, all such interface blocks must be changed accordingly. A better method is to gather all such interface blocks into modules and use the modules where needed. The module would appear as shown in the following code. This method is the preferred manner in which to package a library of external procedures. The source code is placed in one or more files, and a module containing the interfaces to all the procedures is provided.

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    ... additional blocks for other procedures
    end interface
end module Interface_mod
```

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    use Interface_mod
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

- 123. Place the declaration of the dummy arguments of external procedures in a separate file and then include it using an include line in the file containing the procedure and every file containing its interface block.

Conforming to this rule will prevent you from inadvertently forgetting to change the interface block to an external procedure after you have modified the interface to the procedure itself.

Here's an external procedure, contained in its own file, sub_a_args.f90, followed by the contents of the included file:

```fortran
subroutine Sub_a (arg_1, arg_2)
    implicit none
    include "sub_a_args.f90"
    ...
end subroutine Sub_a
```

```fortran
! contents of file sub_a_args.f90
complex, intent (out) :: arg_1
real, intent (in), optional :: arg_2
```

The module making the interface available would look like this:

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (arg_1, arg_2)
            include "sub_a_args.f90"
        end subroutine Sub_a
        ... additional blocks for other procedures
    end interface
end module Interface_mod
```

### 9.3 Submodules

Modules are the fundamental feature of modern Fortran for grouping highly related definitions, globally available variables, and procedures. However, problems occur in large applications because there is not a clean split between the interface the module defines for the outside world, and the internal implementation of that interface.

One problem is that of “compilation cascade,” whereby changes in a low-level module that did not affect the interfaces to its procedures trigger an unnecessary recompilation of many program units that depend on that module’s interface. The change could be as small as fixing a typographical error in a comment line, yet massive recompilation could occur.

A second problem is that it is sometimes desirable to distribute the interface in source form, yet maintain the actual procedural code separately as external procedures. In this case, interface blocks are defined for the procedures. The problem here is that there is no linkage between the interface blocks and the actual procedures. The interface is therefore defined in at least two places. The developers must vigilantly keep multiple files in sync, or possibly use include files in some manner (see Section 9.2).

The ISO/IEC Technical Report TR 17667, Enhanced Module Facilities (see Reference [32]) addressed the issue by developing “submodules.” This TR is incorporated as part of Fortran 2008. Submodules provide a method for cleanly separating the interfaces of module procedures from their implementation.

- 124. Use submodules to separate the interfaces of module procedures from their implementations. Specify the interface in the parent module only.

Here is a module that defines a data type vector.t, and an interface block to define a function for that type: It is followed by a submodule that contains the actual implementation of the function Comp.components:

```fortran
module Vector_mod
implicit none
private
public :: Comp.components , UNIT.VECTORS, vector.t

type , public :: vector.t
real , dimension(3) :: origin = 0.0, &
dir.cos = [1.0, 0.0, 0.0], vec.len = 0.0
end type vector.t

interface
function Comp.components (this) result (ret.vals)
import :: vector.t
implicit none
type (vector.t), intent (in) :: this
real :: ret.vals(3)
end function Comp.components
end interface

type (vector.t), parameter, dimension(3) :: &
UNIT.VECTORS = &
[vector.t (vec.len=1.0), &
vector.t (dir.cos=[0.0, 1.0, 0.0], vec.len=1.0), &
vector.t (dir.cos=[0.0, 0.0, 1.0], vec.len=1.0)]
end module Vector_mod
```
