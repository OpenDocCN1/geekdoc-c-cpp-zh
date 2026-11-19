![](bbox=[0.28, 0.1, 0.69, 0.33])

Figure 9.1 Calls of mutually recursive methods.

usual. Moreover, the greater complexity of the problems and the nature of the decompositions will accentuate the importance of these concepts. Lastly, this chapter contains several challenging problems, some of which are variants of others covered throughout the book. If readers understand the solutions, and are able to develop the algorithms on their own, they will have acquired a solid foundation on recursive thinking skills.

# 9.1 PARITY OF A NUMBER

One of the simplest and most popular problems used to illustrate mutual recursion consists of determining the parity of a nonnegative integer n. We have already seen a solution that determines whether n is even in Listing 2.6, by reducing the problem by two units. In addition, Exercise 4.1 proposes solving the problem through a single linear-recursive function. In this case we will build two functions that will depend on each other mutually: the one that checks if n is even, and another one that determines if n is odd. Thus, besides solving the original problem (whether n is even), we will also develop a solution to the problem of finding whether n is odd.

Let f(n) indicate whether n is even, and g(n) whether n is odd. Assuming that n is the size of the problem, for f(n) the base case is reached when n = 0, where the result is obviously True. Alternatively, g(0) is False. For the recursive cases we can reduce the size of the problem by a unit. Since we are going to build both f(n) and g(n), we