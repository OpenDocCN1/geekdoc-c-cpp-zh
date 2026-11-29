2. If S ^ T = M, then M <<: S and M <<: T.

Proof: By a straightforward induction on the size of a “derivation” of S ^ T = M or S v T = J (i.e., the number of recursive calls to the definitions of ^ and v needed to calculate M or J).

# A.12 PROPOSITION:

+   1. Suppose that S v T = J and, for some U, that S <<: U and T <<: U. Then J <<: U.

+   2. Suppose that S ^ T = M and, for some L, that L <<: S and L <<: T. Then L <<: M.

Proof: The two parts are proved together, by induction on the sizes of S and T (actually, induction on almost anything will do). Given S and T, we consider the two parts in turn.

For part (1), proceed by cases on the form of U. If U is Top, then we are done, since J <<: Top no matter what J is. If U = Bool, then the inversion lemma (15.3.2) tells us that S and T must also be Bool, so J = Bool and we are finished. The other cases are more interesting.

If U = U1 -U2, then, by the inversion lemma, S = S1 -S2 and T = T1 -T2, with U1 <<: S1, U1 <<: T1, S2 <<: U2, and T2 <<: U2. By the induction hypothesis, the meet M1 of S1 and T1 lies above U1, while the join J2 of S2 and T2 lies below U2. By S-Arrow, M1 -> J2 <<: U1 -> U2.

If U is a record type, then, by the inversion lemma, so are S and T. Moreover, the labels of S and T are supersets of the labels of U, and the type of every field in U is a supertype of the corresponding fields in S and T. Thus, the join of S and T will contain at least the labels of U, and (by the induction hypothesis) the fields of the join will be subtypes of the corresponding fields of U. By S-Rcd, J <<: U.

For part (2), we again proceed by cases on the forms of S and T. If either is Top, then the meet is the other, and the result is immediate. The cases where S and T have different (non-Top) shapes cannot occur, as we saw in the proof of A.10. If both are Bool, then the result is again immediate. The remaining cases (S and T both arrows or both records) are more interesting.

If S = S1 -S2 and T = T1 -T2, then by the inversion lemma we must have L = L1 -L2, with S1 <<: L1, T1 <<: L1, L2 <<: S2, and L2 <<: T2. By the induction hypothesis, the join J1 of S1 and T1 lies below L1, while the meet M2 of S2 and T2 lies above L2. By S-Arrow, L1 -L2 <<: J1 -M2.