# Algorithm 14.3: MDL.

```
Input: S+ function CHOOSE
Output: A = (Σ, Q, q0, FA, FR, δ)
A ← Build-PTA(S+);
R ← {qr};
current-score ← ∞;
BLUE ← {qa : a ∈ Σ and S+ ∩ A* ≠ ∅};
while BLUE ≠ ∅ do
  qb ← CHOOSE(BLUE);
  BLUE ← BLUE \ {qb};
  if ∃qr ∈ RED : sc(MERGE(qr, qb, A), S+)<current_score then
    A ← MERGE(qr, qb, A);
    current_score ← sc(A,S+)
  else
    A ← PROMOTE(qb, A)
  end
end
for qr ∈ RED do
  if L(Aqr) ∩ S+ ≠ ∅ then FA ← FA ∪ {qr}
end
return A
```

Let us define the score of an automaton as the number of states of the DFA multiplied by the size of the alphabet. This is of course questionable, and should only be considered for a first approach; since this size is supposed to be compared with the size of the data, it is essential that its size is fairly computed. Ideally, the size should be that of the smallest Turing machine whose output is the automaton...

Then, given a string w and a DFA A, we can encode the string depending on the number of choices we have at each stage. For example, using the arguments discussed above for the automata from Figure 14.7, we just have to encode a string by the numbers of its choices every time a choice has to be made. We therefore associate with each state of A the value ch(q) = log (|{a ∈ Σ : δ(q, a) is defined}|) if q ∉ FA. If q ∈ FA then ch(q) = log (1 + |{a ∈ Σ : δ(q, a) is defined}|), since one more choice is possible. The value ch corresponds to the size of the encoding of the choices a parser would have in that state. So in the automaton 14.7(b), we have ch(q1) = log 2, ch(q3) = ch(qab) = ch(qaba) = log 1 = 0. The fact that no cost is counted corresponds to the idea that no choice has to be made and is also consistent with log 1 = 0.

From this we define the associated value ch(w) = ch(q1,w) which determines the size of the encoding of the path followed to parse string w, which depends on the recursive definition: ch(q, λ) = ch(qr) and ch(q, a · w) = ch(q) + ch(δA(q, a), w).