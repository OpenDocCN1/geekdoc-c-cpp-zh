
![](img/ea7716ce68438c0a4e0a9f5fa8354f08_425_0.png)

Similarly, suppose the macro processor receives the following reference during a macro call:
&macvar

The macro processor will take the following steps:

- 1. The macro processor checks to see whether the macro variable macvar exists in the local symbol table. If so, the macro processor retrieves the value of macvar from the local symbol table. If macvar does not exist in the local table, the macro processor goes on to step 2.
- 2. The macro processor checks to see whether the macro variable macvar exists in the global symbol table. If so, the macro processor retrieves the value of macvar from the global symbol table. If macvar does not exist in the global symbol table, the macro processor goes on to step 3.
- 3. The macro processor returns the tokens to the word scanner. A warning message is written to the SAS log to indicate that the reference was not resolved.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_425_1.png)

> Note: Remember that if the macro processor receives either a %LET statement or a macro variable reference (&macvar) in open code, it will check only the global symbol table for existence of the macro variable. If a macro program is not currently executing, a local symbol table does not currently exist.

## Multiple Local Symbol Tables

Multiple local symbol tables can exist concurrently during macro execution if you have nested macros. That is, if you define a macro program that calls another macro program, and if both macros create local symbol tables, then two local symbol tables will exist while the second macro executes.

## Example

Suppose the following two macros, Outer and Inner, have been compiled. The macro named Outer calls a local macro variable named variX and assigns a value of one to it. Then Outer calls another macro program named Inner. The macro named Inner creates a local macro variable named variY and assigns the value of variX to it.

```
%macro outer;
  %local variX;
  %let variX=one;
%inner
%mend outer;

%macro inner;
  %local variY;
  %let variY=&variX;
%mend inner;
```

We will examine what happens to the symbol tables when you submit the following code:

```
%let variX=zero;
%outer;
```

- 1. The macro processor receives %let variX=zero. It checks the global symbol table for a macro variable named variX. There is none, so the macro processor creates variX and assigns a value of zero to it.

| Global Symbol Table |
|---|
| variX | zero |

- 2. The macro processor receives %outer. The macro processor retrieves the macro Outer from Work.Sasmacr, and begins executing it.

- 3. The macro processor encounters %local variX. It creates a local symbol table. The macro processor creates the macro variable variX in this local table and assigns a null value to it. This does not affect the macro variable variX that is stored in the global symbol table.

| Global Symbol Table |
|---|
| variX | zero |

| Outer Local Symbol Table |
|---|
| variX | |

- 4. The macro processor encounters %let variX=one. The macro processor checks the local symbol table for variX and assigns a value of one to it.

| Global Symbol Table |
|---|
| variX | zero |

| Outer Local Symbol Table |
|---|
| variX | one |

- 5. The macro processor receives %inner. It retrieves the macro Inner from Work.Sasmacr, and begins executing it.

- 6. The macro processor encounters `%local variY;`. It creates a local symbol table. The macro processor creates a macro variable `variY` in this table and assigns a null value to it. There are now two local symbol tables in existence.

| Global Symbol Table | Outer Local Symbol Table | Inner Local Symbol Table |
|---|---|---|
| variX zero | variX one | variY |

- 7. The macro processor encounters `%let variY=&variX;`. It checks the most recently created local table for `variX`. There is no such macro variable in that symbol table, so the macro processor then checks the other local symbol table. It retrieves the value `one` from that symbol table and substitutes the value into the `%LET` statement. Then the macro processor checks the most recently created local symbol table for a macro variable named `variY`. When it finds this macro variable, it assigns the value `one` to it.

| Global Symbol Table | Outer Local Symbol Table | Inner Local Symbol Table |
|---|---|---|
| variX zero | variX one | variY one |

- 8. The `Inner` macro finishes executing, and the local symbol table that was created within this macro is deleted. There is now only one local symbol table in existence.

| Global Symbol Table | Outer Local Symbol Table |
|---|---|
| variX zero | variX one |

- 9. The `Outer` macro finishes executing, and the local symbol table that was created within this macro is deleted. There are now no local symbol tables in existence. The global symbol table has not been changed since `variX` was created and was assigned a value of `zero`.

| Global Symbol Table |
|---|
| variX zero |

As you can see, each macro program in the example above has its own local symbol table that exists as long as the macro executes. When a macro finishes executing, its local symbol table and all of the local macro variables that are contained in that table are erased. The global symbol table and all of the global macro variables that are contained in it remain.

## The MPRINTNEST Option

The MPRINTNEST option allows the macro nesting information to be written to the SAS log in the MPRINT output. This has no effect on the MPRINT output that is sent to an external file.

General form, MPRINTNEST option:
OPTIONS MPRINTNEST | NOMPRINTNEST;
where
MPRINTNEST
specifies that macro nesting information is written in the MPRINT output in the SAS log.
NOMPRINTNEST
specifies that macro nesting information is not written in the MPRINT output in the SAS log.

The setting of the MPRINTNEST option does not imply the setting of MPRINT. You must set both MPRINT and MPRINTNEST in order for output with the nesting information to be written to the SAS log.

## Example

Suppose that you have defined three nested macros, as follows:

```
%macro outer;
  data _null_;
    inner
  run;
%mend outer;
```

```
%macro inner;
  put %innermost;
%mend inner;
```

```
%macro innermost;
  'This is the text of the PUT statement'
%mend innermost;
```

The SAS log below shows the messages that are written when you set both the MPRINT and MPRINTNEST options and submit a call to the Outer macro, as follows:

```
options mprint mprintnest;
%outer
```

## Table 11.10 SAS Log

```
MPRINT(OUTER):   data _null_;
MPRINT(OUTER.INNER):   put
MPRINT(OUTER.INNER.INNERMOST): "This is the text of the PUT statement"
MPRINT(OUTER.INNER): ;
MPRINT(OUTER):   run;

This is the text of the PUT statement
NOTE: DATA statement used (Total process time):
  real time           0.00 seconds
  cpu time            0.00 seconds
```

## The MLOGICNEST Option

The MLOGICNEST option allows the macro nesting information to be displayed in the MLOGIC output in the SAS log. The setting of MLOGICNEST does not affect the output of any currently executing macro.

General form, MLOGICNEST option:

```
OPTIONS MLOGICNEST | NOMLOGICNEST;
```

where

- MLOGICNEST specifies that macro nesting information is written in the MLOGIC output in the SAS log.
- NOMLOGICNEST specifies that macro nesting information is not written in the MLOGIC output in the SAS log.

The setting of MLOGICNEST does not imply the setting of MLOGIC. You must set both MLOGIC and MLOGICNEST in order for output with nesting information to be written to the SAS log.

## Example

Suppose that you have defined three nested macros, as follows:

```
%macro outer;
  %put THIS IS OUTER;
  %inner
%mend outer;

%macro inner;
  %put THIS IS INNER;
  %innermost
%mend inner;

%macro innermost;
  %put THIS IS INNERMOST;
%mend innermost;
```

The SAS log below shows the messages that are written when you set both the MLOGIC and MLOGICNEST options and submit a call to the Outer macro, as follows:

```
options mlogic mlogicnest;
%outer
```
