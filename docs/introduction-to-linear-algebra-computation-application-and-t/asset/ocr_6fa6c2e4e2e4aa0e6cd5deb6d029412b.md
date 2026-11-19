# 4.8 QUOTIENT VECTOR SPACE

If one is dealing with any algebraic structure, there is always a notion of a quotient structure. The reader should already have some good experience with equivalence relations and classes, otherwise it would be strongly recommended to study or review these concepts. In the first subsection of this section, we provide the reader with all the necessary review if needed. Quotient structures are important in the study of algebraic structures. Some important applications are the ability to equate algebraic structure via an isomorphism to a quotient structure. One important application we will see in this section is the First Isomorphism Theorem. Quotient structures can be useful in induction proofs where one has a notion of measuring size. In the case of a vector space, it is dimension which can be used for measuring size and therefore allows us to prove things by induction. One important application which is at the end of this section is the fact that every matrix is triangularizable over the complex numbers.

We begin with a review of equivalence relations which the reader may skip if they are already comfortable with this concept.

# 4.8.1 Equivalence Relations

The notion of a relation on a set is important in many fields of mathematics. We shall see many applications of a particular type of relation (called an equivalence relation) in this text. We start by defining a relation and then narrow things down to an equivalence relation.

**Definition 4.16** A relation ~ on a set A is simply any subset of the cartesian product A x A. If (a, b) ∈ ~ instead write a ~ b and we say a relates to b.

**Example 4.35** Here, we list a number of examples including several that you have already seen in this text.

+   1. Let A = {a, b, c, d} and set ~= {(a, b), (b, b), (c, d)}. For instance, according to our definition of ~, we have c ~ d or c relates to d.
+   
+   2. Let A = Z and ~ be <. In other words, (n, m) ∈ ~ or n ~ m exactly when n < m.
+   
+   3. Set A = P(Z) which represents all the subsets of Z (called the power set of Z). Let ~ be ⊆, i.e. subset. In other words, two subsets X and Y of Z will relate exactly when X ⊆ Y.
+   
+   4. Take any set A and let ~ be equality, i.e. a ~ b exactly when a = b. In other words ~= {(a, a) : a ∈ A}.
+   
+   5. Let f : A → B be a function from a set A to another set B. Define a relation on A as follows: a ~ b iff f(a) = f(b).