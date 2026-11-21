The previous example illustrates that in larger programs where integer variables containing Hollerith data are being passed between procedures, such as through argument lists or common blocks, interfaces are being changed. Because of this, a stepwise approach must be made to code conversion. It is recommended that all procedures first be placed into modules, and common blocks converted to module form (see Rule 183). Then, as variables are converted to character, the compiler will quickly be able to find any problem areas when checking subprocedure interfaces.

# 196. Replace Hollerith, H, edit descriptors with quoted strings.

Prior to Fortran 77, the H edit descriptor was the only method to describe character strings. Here's an example in a format statement:

```
WRITE (6, 10100) ATOM
10100 FORMAT (5X, 5HATOM.. 1X, A4, A2)
```

This technique was already declared an obsolescent feature in FORTRAN 77, and the H format descriptor has been a deleted feature starting with Fortran 95. Use either single or double apostrophes as the descriptor for character strings.

```
write ( *, " (5x, 2a)" ) 'Atom: ' , atom
```

# 197. Do not branch to an end if statement from outside its block.

The following code, with the branch to a labeled end if statement, was permitted in Fortran 77:

```
IF (SHADE) THEN
...
IF (HIDDEN (X, Y)) GO TO 100
GO TO 50
END IF
50 IF (XMIN .LE. X .AND. X .LE. XMAX) THEN
IF (YMIN .LE. Y .AND. Y .LE. YMAX)
+ CALL SHADING (X, Y)
100 END IF
```

You can easily replace this by adding a labeled continue statement immediately after the end if and branching to it instead (see also Rule 100).

This technique was declared obsolete in Fortran 90, and further downgraded to a deleted feature beginning with Fortran 95.

# 198. Replace nonblock do constructs with block versions.

A nonblock do construct is a do construct that either shares a terminal statement with another do construct or terminates in an action statement instead of in a continue statement. Here are two examples, one of each type: