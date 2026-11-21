and the main program Arg_par_test is rewritten:

```
program Arg_par_test
   use FFT_mod, only : DIR.FORWARD, DIR.REVERSE, FFT_1d
   implicit none

   integer, parameter :: ARR.SIZ = 3, &
                        WORKSPACE.SIZE = 300

   complex :: dat.arr(ARR.SIZ)
   real    :: work.space(WORKSPACE.SIZE)
   integer :: call.stat

   dat.arr = [(2.0, 3.0), (3.0, 4.0), (4.0, 5.0)]
   call FFT_1d (dat.arr, DIR.FORWARD, work.space, &
                call.stat)
end program Arg_par_test
```

Any call to subroutine FFT_1d whose second actual argument is not one of the named constants made available in the use statement will be flagged by the compiler as an error instead of requiring detection at runtime (see also *Cmnt-1 in program Type.bound.demo, Listing A.1).

# 6.5 Recursive Procedure Design

Recursive procedures (see Reference [66]) are analogous to mathematical induction. In mathematical induction, the result for a simple-to-specify initial case is defined. Then, for a larger problem, a rule is then defined to break the problem into two portions – a simple case, and a smaller remaining problem. The latter rule is repeatedly applied until the end of the problem has been reached.

In a recursive procedure, steps similar to mathematical induction are followed; however, steps also can be applied in reverse. The rule can be repeatedly applied until the simple end case is found, and additional steps can be performed as the procedure unwinds itself.

When using data structures that are more complicated than simple arrays, such as lists and trees, it is common to use recursion to walk through the structure while processing the elements. Clarity can be achieved by abstracting away some of the local data management and focusing on the steps needed to solve the problem (see *Cmnt-1 in Program Unlimited.demo in Listing A.2).

+   65. Write recursive procedures so they have a beginning, a middle, and an end.

The following code illustrates one way to write a simple factorial function. The function Factorial provides the public interface to the caller, and performs