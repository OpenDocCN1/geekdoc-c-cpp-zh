In object-oriented code (see Chapter 11) this rule is even more applicable. Here a new type pt3d.t extends type pt2d.t

```
type , public , extends(pt2d.t) :: pt3d.t
   real :: z
end type pt3d.t
```

In code where the variable this is one of type pt3d.t, you can easily have code that is calling the type-bound binding Get of type pt2d.t that looks like this:

```
coords = this%pt2d.t%Get ()
```

This is especially confusing. The entity this is a variable of type pt3d.t; because type pt3d.t is extended from type pt2d.t, the entity pt2d.t is a component of this; and Get is a type-bound procedure. Even if this is used only once, the following nomenclature makes the code clearer:

```
associate (comp.2d => this%pt2d.t)
   coords = comp.2d%Get ()
end associate
```

The following code snippet, taken from a program manipulating pieces on a chess board, uses the associate construct advantageously:

```
comp.assoc: associate (row => this%row, &
   column => this%column, &
   if (row == test.row) then
      return.value = .true.
   else
      ! test diagonals.
      column_difference = test.column - column
      if (. (row + column_difference == test.row) &
         .or. (row - column_difference == test.row) ) &
         return.value = .true.
      end if
      ! this queen cannot attack a queen at test.row /
      ! test.column; investigate if its neighbor can.
      if (.not. return.value) then
         neighbor_pointer => this%neighbor
         if ( .associated (neighbor.pointer) ) &
            return.value = neighbor_pointer% &
               Can_attack (test.row , test.column)
      end if
   end associate comp.assoc
```

In the standard, the specification for the aliasing is

```
associate-name=>selector
```