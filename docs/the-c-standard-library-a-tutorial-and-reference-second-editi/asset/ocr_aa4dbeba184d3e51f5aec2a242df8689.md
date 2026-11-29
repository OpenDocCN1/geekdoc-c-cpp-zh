# ## 2.2 Complexity and Big-O Notation

For certain parts of the C++ standard library — especially for the STL — the performance of algorithms and member functions is considered carefully. Thus, the standard requires a certain complexity of them. Computer scientists use a specialized notation to express the relative complexity of an algorithm. Using this measure, one can quickly categorize the relative runtime of an algorithm, as well as perform qualitative comparisons between algorithms. This measure is called Big-O notation.

Big-O notation expresses the runtime of an algorithm as a function of a given input size n. For example, if the runtime grows linearly with the number of elements — doubling the input doubles the runtime — the complexity is O(n). If the runtime is independent of the input, the complexity is O(1). Table 2.1 lists typical values of complexity and their Big-O notation.

| Type | Notation | Meaning |
|---|---|---|
| Constant | O(1) | The runtime is independent of the number of elements. |
| Logarithmic | O(log(n)) | The runtime grows logarithmically with respect to the number of elements. |
| Linear | O(n) | The runtime grows linearly (with the same factor) as the number of elements grows. |
| n-log-n | O(n * log(n)) | The runtime grows as a product of linear and logarithmic complexity. |
| Quadratic | O(n²) | The runtime grows quadratically with respect to the number of elements. |

It is important to observe that Big-O notation hides factors with smaller exponents, such as constant factors. In particular, it doesn't matter how long an algorithm takes. Any two linear algorithms are considered equally acceptable by this measure. There may even be some situations in which the constant is so huge in a linear algorithm that even an exponential algorithm with a small constant would be preferable in practice. This is a valid criticism of Big-O notation. Just be aware that it is only a rule of thumb; the algorithm with optimal complexity is not necessary the best one.

Table 2.2 lists all the categories of complexity with a certain number of elements to give you a feel of how fast the runtime grows with respect to the number of elements. As you can see, with a small number of elements, the running times don't differ much. Here, constant factors that are hidden by Big-O notation may have a big influence. However, the more elements you have, the bigger differences in the running times, so constant factors become meaningless. Remember to "think big" when you consider complexity.

Some complexity definitions in the C++ reference manual are specified as amortized. This means that the operations in the long term behave as described. However, a single operation may take longer than specified. For example, if you append elements to a dynamic array, the runtime depends on whether the array has enough memory for one more element. If there is enough memory, the complexity is constant because inserting a new last element always takes the same time. However, if there is not enough memory, the complexity is linear because, depending on the number of elements, you have to allocate new memory and copy all elements. Reallocations are rather rare, so