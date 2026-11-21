```
histogram = 0.0
!$omp parallel default(none) &
!$omp& shared(histogram, indices) &
!$omp& private(histo_private, i, temp)

! Build a private histogram in each thread.
histo_private = 0.0
!$omp do
do i=1, size (indices)
    temp = ...
    histo_private(indices(i)) = &
    histo_private(indices(i)) + temp
end do
!$omp end do

!Merge the private histograms into the shared histogram.
!$omp critical
histogram = histogram + histo_private
!$omp end critical
!$omp end parallel
```

It is often possible to arrange computations on shared data such that critical sections or other synchronization directives are not needed at all.

This example is of a parallel do loop that repeatedly calls an FFT library routine, Cfft1d, for each of the columns of the matrix. The FFT routine requires an initialization call to subroutine Cfft1di to set up a coefficient array for the size of the FFT. The coefficient array must be of size N+FFT_FACTOR.MAX, so it is allocatable. Each thread has its own copy of the coefficient array by making it private. The matrix data is shared, but because each iteration of the loop is operating on a different column, critical section locking is not required.

```
subroutine Compute_ffts(matrix, direction)
use fft_mod, only: Cfft1d, Cfft1di

complex, intent(in out) :: matrix(:, :)
integer, intent(in) :: direction

complex, allocatable :: coeff_array(:)
integer :: mat_size, j, alloc_stat

mat_size = size (matrix, dim=1)

!$omp parallel default(none) &
!$omp& shared(matrix, direction, mat_size) &
!$omp& private(coeff_array, j)
```