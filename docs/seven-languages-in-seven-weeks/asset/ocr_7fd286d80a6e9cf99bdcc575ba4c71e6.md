# Find:

+   - The Haskell wiki
+   - A Haskell online group supporting your compiler of choice

# Do:

+   - How many different ways can you find to write allEven?
+   - Write a function that takes a list and returns the same list in reverse.
+   - Write a function that builds two-tuples with all possible combinations of two of the colors black, white, blue, yellow, and red. Note that you should include only one of (black, blue) and (blue, black).
+   - Write a list comprehension to build a childhood multiplication table. The table would be a list of three-tuples where the first two are integers from 1–12 and the third is the product of the first two.
+   - Solve the map-coloring problem (Map Coloring, on page 101) using Haskell.

# 8.3 Day 2: Spock's Great Strength

With some characters, you might not notice their best qualities for quite some time. With Spock, it's easy to grasp his great strengths. He's brilliant, always logical, and completely predictable. Haskell's great strength is also that probability and simplicity of logic. Many universities teach Haskell in the context of reasoning about programs. Haskell makes creating proofs for correctness far easier than imperative counterparts. In this section, we'll dig into the practical concepts that lead to better predictability. We will start with higher-order functions. Then, we'll talk about Haskell's strategy for combining them. That will take us into partially applied functions and currying. We'll finally look at lazy computation. It's going to be a full day, so let's get started.

# Higher-Order Functions

Every language in this book addresses the idea of higher-order programming. Haskell depends on the concept extensively. We will work quickly through anonymous functions and then apply them with the many prelut functions that work on lists. I will move much faster than I have with the other languages, because you've seen the concepts before, and there's so much ground to cover. We'll start things with anonymous functions.