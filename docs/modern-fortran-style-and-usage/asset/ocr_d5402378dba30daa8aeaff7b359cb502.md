```
! Purpose: determine the next point at which a function should be evaluated by bisecting xN and xP.
```

```
! Author: N. S. Clerman, Dec. 1983
```

```
! Revisions:
! 1) N. S. Clerman, Nov. 1984: error logging added
! 2) C. R. Crawford, June 1987: add arguments
! max.tries and zeroCrit. save i. Add the necessary
! code.
```

```
! Release: 52.4.3.int
```

```
! Line wrapped because of space limitations. CVS will write it on one line.
```

```
! File Version: $Id: Bisect.f90,v 1.26 2008/12/22 03:01:42 clerman Exp $
```

```
! Args:
! x - on input: the current point at which the function was evaluated.
!     on output: the next point at which the function should be evaluated.
! xP,xN - x-values where the function is positive and negative, respectively. set to x on entry based on the value of mode.
! mode - control value
!     on input:
!     mode = BISECT.FIRST.ENTRY
!     mode = BISECT.NEG.EVAL
!     - the function at x was negative.
!     mode = BISECT.POS.EVAL
!     - the function at x was positive.
!     on output:
!     mode = BISECT.FAILS
!     - max. number of iterations exceeded.
!     mode = BISECT.EVAL.REQD
!     - evaluate function at x.
```