functional testing in Chapter 5, we will use the Cartesian product to describe test cases for programs with several input variables. The multiplicative property of the Cartesian product means that this form of testing generates a very large number of test cases.

# 3.1.6 Set Relations

We use set operations to construct interesting new sets from existing sets. When we do, we often would like to know something about the way the new and the old sets are related. Given two sets, A and B, we define three fundamental set relationships:

# Definition

+   A is a subset of B, written A ⊆ B, if and only if (iff) a ∈ A ⇒ a ∈ B
+   A is a proper subset of B, written A ⊂ B, iff A ⊆ B ∧ B – A ≠ ∅
+   A and B are equal sets, written A = B, iff A ⊆ B ∧ B ⊆ A

In plain English, set A is a subset of set B if every element of A is also an element of B. In order to be a proper subset of B, A must be a subset of B and there must be some element in B that is not an element of A. Finally, the sets A and B are equal if each is a subset of the other.

# 3.1.7 Set Partitions

A partition of a set is a very special situation that is extremely important for testers. Partitions have several analogs in everyday life: we might put up partitions to separate an office area into individual offices; we also encounter political partitions when a state is divided up into legislative districts. In both of these, notice that the sense of “partition” is to divide up a whole into pieces such that everything is in some piece, and nothing is left out. More formally:

# Definition

Given a set B, and a set of subsets A1, A2, ..., An of B, the subsets are a partition of B iff

+   A1 ∪ A2 ∪ ... ∪ An = B, and
+   i ≠ j ⇒ Ai ∩ Aj = ∅

Because a partition is a set of subsets, we frequently refer to individual subsets as elements of the partition.

The two parts of this definition are important for testers. The first part guarantees that every element of B is in some subset, while the second part guarantees that no element of B is in two of the subsets. This corresponds well with the legislative districts example: everyone is represented by some legislator,