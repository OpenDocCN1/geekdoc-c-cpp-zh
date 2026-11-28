
### 5.3.3.4 Declaration Statements

If *stmt* is a declaration statement without initializers, then *v* has the same definite assignment state at the end point of *stmt* as at the beginning of *stmt*.

If *stmt* is a declaration statement with initializers, then the definite assignment state for *v* is determined as if *stmt* were a statement list, with one assignment statement for each declaration with an initializer (in the order of declaration).

### 5.3.3.5 *if* Statements

For an **if** statement *stmt* of the form:

```
if ( expr ) then-stmt else else-stmt
```

*v* has the same definite assignment state at the beginning of *expr* as at the beginning of *stmt*.

If *v* is definitely assigned at the end of *expr*, then it is definitely assigned on the control flow transfer to *then-stmt* and to either *else-stmt* or to the end point of *stmt* if there is no *else* clause.

If *v* has the state "definitely assigned after true expression" at the end of *expr*, then it is definitely assigned on the control flow transfer to *then-stmt*, and not definitely assigned on the control flow transfer to either *else-stmt* or to the end point of *stmt* if there is no *else* clause.

If *v* has the state "definitely assigned after false expression" at the end of *expr*, then it is definitely assigned on the control flow transfer to *else-stmt*, and not definitely assigned on the control flow transfer to the end point of *stmt* if and only if it is definitely assigned at the end point of *then-stmt*.

Otherwise, *v* is considered not definitely assigned on the control flow transfer to either *then-stmt* or *else-stmt*, or to the end point of *stmt* if there is no *else* clause.

### 5.3.3.6 *switch* Statements

In a **switch** statement *stmt* with a controlling expression *expr*:

The definite assignment state of *v* at the beginning of *expr* is the same as the state of *v* at the beginning of *stmt*.

The definite assignment state of *v* on the control flow transfer to a reachable **switch** block statement list is the same as the definite assignment state of *v* at the end of *expr*.

> > **ERIC LIPPERT** Unfortunately, in the few cases where it is feasible to switch exhaustively on the entire range of a controlling expression without a default switch label (that is, bool, the byte types, and their corresponding nullable types), definite assignment checking does not take into consideration the possibility that a variable may be definitely assigned at the end of the switch if it is definitely assigned at the end of every switch section. For example:
> >
> > ```
> > int x;
> > bool b = B();
> > switch(b) {
> >     case true : x = 1; break;
> >     case false: x = 2; break;
> > }
> > Console.WriteLine(x); // Error: x is not definitely assigned
> > ```
> >
> > In those rare cases, you can always put an unnecessary default switch label on one of the switch sections to make the definite assignment checker happy.

### 5.3.3.7 while Statements

For a while statement stmt of the form:

```
while ( expr ) while-body
```

- v has the same definite assignment state at the beginning of expr as at the beginning of stmt.
- If v is definitely assigned at the end of expr, then it is definitely assigned on the control flow transfer to while-body and to the end point of stmt.
- If v has the state “definitely assigned after true expression” at the end of expr, then it is definitely assigned on the control flow transfer to while-body, but not definitely assigned at the end point of stmt.
- If v has the state “definitely assigned after false expression” at the end of expr, then it is definitely assigned on the control flow transfer to the end point of stmt, but not definitely assigned on the control flow transfer to while-body.

### 5.3.3.8 do Statements

For a do statement stmt of the form:

```
do do-body while ( expr ) ;
```

- v has the same definite assignment state on the control flow transfer from the beginning of stmt to do-body as at the beginning of stmt.

## 5. Variables

- *v* has the same definite assignment state at the beginning of *expr* as at the end point of *do-body*.

- If *v* is definitely assigned at the end of *expr*, then it is definitely assigned on the control flow transfer to the end point of *stmt*.

- If *v* has the state “definitely assigned after false expression” at the end of *expr*, then it is definitely assigned on the control flow transfer to the end point of *stmt*.

### 5.3.3.9 For Statements

Definite assignment checking for a *for* statement of the form:

```
for ( for-initializer ; for-condition ; for-iterator ) embedded-statement
```

is done as if the statement were written:

```
{
  for-initializer ;
  while ( for-condition ) {
    embedded-statement ;
    for-iterator ;
  }
}
```

If the *for-condition* is omitted from the *for* statement, then evaluation of definite assignment proceeds as if *for-condition* were replaced by *true* in the above expansion.

### 5.3.3.10 break, continue, and goto Statements

The definite assignment state of *v* on the control flow transfer caused by a *break*, *continue*, or *goto* statement is the same as the definite assignment state of *v* at the beginning of the statement.

### 5.3.3.11 throw Statements

For a statement *stmt* of the form:

```
throw expr ;
```

the definite assignment state of *v* at the beginning of *expr* is the same as the definite assignment state of *v* at the beginning of *stmt*.

### 5.3.3.12 return Statements

For a statement *stmt* of the form:

```
return expr ;
```

- The definite assignment state of *v* at the beginning of *expr* is the same as the definite assignment state of *v* at the beginning of *stmt*.
- If *v* is an output parameter, then it must be definitely assigned either
  - After *expr* or
  - At the end of the *finally* block of a *try-finally* or *try-catch-finally* that encloses the *return* statement.
- For a statement *stmt* of the form:
  - return ;

- If *v* is an output parameter, then it must be definitely assigned either
  - Before *stmt* or
  - At the end of the *finally* block of a *try-finally* or *try-catch-finally* that encloses the *return* statement.

### 5.3.3.13 try-catch Statements

> BIL WAGNER Starting here, you see how any of the nonstructured statements (e.g., *throw*, *catch*, *goto*, *finally*) can complicate both the compiler's analysis and your own understanding. Be careful how you use these statements in your regular logic. The *try/finally* statement is a simplified special case, but the general cases can greatly decrease program readability.

For a statement *stmt* of the form:

```
try *try-block*
catch(*...*) *catch-block-1*
...
catch(*...*) *catch-block-n*
```

- The definite assignment state of *v* at the beginning of *try-block* is the same as the definite assignment state of *v* at the beginning of *stmt*.
- The definite assignment state of *v* at the beginning of *catch-block-i* (for any *i*) is the same as the definite assignment state of *v* at the beginning of *stmt*.
- The definite assignment state of *v* at the end point of *stmt* is definitely assigned if (and only if) *v* is definitely assigned at the end point of *try-block* and every *catch-block-i* (for every *i* from 1 to *n*).

## 5. Variables

### 5.3.3.14 *try-finally Statements*

For a *try* statement *stmt* of the form:

```
try try-block finally finally-block
```

- The definite assignment state of *v* at the beginning of *try-block* is the same as the definite assignment state of *v* at the beginning of *stmt*.
- The definite assignment state of *v* at the beginning of *finally-block* is the same as the definite assignment state of *v* at the beginning of *stmt*.
- The definite assignment state of *v* at the end point of *stmt* is definitely assigned if (and only if) at least one of the following is true:
  - *v* is definitely assigned at the end point of *try-block*.
  - *v* is definitely assigned at the end point of *finally-block*.

If a control flow transfer (for example, a *goto* statement) is made that begins within *try-block* and ends outside of *try-block*, then *v* is also considered definitely assigned on that control flow transfer if *v* is definitely assigned at the end point of *finally-block*. (This is not an “only if”. If *v* is definitely assigned for another reason on this control flow transfer, then it is still considered definitely assigned.)

### 5.3.3.15 *try-catch-finally Statements*

Definite assignment analysis for a *try-catch-finally* statement of the form:

```
try try-block
catch(...) catch-block-1
...
catch(...) catch-block-n
finally finally-block
```

is done as if the statement were a *try-finally* statement enclosing a *try-catch* statement:

```
try {
    try try-block
    catch(...) catch-block-1
    ...
    catch(...) catch-block-n
}
finally finally-block
```

The following example demonstrates how the different blocks of a *try* statement (§8.10) affect definite assignment.
