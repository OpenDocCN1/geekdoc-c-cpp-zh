![](bbox=[0.15, 0.11, 0.85, 0.31])

Figure 4.2 Pascal's triangle.

![](bbox=[0.18, 0.39, 0.82, 0.51])

Figure 4.3 Decomposition and recovery of a row of Pascal's triangle.

# Listing 4.16 Function that generates the n-th row of Pascal's triangle.

```
def pascal(n):
    if n == 0:
        return [1]
    else:
        row = [1]
        previous_row = pascal(n - 1)
        for i in range(len(previous_row) - 1):
            row.append(previous_row[i] + previous_row[i + 1])
        row.append(1)
        return row
```

([1, 1]). However, since all of the rows for n > 0 begin and end with a 1, these elements can be incorporated in the recursive case by default. Thus, in this scenario a special base case for n = 1 would be unnecessary. In particular, in the recursive case we assume that we know the solution to the subproblem, which allows us to compute every element