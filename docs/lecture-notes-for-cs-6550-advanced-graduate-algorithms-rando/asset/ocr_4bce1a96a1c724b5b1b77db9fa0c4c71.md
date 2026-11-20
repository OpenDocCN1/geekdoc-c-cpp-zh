Often we don't have independence between the events.
LLL = Lovász Local Lemma allows some dependencies.

# Definition: For events E & F

E is mutually independent of F if:
Pr(E|F) = Pr(E).

Moreover, for a set of events (F_i) = {F_1, ..., F_k}
Then E is mutually independent of the set (F_i)
if for all subsets F_C = {F_i1, ..., F_ik}
Pr(E|F_C) = Pr(E).

# Lovász Local Lemma:

let & B_1, ..., B_n be a set of "bad" events where
for each i:

Pr(B_i) <= p < 1

& B_i is mutually independent of all but
<= d of the other B_j.

Then if ep(d+1) <= 1

Then: Pr(∩ B_i) = Pr(∩_i=1^n B_i) = Pr(∩_i=1 B_i) > 0

(or equivalently, Pr(B) = 1 - Pr(∩ B_i) < 1.

Note, a union bound says pn < 1 yields Pr(∩) > 0 so this is much stronger.