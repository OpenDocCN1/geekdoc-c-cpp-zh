An order of magnitude estimate, such as the previous 6N + 5, contains a parameter for the size of the task solved by the algorithm (or program or piece of code). In our sample case, this parameter N was the number of array elements to be searched. Not surprisingly, it takes longer to search a larger number of array elements than it does to search a smaller number of array elements. Big-O running time estimates are always expressed as a function of the size of the problem. In this chapter all our algorithms will involve a range of values in some container. In all cases N will be the number of elements in that range.

Look only at the term with the highest exponent and do not pay attention to constant multiples.

For example, all of the following are O(N^2):

N^2 + 2N + 1, 3N^2 + 7, 100N^2 + N

All of the following are O(N^2):

N^2 + 5N^2 + N + 1, 8N^3 + 7, 100N^2 + 4N + 1

Big-O running-time estimates are admittedly crude, but they do contain some information. They will not distinguish between a running time of 5N + 5 and a running time of 100N, but they do let us distinguish between some running times and so determine that some algorithms are faster than others. Look at the graphs in Display 18.16; notice that all the graphs for functions that are O(N) eventually fall below the graph for the function 0.5N^2. The result is inevitable: An O(N) algorithm will always run faster than any O(N^2) algorithm, provided we use large enough values of N. Although an O(N^2) algorithm could be faster than an O(N) algorithm for the problem size you are handling, programmers have found that in practice O(N) algorithms perform better than O(N^2) algorithms for most practical applications that are intuitively “large.” Similar remarks apply to any other two different big-O running times.

Some terminology will help with our descriptions of generic algorithm running times. Linear running time means a running time of T(N) = aN + b. A linear running time is always an O(N) running time. Quadratic running time means a running time with highest term N^2. A quadratic running time is always an O(N^2) running time. We will also occasionally have logarithms in running-time formulas. Those normally are given without any base, since changing the base is just a constant multiple. If you see log N, think log base 2 of N, but it would not be wrong to think log base 10 of N. Logarithms are very slow-growing functions. So, a O(log N) running time is very fast. Sometimes log_2 N is written as lg N.

# Container Access Running Times

Now that we know about big-O notation, we can express the efficiency of some of the accessing functions for container classes that we discussed in Section 18.2 “Containers.” Insertions at the back of a vector (push_back),