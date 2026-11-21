support it. If the previous code was in a file called NODECOM.COM, you would see statements such as this in program units:

```
INCLUDE 'NODECOM.COM'
```

Blank common was indicated by either two consecutive forward slashes (//) or by no slashes:

```
COMMON // A, B, D
...
COMMON A, B, D
```

Starting with Fortran 90, all common blocks should be replaced with modules. The following is a module equivalent for the data in COMMON block NODES. You access this module in every program unit that requires access to the variables with the use statement.

```
module node_common_mod
implicit none

integer , parameter :: NNODES = 100
integer , parameter :: WORKPREC = &
selected_real_kind (15, 307)
integer , save :: node_id (NNODES)
real (WORKPREC), save :: d_pos (NNODES)
end module node_common_mod
```

If you are charged with updating an old program containing common blocks, the first step is to ensure that all occurrences of each common block are the same in every program unit. To accomplish that, place each common block in a separate file, remove all cases where common blocks are explicitly entered in the code and replace all such cases with include statements. Recognizing that common blocks may be placed inside modules, the next step is to copy each named common block into its own module. Then use this module in every program unit where the common block is used and eliminate the corresponding include statement.

```
module node_common_mod
implicit none

INTEGER NNODES
PARAMETER (NNODES = 100)
DOUBLE PRECISION D_POS(NNODES)
INTEGER NODE_ID(NNODES)
COMMON /NODES/ D_POS, NODE_ID
SAVE /NODES/
end module node_common_mod
```

The final steps are to remove the common and save statements from the module and then to rewrite the code as shown previously.