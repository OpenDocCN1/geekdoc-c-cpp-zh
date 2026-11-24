# The switch Statement

General Format:

```
switch ( expression )
{
    case constant_1:
        programStatement
        programStatement
        ...
        break;
    case constant_2:
        programStatement
        programStatement
        break;
    ...
    case constant_n:
        programStatement
        programStatement
        ...
        break;
    default:
        programStatement
        programStatement
        break;
}
```

expression is evaluated and compared against the constant expression values constant_1, constant_2, ..., constant_n. If the value of expression matches one of these case values, the program statements that immediately follow are executed. If no case value matches the value of expression, the default case, if included, is executed. If the default case is not included, no statements contained in the switch are executed.
The result of the evaluation of expression must be of integral type, and no two cases can have the same value. Omitting the break statement from a particular case causes execution to continue into the next case.

# The while Statement

General Format:

```
while ( expression )
    programStatement
```

programStatement is executed as long as the value of expression is nonzero. Because expression is evaluated each time before the execution of programStatement, programStatement might never be executed.