# Syntax:

```
IFC(logical-expression, when-true, when-false <,when-missing>)
```

logical-expression is a numeric value.

when-true is a character value that is returned by the function when the logical-expression is true.

when-false is a character value that is returned by the function when the logical-expression is false.

when-missing is a character value that is returned by the function when the logical-expression is a missing value.

# Examples

For these examples, SCORE1 = 95, SCORE2 = 60, N1 = "Great", N2 = "Not Great".

| Function | Returns |
|---|---|
| IFC(SCORE1>85,N1,N2) | "Great" |
| IFC(SCORE2>85,N1,N2) | "Not Great" |
| IFC(1,"ABC","DEF") | "ABC" |
| IFC(.,"ABC","DEF","GHI") | "GHI" |

# Program 1.59: Using the IFC function to select a character value, based on the value of a logical expression

```
***Primary function: IFC;

data testscore;
    length Category $ 9;
    input Name : $10. Score;
    if not missing(Score) then
        Category = ifc(Score ge 90, 'Excellent','Below 90');
datalines;
Ron 99
Mike 78
Susan .
```