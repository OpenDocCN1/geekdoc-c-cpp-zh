# Algorithm 4.4: CYK algorithm.

```
Data: A context-free grammar G = < Sigma, V, R, N_1 > in quadratic normal form, with
V = (N_1, N_2, ..., N_|V|), a string x = a_1 a_2 ... a_n.
Result: CYK[i][j][k] = true <-> a_j ... a_k in L(G, N_i).
for k in [|x|] do
  for j in [k] do
    for i in [|V|] do CYK[i][j][k] <- false
    end
  end
end
for j in [|x|] do
  for i in [|V|] do
    if (N_i, a_j) in R then CYK[i][j][j] <- true
    end
  end
end
for m : 1 <= m <= |x| - 1 do
  for j : 1 <= j <= |x| - m do
    for k : j <= k < j + m do
      for (N_i, N_{i_2} N_{i_3}) in R do
        if CYK[i_2][j][k] /\ CYK[i_3][k+1][j+m] then
          CYK[i][j][j+m] <- true
        end
      end
    end
  end
end
end
return CYK[1][1][|x|]
```

We do not provide the classical proofs here but comment upon their meaning for the problem of inferring or learning grammars. The fact that the equivalence problem is undecidable means that the shortest string separating two context-free grammars is of unbounded length; if not we would only have to check strings of length at most the bound and thus be able to decide equivalence. This in turn means that when intending to learn one grammar (and not the other) from only short strings, we are facing a problem: we can be sure not to encounter a small significant string in a reasonable sized learning sample. Let us call this the curse of expansiveness, which can be illustrated through the following example:

Example 4.2.2 Let G_n = < {a}, {N_i : i <= n}, R_n, N_1 > with, for each i < n, the following rule in R_n: N_i -> N_{i+1}N_{i+1}. We also have the rule N_n -> a.