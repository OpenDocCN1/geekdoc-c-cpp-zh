```
module Trig_function_mod
implicit none
private
type, public :: trig_state.t
   real, allocatable :: data.table(:)
contains
   procedure :: Init => Trig_function.init
   procedure :: Compute => Trig.compute
end type trig_state.t
contains
subroutine Trig_function.init (this, data.file)
   class(trig_state.t), intent(in out) :: this
   character(*), intent(in) :: data_file

   integer :: alloc.stat

   if (allocated (this%data.table)) &
      deallocate (this%data.table, stat=alloc.stat)
   ... ! Initialize data.table from the file
end subroutine Trig_function.init

pure function Trig_compute (this, arg) &
   result (ret.values)
   class(trig_state.t), intent(in) :: this
   real, intent(in) :: arg(:)
   real :: ret.values(size(arg))
   ...
end function Trig_compute

end module trig_function_mod
```

The caller of this code would need a trig-state.t object for each case that it needs to keep track of. Each object may be initialized with its own state as needed. Type-bound procedure names are used to simplify the calls (see Section 11.3).

```
type (trig_state.t) :: trig_1, trig_2
   real, dimension(:) :: a, b, r, s

call trig_1%Init (data.file='data1.dat')
call trig_2%Init (data.file='data2.dat')

r = trig_1%Compute (a)
s = trig_2%Compute (b)
```