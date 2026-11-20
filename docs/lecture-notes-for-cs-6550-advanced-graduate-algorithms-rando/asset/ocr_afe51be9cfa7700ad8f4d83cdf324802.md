# More sophisticated construction:

For prime P, given a,b which are indept. & uniform over {0,1,...,P-1}. Then we construct Y1,...,Yp-1 which are Pairwise indept. & Uniform over {0,1,...,P-1}.

Namely, let Yi = a + i*b mod p for i=0,...,p-1.

# Lemma: The Yi's are pairwise indept.

Proof: First, Yi is uniform over {0,1,...,P-1}. Why? By principle of deferred decisions again. For any a & i & x in {0,...,P-1}, Pr(Yi=x) = Pr(a+bi = x mod p) = Pr(a = x - bi mod p) = 1/p Since there is a unique such a in {0,1,...,P-1}.