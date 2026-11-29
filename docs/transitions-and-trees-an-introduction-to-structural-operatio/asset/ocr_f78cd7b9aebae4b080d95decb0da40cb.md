first step of \(\langle S_1, s \rangle\) is \(\langle S'_1, s' \rangle\), then the resulting configuration is \(\langle S'_1; S_2, s' \rangle\). [COMP-2ss] describes what happens when \(S_1\) runs to completion within a single step -- control is then transferred to \(S_2\) in state \(s'\).

The axioms [IF-TRUEss] and [IF-FALSEss] show that the first step of executing a conditional statement consists in testing its Boolean condition.

The [WHILEss]-rule describes that we execute a while-loop by first unfolding it to a conditional statement. The test of the loop condition happens as the first step of the new conditional statement.

Note that derivation trees for transitions in our small-step semantics are very low.

**Problem 4.9** Find all transitions (if there are any) in the transition sequence starting from \(\langle S, s \rangle\), where
`S = if x > 3 then (x := 3*x; y := 4) else skip`
and state \(s\) is given by \(sx = 4\). You should construct a derivation tree for each transition in the sequence.

# Termination in the small-step semantics

In Problem 4.8 we saw that the statement while 0=0 do skip always loops forever, that is does not give rise to a transition in the big-step semantics. In our small-step semantics nontermination shows up in a different way: for any state \(s\) our statement will lead to an infinite transition sequence.

\(\langle \text{while 0=0 do skip}, s \rangle \Rightarrow^3 \langle \text{while 0=0 do skip}, s \rangle \dots \quad (4.10)\)

**Problem 4.10** (Important!) Show, by constructing derivation trees for each transition in the sequence, that we do indeed get the transition sequence postulated in (4.10).

Consequently, in our small-step semantics we shall say that \(S\) terminates from start state \(s\) if there exists a state \(s'\) such that \(\langle S, s \rangle \Rightarrow^* s'\). Likewise we say that \(S\) loops forever on \(s\) if there exists an infinite transition sequence

\(\langle S, s \rangle \Rightarrow \langle S_1, s_1 \rangle \dots\)

and that \(S\) always loops forever if \(S\) loops forever for every start state. Conversely, \(S\) always terminates if \(S\) terminates from every start state.

Our example hints at a connection between the big-step semantics and the small-step semantics, namely that nontermination in the big-step semantics coincides with nontermination in the small-step semantics. In fact, in the following section we show an even stronger result, namely that our two semantics are equivalent.