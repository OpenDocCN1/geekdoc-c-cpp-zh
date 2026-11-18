we simply use an array S of dimension m sets to maintain S(i, j) for 0 <= j <= m - 1 (i.e., S[j] = S(i, j)). Similarly, we use a single set M to maintain M(i, j) (i.e., M = M(i, j)) and an array ID to maintain ID(i, j) (i.e., ID[j] = ID(i, j)).

# Algorithm 1: Approximate string matching under non-overlapping inversion distance.

```
Input: A text t of length n, a pattern p of length m and a positive integer k, where n >= m.
Output: All locations i of t such that the inverted decomposition distance between t[i, i+m-1] and p is less than or equal to k.
1. for j = -1 to m - 1 do /* Initialization */
  S[j] = {e};
  ID[j] = 0;
end for
2. for i = -m + 1 to n - m do
  M = {-1};
  minID = infinity;
  for j = 0 to m - 1 do
    for each s in S[j] do
      if(p[j - |s|] = t(i + j)) then
        S[j] = S[j] U {s.t[i + j]};
      end if
    end if
    if(t[i + j] = p[j] and j - 1 in M) then
      M = M U {j};
      ID[j] = ID[j - 1];
    end if
    if(t[i + j] != p[j]) then
      for each s in S[j] do
        if(j - |s| in M) then
          M = M U {j};
          ID[j] = ID[j - |s|] + 1;
          if(ID[j] < minID) then
            minID = ID[j];
          end if
        end if
      end for
    end for
    ID[j] = minID;
    else
      ID[j] = infinity;
    end if
  end for
  if(ID[m-1] <= k) then
    Output i;
```