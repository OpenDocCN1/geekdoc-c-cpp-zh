```
integer :: i

do i = 1, size (a)
    b(i) = a(i) + 42.0
    d(i) = a(i) - 42.0 ! updates module scope data
end do
end subroutine Compute.42
end module Compute.mod
```

```
program Main
    use Compute.mod, only : d, Compute.42
    implicit none

    real , allocatable :: b(:)
    ...
    ! ILLEGAL
    call Compute.42 (a=d, b=b)
    ...
end program Main
```

If you require that the integrity of particular variables be rigorously preserved during program execution, the volatile attribute may be used. The standard states that an object possessing this attribute may be referenced, defined, or become undefined, by means not specified by the program. When confronted with an object having this attribute, the compiler should generate code that guarantees its value and state. Such a requirement could possibly arise, for example, in the situation in which a shared-memory parallel processing construct depends on the memory references to take place in a coherent fashion between threads.

```
subroutine Spin_wait (shared_lock)
    integer , volatile :: shared_lock

    ! Loop until some other process changes the lock
    ! value.
    do
        if (shared_lock) exit
    end do
end subroutine Spin_wait
```

In this example, if volatile were not used, there are several optimizations a compiler might perform that would render the code problematic.

The volatile attribute is often stronger needed because it accommodates situations not defined by the Fortran standard. Most likely its use will decrease the speed of the program. The target and asynchronous attributes cover cases that are defined within the standard. Because they cover defined cases, they