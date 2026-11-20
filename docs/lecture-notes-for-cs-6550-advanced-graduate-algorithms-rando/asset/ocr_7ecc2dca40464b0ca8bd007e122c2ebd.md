# Proof of isolation lemma :

For \( x \in S \), say \( x \) is tied if \( \min_{S \ni x} w(S_j) = \min_{S_j \not\ni x} w(S_j) \)

Note, if tied element yes iff min weight subset is not unique.

Fix \( x \in S \) & let's prove \( \Pr(x \text{ is tied}) \le 1/n \).

Use principle of deferred decisions :

Fix \( w_y \) for all \( y \in S, y \neq x \).

Let \( w^+ = \min_{S_j \ni x} w(S_j) - w_x \)

& \( w^- = \min_{S_j \not\ni x} w(S_j) \)

So \( w^+ \) & \( w^- \) are functions of \( w_y, \forall y \neq x \).

Note, \( x \) is tied iff \( w_x = w^- - w^+ \).

\( \Pr(x \text{ is tied } | w_y \text{ for all } y \neq x) \le 1/n \)

\( \Pr(\exists \text{ tied } y) \le \sum \Pr(y \text{ is tied}) \le m/n \)

\( \Pr(\exists \text{ unique subset } S_i \text{ of min weight}) \ge 1 - m/n \)