# 2.4 Operations on sets

There are some common ways of building new sets from old – these are known as set operations.

# 2.4.1 Union

Let A and B be arbitrary sets. The set A ∪ B is defined as the set containing exactly the elements that are found in either A or B, or both:

A ∪ B = {x | x ∈ A or x ∈ B}.

A ∪ B is called the union of A and B.

Example 2.7 Let A = {1, 2} and B = {2, 3}. Then A ∪ B = {1, 2, 3}.

A moment's thought 2.8 Let A be a finite set with m elements and B be a finite set with n elements. How many elements are there at most in the union A ∪ B ?

# 2.4.2 Intersection

Let A and B be sets. The set A ∩ B is defined as the set containing exactly the elements that are found in both A and B:

A ∩ B = {x | x ∈ A and x ∈ B}.

A ∩ B is called the intersection of A and B.

Example 2.9 Let A = {1, 2} and B = {2, 3}. Then A ∩ B = {2}.

A moment's thought 2.10 Let A be a finite set with m elements and B be a finite set with n elements. How many elements are there at most in the intersection A ∩ B?

# 2.4.3 Power set

Let A be a set. Then P(A) is the set which is the collection of all subsets of A:

P(A) = {C | C ⊆ A}.

P(A) is called the power set of A. Sometimes one sees another notation used for the power set, namely 2^A. In this book we shall stick to P(A).

Example 2.11 Let A = {1, 2}. Then P(A) = {∅, {1}, {2}, {1, 2}}.