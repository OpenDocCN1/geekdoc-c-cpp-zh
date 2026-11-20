# matrix multiplication [Freivalds '77]

n x n matrices A,B,C

post: Yes if AB=C & NO if not.

Trivial alg.: Compute AB in O(n^2.376...) time & compare.

# Better randomized algorithm:

+   1. Choose a finite set S, e.g., S={0, 1, ..., k-1}, where |S| >= 2.

+   2. Pick a vector r=(r1, ..., rn) where each ri is chosen uniformly at random from S.

+   3. If (AB)r != Cr then output No else output Yes.

Running time: Note, (AB)r = A(Br) & thus if takes O(n^2) time to compute.

Lemma: Pr(output Yes | AB != C) <= 1/2

Boosting: Run t times. If all t trials output YES then output Yes, else output No.

Now, Pr(output Yes | AB != C) <= 2^-t