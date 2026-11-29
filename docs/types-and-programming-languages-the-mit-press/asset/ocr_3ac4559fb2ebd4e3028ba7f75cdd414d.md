we can apply the induction hypothesis to the first recursive call by instantiating the universally quantified X with X1. This yields support(A1) ⊆ A1 ∪ X1 = A1 ∪ {x2} ∪ X0. Now, we can apply the induction hypothesis to the second recursive call by instantiating the universally quantified X with X0 to obtain the desired result: support(A2) ⊆ A2 ∪ X0. □

# 21.6.6 THEOREM:

+   1. If gfpF↓(∅, x) = A', then x ∈ vF.

+   2. If gfpF↓(∅, x) = fail, then x ∉ vF.

Proof: For part (1), observe that, by Lemma 21.6.5(1), x ∈ A'. Instantiating part (2) of the lemma with X = ∅, we obtain support(A') ⊆ A'—that is, A' is F-consistent by Lemma 21.5.7, and so A' ∈ vF by coinduction. For part (2), we argue (by an easy induction on the depth of a run of the gfpF↓ algorithm, using Lemma 21.5.8) that if, for some A, we have gfpF↓(A, x) = fail, then x ∉ vF. □

Since all of the algorithms in this section examine the reachable set, a sufficient termination condition for all of them is the same as that of the original gfp algorithm: they terminate on all inputs when F is finite state.

# 21.7 Regular Trees

At this point, we have developed generic algorithms for checking membership in a set defined as the greatest fixed point of a generating function F, assuming that F is invertible and finite state; separately, we have shown how to define subtyping between infinite trees as the greatest fixed point of a particular generating function S. The obvious next step is to instantiate one of our algorithms with S. Of course, this concrete algorithm will not terminate on all inputs, since in general the set of states reachable from a given pair of infinite types can be infinite. But, as we shall see in this section, if we restrict ourselves to infinite types of a certain well-behaved form, so-called regular types, then the sets of reachable states will be guaranteed to remain finite and the subtype checking algorithm will always terminate.

21.7.1 DEFINITION: A tree type S is a subtree of a tree type T if S = λσ. T(π, σ) for some π—that is, if the function S from paths to symbols can be obtained from the function T by adding some constant prefix π to the argument paths we give to T; the prefix π corresponds to the path from the root of T to the root of S. We write subtrees(T) for the set of all subtrees of T. □

21.7.2 DEFINITION: A tree type T ∈ T is regular if subtrees(T) is finite—i.e., if T has finitely many distinct subtrees. The set of regular tree types is written Tr. □