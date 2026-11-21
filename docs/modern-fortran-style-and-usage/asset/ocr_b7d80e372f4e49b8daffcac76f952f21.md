```
type (lens_t) :: lens
type (ray_t), allocatable :: rays(:, :)
real (WORKING.PREC) :: irradiance, total_irradiance
integer :: i.row, j.col

! ... code to allocate rays.

!$omp parallel do default (none) &
!$omp shared (rays) &
!$omp private (i.row, j.col, irradiance) &
!$omp reduction (+: total_irradiance)

total.irradiance = 0.0WORKING.PREC
row.loop: do j.col = 1, size (rays, dim = 2)
col.loop: do i.row = 1, size (rays, dim = 1)
call Trace.ray (lens = rays (i.row, j.col), &
irradiance)
total_irradiance = total_irradiance + irradiance
end do col.loop
end do row.loop

!$omp end parallel do
```

where the interface to subroutine Trace.ray is:

```
pure subroutine Trace.ray (lens, ray, irradiance)
type (lens_t), intent (in) :: lens
type (ray_t), intent (in) :: ray
real (WORKING.PREC), intent (out) :: irradiance
end subroutine Trace.ray
```

The parallel do directive indicates the beginning of a section of code that can be executed in parallel by a team of threads; the end parallel do directive terminates it. In the parallel do directive, the clause default (none) indicates that the user must explicitly state the visibility of variables within the parallel region. By default, all variables in the section can be shared by the threads, which is not recommended (see Rule 162). The shared (rays) clause indicates data that is shared between the threads; that is, there is only one copy of the data. The clause private (i.row, j.col, irradiance) indicates those not shared; each thread has a private copy. And the reduction (+: total_irradiance) clause indicates that this is a summation and that the variable total_irradiance will store the sum.

The compiler, when the appropriate OpenMP compilation flag is set, can generate code to compile this to execute in parallel on multiple processing units. Note that the subroutine Trace.ray is pure, indicating that no side effects will occur during its execution. This characteristic is essential for creating parallel programs that execute correctly.