**Algorithm 5.4: BACKWARD**
Data: a PFA A = (Σ, Q, I_sp, F_sp, δ_p), a string x = a1 a2 ... an
Result: the probabilities B[0][s] = Pr_A(x[q_s]
for j : 1 ≤ j ≤ |Q| do
  B[n][j] ← F_sp[j] ; /* Initialise */
  for i : 1 ≤ i ≤ n do B[i][j] ← 0
end
for i : n - 1 ≥ i ≥ 0 do
  for j : 1 ≤ j ≤ |Q| do
    for k : 1 ≤ k ≤ |Q| do
      B[i][j] ← B[i][j] + B[i + 1][k] · δ_p(q_j, a_i, q_k)
    end
  end
end
return B

**Algorithm 5.5: Computing the probability of a string with BACKWARD.**
Data: the probabilities B[0][s] = Pr_A(x[q_s]), a PFA A
Result: the probability Pr_A(x)
T <- 0;
for j : 1 ≤ j ≤ |Q| do T <- T + B[0][j] * I_sp[j] ;
return T

w when starting in state qs (which has initial probability 1). If we then run Algorithm 5.5 to this we also get the value Pr_A(w).

These probabilities will be of use when dealing with parameter estimation questions in Chapter 17.

Another parsing problem, that of finding the most probable path in the PFA that generates a string w, is computed through the VITERBI algorithm (Algorithm 5.6).

The computation of Algorithms 5.2, 5.4 and 5.6 have a time complexity in O(|x| * |Q|^2). A slightly different implementation allows us to reduce this complexity by only visiting the states that are really successors of a given state. A vector representation allows us to make the space complexity linear.

In the case of DFPAs, the algorithms are simpler than for non-deterministic PFAs. In this case, the computation cost of Algorithm 5.6 is in O(|x|), that is, the computational cost does not depend on the number of states since at each step the only possible next state is computed with a cost in O(1).