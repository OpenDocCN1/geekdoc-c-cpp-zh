# 17.1 Introduction

> Recursion is a technique that leads to elegant solutions to problems that are difficult to program using simple loops.

Suppose you wish to print all permutations of a string. For example, for a string abc, its permutations are abc, acb, bac, bca, cab, and cba. How do you solve this problem? There are several ways to do so. An intuitive and effective solution is to use recursion.

The classic Eight Queens puzzle is to place eight queens on a chessboard such that no two queens attack each other (i.e., no two queens are on the same row, same column, or same diagonal), as shown in Figure 17.1. How do you write a program to solve this problem? There are several ways to solve this problem. An intuitive and effective solution is to use recursion.

![](bbox=[0.285, 0.305, 0.875, 0.455])

FIGURE 17.1 The Eight Queens problem can be solved using recursion.

To use recursion is to program using recursive functions—functions that invoke themselves. Recursion is a useful programming technique. In some cases, it enables you to develop a natural, straightforward, simple solution to an otherwise difficult problem. This chapter introduces the concepts and techniques of recursive programming and illustrates by examples how to “think recursively.”

# 17.2 Example: Factorials

> A recursive function is one that invokes itself.

Many mathematical functions are defined using recursion. We begin with a simple example that illustrates recursion.

The factorial of a number n can be recursively defined as follows:

```
0! = 1;
n! = n × (n - 1)!; n > 0
```

How do you find n! for a given n? It is easy to find 1! because you know that 0! is 1 and 1! is 1 × 0!. Assuming you know that (n - 1)!, n! can be obtained immediately using n × (n - 1)!. Thus, the problem of computing n! is reduced to computing (n - 1)!. When computing (n - 1)!, you can apply the same idea until n is reduced to 0.

Let factorial(n) be the function for computing n!. If you call the function with n = 0, it immediately returns the result. The function knows how to solve the simplest case, which is referred to as the base case or the stopping condition. If you call the function with n > 0, it reduces the problem into a subproblem for computing the factorial of n - 1. The subproblem is essentially the same as the original problem but is simpler or smaller than the original. Because the subproblem has the same property as the original, you can call the function with a different argument, which is referred to as a recursive call.