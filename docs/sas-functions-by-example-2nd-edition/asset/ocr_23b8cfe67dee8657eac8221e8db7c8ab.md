```
Listing of data set EXECUTE
x
2
3
4
7
6
5
```

# Function: SYMGET

Purpose: To obtain the value of a macro variable during DATA step execution.

Syntax: SYMGET (character-value)
character-value is a character literal in quotation marks, the name of
a SAS character variable, or a character expression that the DATA step
resolves to the name of a macro variable.

Note: You do not include the ampersand (&) as part of this argument.

# Examples

For these examples, the statement %LET M = Monday was submitted in open code. Also,
the statement CHARVAR = "M"; was part of the DATA step.

| Function | Returns |
|---|---|
| SYMGET ( 'M' ) | Monday |
| SYMGET (CHARVAR) | Monday |