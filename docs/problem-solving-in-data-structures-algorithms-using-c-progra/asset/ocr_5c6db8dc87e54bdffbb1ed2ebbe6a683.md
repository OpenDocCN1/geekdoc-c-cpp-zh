give change of a certain amount of 40 paisa.

We can make a solution by repeatedly choosing a coin ≤ to the current amount, resulting in a new repeated amount. The greedy solution always choose the largest coin value possible.
For 40 paisa: {25, 10, and 5}

This is how billions of people around the globe do change every day. That is an approximate solution of the problem. But this is not the optimal way, the optimal solution for the above problem is {20, 20}

Step (I): Characterize the structure of a coin-change solution.
Define C [j] to be the minimum number of coins we need to make a change for j cents.

If we knew that an optimal solution for the problem of making change for j cents used a coin of Denomination di, we would have:
C[j] = 1+C[j - di]

Strepp (II): Recursively defines the value of an optimal solution.

```
c[j] = {
    infinite if j < 0
    0 if j = 0
    { 1 + min(c[j - di]) 1 ≤ i ≤ k if j ≥ 1
}
```

Step (III): Compute values in a bottom-up fashion.

```
Algorithm CoinExchange(n, d[], k)
C[0] = 0
for j = 1 to n do
    C[j] = infinite
    for i = 1 to k do
        if j < di and 1+C[j - di] < C[j] then
            C[j] = 1+C[j - di]
return C
```

Complexity: O(nk)