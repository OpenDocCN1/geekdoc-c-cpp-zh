1.133 Let \( S \) and \( \mathcal{T} \) be subspaces of some vector space \( \mathcal{V} \). By \( S + \mathcal{T} \) we mean the set of all vectors of the form \( X + Y \), where \( X \in S \) and \( Y \in \mathcal{T} \). Prove that \( S + \mathcal{T} \) is a subspace of \( \mathcal{V} \).

# 1.4.1 Computer Projects

MATLAB is very good at matrix multiplication. For example,

```
>> A = [ 1 2 1 3
-5 7 2 2
13 4 4 3 ]
```

```
A =
1 2 1 3
-5 7 2 2
13 4 4 2
4 3
```

```
>> X Y [1;3 ; -2;4]
```

```
X =
1
3
-2
4
```

```
>> B = A * X
```

```
B =
17
20
29
```

+   1. Check the value of \( AX \) computed above by asking MATLAB to compute \( A_1 + 3A_2 - 2A_3 + 4A_4 \), where \( A_i \) is the \( i \)th column of \( A \). [Recall that MATLAB for \( A_i \) is A(:,i).]

+   2. For the matrices \( A \) and \( B \) above, find the general solution to the system \( AX = B \) using ref. Express your solution in parametric form. For which value of the parameter do you obtain \( X \)?
+   [Note: A neat way of producing the augmented matrix is to enter C=[A,B].]

+   3. Here is another way to find the general solution to the system in Exercise 2. Try this (with \( X \) as before):

```
>> format short
>> Z=null(A)
>> A*(X+20*Z)
```