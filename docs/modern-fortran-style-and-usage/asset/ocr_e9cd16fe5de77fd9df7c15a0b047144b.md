```
allocate (data_list.t :: this%next, &
stat=alloc_stat)
if (alloc_stat /= 0) then
i_am_last = true.
exit routine
end if
call Read_worker (this%next, unit_num, i_am_last)
if (i_am_last) then
deallocate (this%next, stat=alloc_stat)
this%next => null ()
end if
! (F2008 Alternative : end block routine statement)
end do routine
end subroutine Read_worker
```

You do not need a separate copy for each instance of data.string : Once it is assigned to this%data.string, it is no longer needed. Only the copy current to a particular call in the chain of recursive calls is required, and this is accomplished by giving it the save attribute. Also, a flag is passed from the final instance of the procedure to the next previous invocation to allow deallocation of the node with no data attached to it. Note that the stat = option is used in all references to the allocate and deallocate statements. In the first two instances, the program performs an allocation problem as if the read statement had returned a nonzero reply in the iostat = option, thereby terminating the recursion. In the last case, the recursion has terminated; the stat = option is included, but not processed, so the program will not abnormally terminate if there is a problem with deallocation (see Rule 95).

# 67. Take advantage of tail recursion when possible.

As recursion depth increases, the memory used by the active instances can add up to a significant amount. Also, the procedure call mechanism is costlier in time than the branching in a simple do loop. Some compilers can recognize an optimization called “tail recursion,” which allows the generation of an iterative loop, rather than a recursive one.

A tail recursive procedure is one where the only call to itself is the final statement in the procedure. Since no local storage is being modified after the call, it is safe to compile the code as if it has a simple branch to the top of the routine. Each instance reuses the memory allocated by the very first instance.

Here is a tail recursive version of the factorial function. A second argument, current-product is added to keep track of the accumulated product:

```
recursive function Factorial_worker &
(n, current_product) result (ret_value)
integer, intent(in) :: n, current_product
integer :: ret_value
```