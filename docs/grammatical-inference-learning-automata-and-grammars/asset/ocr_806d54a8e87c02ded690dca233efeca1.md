# Algorithm 13.4: LSTAR-CLOSE.

```
Input: a table (STA, EXP, OT)
Output: table (STA, EXP, OT) updated
for s ∈ BLUE such that ∀u ∈ RED OT[s] ≠ OT[u] do
  RED ← RED ∪ {s};
  Blue ← Blue \ {s};
  for a ∈ Σ do Blue ← Blue ∪ {s · a};
  for u, e ∈ Σ* such that OT[u][e] is a hole do OT[u][e] ← MQ(ue)
end
return (STA, EXP, OT)
```

# Algorithm 13.5: LSTAR-CONSISTENT.

```
Input: a table (STA, EXP, OT)
Output: table (STA, EXP, OT) updated
find s1, s2 ∈ RED, a ∈ Σ and e ∈ EXP such that OT[s1] = OT[s2] and
OT[s1 · a][e] ≠ OT[s2 · a][e];
EXP ← EXP ∪ {a · e};
for u, e ∈ Σ* such that OT[u][e] is a hole do OT[u][e] ← MQ(ue);
return (STA, EXP, OT)
```

# Algorithm 13.6: LSTAR-USEEQ.

```
Input: a table (STA, EXP, OT), string Answer
Output: table (STA, EXP, OT) updated
for p ∈ PREF(Answer) do
  Red ← Red ∪ {p};
  for a ∈ Σ ∪ pa ∉ PREF(Answer) do Blue ← Blue ∪ {pa}
end
for u, e ∈ Σ* such that OT[u][e] is a hole do OT[u][e] ← MQ(ue);
return (STA, EXP, OT)
```

# 13.2.2 Proof of the algorithm

The algorithm LSTAR clearly terminates. Since every regular language admits a unique minimal DFA, let us suppose, without loss of generality, that the target is this minimum DFA with n states. But since any DFA consistent with a table has at least as many states