```
contains
subroutine GetLUN (lun , io.stat)
    integer, intent (out) :: lun
    integer, intent (out) :: io.stat

    integer :: i
    logical :: is.open

    ! Preset error condition.
    io.stat = PRESET_ERROR
    lun = NO.UNIT
    do, i=LLOWER, L.UPPER
        inquire (unit=i, opened=is.open)
        if (.not. is.open) exit
    end do

    if (i <= L.UPPER) then
        ! Found an unused unit.
        io.stat = 0
        lun = i
    end if

end subroutine GetLUN
end module Lun_mod
```

In applications where many unit numbers are opened and closed, or in the case of a library routine that might be mixed with any number of applications, it may be better to develop a routine to dole out unit numbers on an as-needed basis. Before an `open` statement, a routine can be called to search a range of unit numbers for one that is currently unused. The `inquire` statement may be used for this purpose. Subroutine `GetLUN` in the previous module performs this task.

This code had two potential problems: The named constants may need to be adjusted for different processors; and the `GetLUN` is not atomic and could fail in a concurrent programming environment such as OpenMP.

To at least partially fix the latter problem, the `GetLUN` procedure would need to remember which unit numbers it has doled out, perhaps via a private array at module scope. A companion `Free.LUN` routine would need to be used to mark the unit number as unused after a `close` statement was used.

To avoid these problems altogether, Fortran 2008 allows an `open` statement to issue a unique unit number and return it for use in later I/O statements such as `read` and `write`. This capability is specified via the `newunit` specifier. The unit number returned has a negative value, so as to not conflict with user-defined unit numbers, which must, by the standard, be nonnegative integers.

```
open (newunit=elev_unit, file='elevation_data.txt', ....)
read (unit=elev_unit, iostat=ierr) elevations
```