```
d = 0.0
a = Divide.DP (b, d, 0.0_DP)
```

A few comments about this function are in order: Two named constants in module IEEE_exceptions are used. The constant IEEE_USUAL is the array of three of the exceptions: [IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID]. Similarly the named constant IEEE_ALL is the array [IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID, IEEE_UNDERFLOW, IEEE_INEXACT].

The correct functioning of this function depends on several conditions being met. It assumes that the halting mode has been turned off for all the exceptions; otherwise, the program would halt when one occurs. This could have been done when the program was started by making the following call for each exception flag using the named parameter OFF defined in the previous module IEEE_Params.

```
call IEEE_set_halting_mode (FLAG, OFF)
```

This call has to be made for each exception flag separately because this subroutine is not elemental. For a program that will be built using many different Fortran processors, which may possess varying degrees of support for floating-point exception handling, support of halting control should first be checked by calls to the following pure function:

```
IEEE_support_halting (FLAG)
```

There is a similar requirement to check if the exception is supported; this is done by calls to this aforementioned pure function:

```
IEEE_support_flag (FLAG[, X])
```

The procedure Divide.DP, as previously written, assumes all these necessary conditions exist. In this manner it can execute quickly, if the division doesn't raise an exception, the division is carried out and only the exception flags need to be checked before control is returned to the calling procedure. A more general but time-consuming procedure would include calls to IEEE_support_data_type (x) and, if it returns .true. , calls to IEEE_support_halting (FLAG) for the three exceptions being checked. If any of these calls returned .false. , alternative code (not shown) would be executed to trap a potential exception before it occurs.

Note that the function IEEE_set_flag is not called on entry to the procedure to set the flags quiet. It is conceivable that one or more might have been signaling in the calling procedure when Divide.DP was referenced. The standard specifies that signaling flags will be set quiet on entry to all procedures. On return, the flags that were signaling on entry will be reset tosignaling; any