INPUT: an integer array a[] of size n
SIZE OF INPUT: The number n of array entries
OUTPUT: An integer sum representing the total sum of the values stored in the array

Notice that the word INPUT used this way does not mean a set of data entered by the user, but rather means the form of the data used by the algorithm. Similarly, OUTPUT means the form of data displayed this way does not mean output displayed on the computer screen by a program. It means the result created by the algorithm that solves the problem. Because we have assumed all the array entries are of some fixed size, such as 32 or 64 bits, the number n of elements in the array is a good measure of input size.

Once a computational problem has been described, there can be many different algorithms designed to solve it. Some, of course, are better than others, as we will soon see. Here is one possible algorithm for solving the computational problem just described. Notice that it is expressed in pseudocode, rather than in C++ or any other particular programming language.

# Algorithm 1:

```
1. sum = 0; //array index
2. i = 0;
3. While i < n do
4. sum = sum + a[i]
5. i = i + 1
6. End While
```

# Complexity of Algorithms

We can measure the complexity of an algorithm that solves a computational problem by determining the number of basic steps it requires