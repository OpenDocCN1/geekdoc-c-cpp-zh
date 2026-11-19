![](bbox=[0.18, 0.1, 0.82, 0.53])

Figure 7.15 Sierpiński's carpet decomposition.

Listings 7.1 and 7.2 the input matrix is reduced at each new function call until it is simply a column vector. In some programming languages it is simpler (and in some cases necessary) to pass the entire input matrix in each recursive call. In these cases the size of the problem can be determined with additional parameters. Implement a variant of the mentioned algorithms that determines if there exists a path through the swarm (advancing towards the right), which begins at path \(a_{r,c}\). The method therefore needs the extra parameter \(c\), and can pass the entire input matrix in each recursive call.

**Exercise 7.3** — Implement a recursive method that simulates printing the tick marks of an English ruler that indicates inches. Given a certain nonnegative integer \(n\), the program should print the tick marks on the console as shown in Figure 7.16, from 0 to \(n\) inches. In addition, it will print subdivisions of an inch according to a certain precision specified by a parameter \(k\). In particular, each inch will be divided into \(2^k\) parts (i.e.,