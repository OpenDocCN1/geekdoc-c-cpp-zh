```
! Set up the random number generator on each image.
! Initialize the seed to the image number.
! Wait until all the initial values have been set
! before proceeding.
call random_seed (size=seed.size)

! asterisk must be specified.
allocate (integer :: seed_values(seed.size)[*], &
          stat=alloc_stat)

! color must be specified.
seed_values(:) = image.number
call random_seed (put=seed_values)
call random_number (random.mine)
random.mine = random.mine * image.number
sync all

! Set the higher neighbor to this images random
! number: (2 <- 1; 3 <-2; ... 1 <- 4).
! This accomplishes both the send and receive of the
! MPI program.
neighbor = mod (image.number, number_of.images) + 1
random.neighbor[neighbor] = random.mine

! Print the results in image order after all the
! images have reached this point.
sync all
do i, 1, number.of.images
   if (i == image.number) then
      write (OUTPUT.UNIT, "(A, 10, 2(A, G14.7))") &
           "image: ", image.number, " : original no.: ", &
           random.mine, " , neighbors no.: ", &
           random.neighbor
   flush (OUTPUT.UNIT)
   end if
   sync all
end do
end program Coarray.random
```

Here is the output using four images:

```
the number of images is 4
im1: orig. no.: 0.3920868E-06, neighbors no.: 0.1568347E-05
im2: orig. no.: 0.7841736E-06, neighbors no.: 0.3920868E-06
im3: orig. no.: 0.1176260E-05, neighbors no.: 0.7841736E-06
im4: orig. no.: 0.1568347E-05, neighbors no.: 0.1176260E-05
```