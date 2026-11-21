```
```fortran
pure function Compute_vorticity (this) &
   result (ret.val)
   type (element_t), intent (in) :: this
   real (WORKING_PREC) :: ret.val
   ...
end function Compute_vorticity
end subroutine Compute_drag_vector
end module Element_mod
```
```

# 10. Indent the block of code statements within all control constructs.

Structured control constructs comprise an initial and a terminal statement between which is a block of executable statements. Some may also include intermediate statements with statements following them. They may include the do, if, select case, select type, associate, and forall constructs. In Fortran 2008, the interior of the block construct may also be indented. Align the statements that define the bounds of the block and indent the interior statements:

```
```fortran
i.code = bisect.first_entry
try_bisect: do i = 1, MAX_ITERS
   call Bisect (z, zst, zf, i.code)
   x = z
   if (i.code == BISECT_EVAL_REQD) then
      if (func1 (x) > 0.0) then
         i.code = BISECT_POS_EVAL
      else
         i.code = BISECT_NEG_EVAL
      end if
   else if try_bisect
      exit
   end if
   end do try_bisect
```
```

```
```fortran
type (element_t) :: elems(:, :)
...
```
```

```
```fortran
hilite : where (Get.temp (elems) >= melt_pt)
   call Highlight (elems, RED)
else where (Get.temp (elems) >= plastic_pt) hilite
   call Highlight (elems, MAGENTA)
else where hilite
   call Highlight (elems, GREEN)
end where hilite
```
```

```
```fortran
choose_shape : select case (shape)
case (SHP_CIRCLE) choose_shape
   x.dist = 2.0 * dimensions(1)
```
```