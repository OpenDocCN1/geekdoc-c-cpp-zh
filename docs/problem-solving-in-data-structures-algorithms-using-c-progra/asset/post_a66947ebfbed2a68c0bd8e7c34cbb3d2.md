
![](img/d30fe075b79bcfb1f5ef7440f98517d8_608_0.png)

```
void towers(int num, char from, char to, char temp)
{
    if(num < 1)
    return;

    towers(num - 1, from, temp, to);
    printf("\n Move disk %d from peg %c to peg %c", num, from, to);
    towers(num - 1, temp, to, from);
}
int main()
{
    int num=10;
    printf("The sequence of moves involved in the Tower of Hanoi are\n");
    towers(num, 'A', 'C', 'B');
    return 0;
}
```

## CHAPTER 21: COMPLEXITY THEORY AND NP COMPLETENESS

### Introduction

Computational complexity is the measurement of how much resources are required to solve some problem.

There are two types of resources:

- 1. Time: how many steps it takes to solve a problem
- 2. Space: how much memory it takes to solve a problem.

### Decision problem

Much of Complexity theory deals with decision problems. A decision problem always has a yes or no answer.

Many problems can be converted to a decision problem that can be answered as yes or no. For example:

- 1. Searching: The problem of searching an element can be a decision problem if we ask to find if a particular number is there in the list.
- 2. Sorting of list and find if the list is sorted: you can make a decision problem: is the list sorted in increasing order or not?
- 3. Graph colouring algorithms: this can also be converted to a decision problem. Can we do the graph colouring by using X number of colours?
- 4. Hamiltonian cycle: Is there a path from all the nodes, each node is visited exactly once and come back to the starting node without breaking?

### Complexity Classes

Problems are divided into many classes such that how difficult to solve them or how difficult to find if the given solution is correct or not.

### Class P problems

The class P consists of a set of problems that can be solved in polynomial time. The complexity of a P problem is O(n^k) Where n is input size and k is some constant (it cannot depend on n).

Class P Definition: The class P contains all decision problems for which a Turing machine algorithm leads to the “yes/no” answer in a definite number of steps bounded by a polynomial function.

For example:
Given a sequence a1, a2, a3.... an. Find if a number X is in this array.
We can search the number X in this array in linear time (polynomial time)

Another example:
Given a sequence a1, a2, a3.... an. If we are asked to sort the sequence.
We can sort an array in polynomial time using Bubble-Sort, this is also linear time.

Note: O(logn) is also polynomial. Any algorithm that has complexity less than some polynomial function is also polynomial.

Some problems of P class are:

- 1. Shortest path
- 2. Minimum spanning tree
- 3. Maximum problem.
- 4. Max flow graph problem.
- 5. Convex hull

### Class NP problems

Set of problems for which there is a polynomial time checking algorithm. Given a solution if we can check in a polynomial time if that solution is correct or not then, the problem is NP problem.

Class NP Definition: The class NP contains all decision problems for which, given a solution, there exists a polynomial time “proof” or “certificate” that can verify if the solution is the right “yes/no” answer.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_614_0.png)

Note: There is no guarantee that you will be able to solve this problem in polynomial time. However, if a problem is an NP problem, then you can verify an answer in polynomial time.

NP does not mean “non-polynomial”. Actually, it is “Non-Deterministic Polynomial” type of problem. They are the kind of problems that can be solved in polynomial time by a Non-Deterministic Turing machine. At each point, all the possibilities are executed in parallel. If there are n possible choices, then all n cases will be executed in parallel. We do not have non-deterministic computers. Do not confuse it with parallel computing because the number of CPU is limited in parallel computing; it may be 16 core or 32 core, but it cannot be N-Core.

In short, NP problems are those problems for which, if a solution is given, we can verify that solution (if it is correct or not) in polynomial time.

### Boolean Satisfiability problem

A Boolean formula is satisfied if there exist some assignment of the values 0 and 1 to its variables that causes it to evaluate to 1.

```
(A1 v A2 ...) ^ (A2 v A4 ...) ... ^ (A1 v AN)
```

There are in total N different Boolean variables A1, A2... AN. There are M number of brackets. Each bracket has K variables.

There are N variables so the number of solutions will be 2^N. In addition, to verify if the solutions really evaluate the equation to 1 will take total 2^N * kM steps. Given a solution of this problem, you can find if the formula is satisfied or not in KM steps.

### Hamiltonian cycle

Hamiltonian cycle is a path from all the nodes of a graph, each node is visited exactly once and come back to the starting node without breaking.

It is an NP problem. If you have a solution to it, then you just need to see if all the nodes are there in the path and you came back to where you started and you are done. The checking is done in linear time and you are done.

Determining whether a directed graph has a Hamiltonian cycle does not have a polynomial time algorithm. O(n!). However, if someone has given you a sequence of vertices, determining whether that sequence forms a Hamiltonian cycle can be done in polynomial time (linear time). Hamiltonian cycles are in NP.

### Clique Problem

In a given graph, is there a clique of size K or more? A clique is a subset of nodes that are fully connected to each other. This problem is an NP problem. Given a set of nodes, you can very easily find out whether it is a clique or not.

For example:

![](img/d30fe075b79bcfb1f5ef7440f98517d8_616_0.png)

### Prime Number

Finding prime numbers is NP. Given a solution, it is easy to find if it is a prime or not in polynomial time. Finding prime numbers is important as cryptography heavily uses prime numbers.

```
int isPrime(int n){
    int answer = (n>1)? 1: 0;
    for(int i = 2; i*i <= n; ++i)
    {
        if(n%i == 0)
        {
            answer = 0;
            break;
        }
    }
    return answer;
}
```

Checking will happen until the square root of the number, so the time complexity will be O(√n). Hence, prime number finding is an NP problem as we can verify the solution in polynomial time.

Graph theory has a wonderful set of problems:

- Shortest path algorithms?
- Longest path is NP complete.
- Eulerian tours is a polynomial time problem.
- Hamiltonian tours is NP complete.

### Class co-NP

Set of problems for which there is a polynomial time checking algorithm. Given a solution, if we can check in a polynomial time if that solution is incorrect, the problem is a co-NP problem.

Class co-NP Definition: The class co-NP contains all decision problems such that there exists a polynomial time proof that can verify if the problem does not have the right “yes/no” answer.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_618_0.png)

Relationship between P, NP and co-NP

### Class P is Subset of Class NP

All problems that are P also are NP (P ⊆ NP). Problem set P is a subset of problem set NP.

### Searching

If we have some number sequence a1, a2, a3.... an. We already know that searching a number X inside this array is of type P.

If it is given that number X is inside this sequence, then we can verify by looking into every entry again and find if the answer is correct in polynomial time (linear time.)

### Sorting

Another example of sorting a number sequence: if it is given that the array b1, b2, b3... bn is sorted, then we can loop through this given array and find if the list is really sorted in polynomial time (linear time again.)

### NP-Hard:

A problem is NP-Hard if all the problems in NP can be reduced to it in polynomial time.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_619_0.png)
