```
call Intersect (orig, vect, plane, intpnt, return_stat)
select case (return_stat)
case (PARALLEL)
   call Log_error ("Intersect: parallel")
case (NO_INTERSECT)
   call Log_error ("Intersect: no intersect")
case default
   ... normal execution
end select
```

The alternate return feature was first designated an obsolescent feature in Fortran 90, and it remains one in both Fortran 2003 and Fortran 2008.

# 187. Replace arithmetic if statements with case or block if constructs.

The arithmetic if statement specified three different branches for the continuation of program execution. It accomplished this with three statement labels that corresponded to the location to which the program would branch if the value of a numeric expression was less than, was equal to, or was greater than 0.

```
10 IF (INT (x)) 10, 20, 30
   PRINT *, " left hemisphere"
   GO TO 40
20 PRINT *, " near axis"
   GO TO 40
30 PRINT *, " RIGHT HEMISPHERE"
40 CONTINUE
```

Use instead an if –elseif–else–endif or select case construct

```
if (abs (x) < epsilon) then
   print *, "near axis"
else if (x < 0.0) then
   print *, " left hemisphere"
else
   print *, "right hemisphere"
end if
```

The Fortran 90 standard declared the arithmetic if statement an obsolete feature; both the Fortran 2003 and the Fortran 2008 standards continue to do so.

# 188. Replace computed GOTO statements with case constructs.

You could use the computed GOTO statement to branch to different parts of a program according to the value of an integer expression.

```
DO 100 I = 1, NELEMS
   NCOLOR = INT ( ( TEMP(I)/MAXTMP ) * 3.0 ) + 1
```