Here is an example. A loop is established that will step by increments through a range of values and a function is called at each iteration.

```
function Func_call (delta, initial_val, final_val) &
    result (ret_val)
    real, intent(in) :: delta, initial_val, final_val
    real :: ret_val

    real (kind (initial_val)) :: tmp_val
    real, allocatable :: dat_ary(:), reduct.dat(:)
    integer :: i_stp

tmp_val = initial_val
i_stp = 1
do
    if (tmp_val > final_val) then
        exit
    else
        call Calc.val (tmp_val, dat_ary, reduct.dat(i_stp))
    end if
    i_stp = i_stp + 1
    tmp_val = tmp_val + delta
end do
ret_val = tmp_val
end function Func_call
```

where the interface to subroutine Calc_val is:

```
interface
    subroutine Calc_val (comp.value, dat_ary, return_val)
        real, intent (in) :: comp.value
        real, intent (in out) :: dat_ary(:)
        real, intent (out) :: return_val
    end subroutine
end interface
```

The problem with this code is that the value of the variable tmp_val accumulate a rounding error as the iterations proceed. Here is code that avoids the problem by eliminating the summation:

```
i.stp = 1
do
    tmp_val = initial.val + (i.stp - 1) * delta
    if (tmp_val > final.val) then
        exit
    else
        call Calc.val (tmp_val, dat_ary, reduct.dat(i.stp))
    end if
    i.stp = i.stp + 1
end do
```