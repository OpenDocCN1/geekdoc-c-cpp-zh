
![](img/b600ed831cda07dfedb629b85747f559_258_0.png)

Figure 7.7 Decomposition of the problem of finding the longest palindrome substring.

Listing 7.6 Code for finding the longest palindrome substring (or sublist).

```
def longest_palindrome_substring(s):
    n = len(s)
    if is_palindrome(s):
        return s
    else:
        s_aux_1 = longest_palindrome_substring(s[1:n])
        s_aux_2 = longest_palindrome_substring(s[0:n - 1])
        if len(s_aux_1) > len(s_aux_2):
            return s_aux_1
        else:
            return s_aux_2
```

does not contain the character ($s_0$) at the left-most location of the input string, the result will be the output of the method applied to the remaining substring ($s_{1..n-1}$), regardless of whether $s_{n-1}$ belongs to the solution. Similarly, if the longest palindrome substring does not contain $s_{n-1}$, the algorithm should return the longest palindrome substring of $s_{0..n-2}$. Lastly, the entire input string could be a palindrome. This can be checked through the function in Listing 4.12, which also returns a true value for the base cases.

Listing 7.6 shows an implementation of the recursive method. Since the problem is analogous to finding the longest palindrome sublist, the code also works if the input is a list. If the entire input s is a palindrome (see Section 4.3.2) the result is simply s, which naturally covers empty inputs and those that contain a single element. Otherwise, the algorithm searches for the longest palindrome in the two subproblems of size n - 1, returning the longest solution. Its runtime cost can be specified through:

```
T(n) = \begin{cases} 1 & \text{if } 0 \le n \le 1, \\ 2T(n-1) + n/2 + 1 & \text{if } n > 1, \end{cases}
```

where the $n/2$ term is associated with the call to `is_palindrome`. The nonrecursive expression is $T(n) = (7/4)2^n - n/2 - 2$. Thus, $T(n) \in \Theta(2^n)$ has an exponential growth.

The recursive algorithm is clearly inefficient since the problem can be solved in $\mathcal{O}(n^3)$ through a brute force approach. Note that there are on the order of $n^2$ substrings (which can be specified by two limiting indices controlled by two loops), and it takes on the order of $n$ operations to determine if a string is a palindrome. The inefficiency of Listing 7.6 stems from solving numerous identical **overlapping subproblems**. For example, both recursive calls solve the subproblem of length $n-2$ in Figure 7.9(d), which entails repeating identical, and therefore redundant, operations. Moreover, smaller identical subproblems are solved an exponential number of times. These recursive solutions can nevertheless be useful in practice, since developing them can be the first step towards designing more efficient algorithms. Section 10.4 discusses how to avoid overlapping subproblems in recursive solutions through an approach known as memoization, or by applying dynamic programming, which is a prominent algorithm design technique. Solutions based on dynamic programming for this problem can run in $\mathcal{O}(n^2)$ time. Lastly, several algorithms have been developed that are capable of solving it in linear time.

Finally, Listing 7.6 relies on the function `is_palindrome` in order to determine if a string is a palindrome. The following example replaces that function by another recursive call. Obviously, a string $s$ of length $n$ is a palindrome if its longest palindromic substring has length $n$. Thus, we can check if $s$ is a palindrome by evaluating whether the longest palindrome substring of $s_{1..n-2}$ has length $n-2$, with $s_0 = s_{n-1}$. Listing 7.7 shows this alternative method, which only invokes itself, employing the solution to the subproblem in Figure 7.9(d). Its running time can be characterized by:

```
T(n) = \begin{cases} 1 & \text{if } 0 \le n \le 1, \\ 2T(n-1) + \Theta(1) & \text{if } n > 1, \end{cases}
```

whose order of growth is $\Theta((1+\sqrt{2})^n) = \Theta((2.41\dots)^n)$. The method is therefore more inefficient than the one in Listing 7.6, since it computes the solutions to even more identical overlapping subproblems.

```
def longest_palindrome_substring_alt(s):
    n = len(s)
    if n < 1:
        return s
    else:
        s_aux_1 = longest_palindrome_substring_alt(s[1:n - 1])
        if len(s_aux_1) == n - 2 and s[0] == s[n - 1]:
            return s
        else:
            s_aux_2 = longest_palindrome_substring_alt(s[1:n])
            s_aux_3 = longest_palindrome_substring_alt(
                s[0:n - 1])
            if len(s_aux_2) > len(s_aux_3):
                return s_aux_2
            else:
                return s_aux_3
```

## 7.5 FRACTALS

A fractal can be understood as a geometrical object whose structure is repeated at different scales. In this section we will learn how to generate the Koch snowflake and Sierpiński's carpet, which are two of the first developed fractal images.

### 7.5.1 Koch snowflake

The Koch snowflake is a fractal image formed by multiple line segments associated with “Koch curves.” These curves are formed by iteratively modifying the segments of an image in the following way. Consider an initial line segment, as shown in Figure 7.10, of length L. The idea consists of transforming it into the curve shown at iteration 1 that has four smaller line segments of length L/3. The process simply divides the initial line segment into three equal segments, but replaces the middle one by two sides of an equilateral triangle whose length is L/3. Thus, the new curve has length 4L/3. A Koch curve fractal is formed by repeating the process with every line segment of an image. For example, in Figure 7.10 the curve at iteration 2 is formed by applying the transformation to the four segments of the image at iteration 1. The new curve contains 16 segments of length L/9. Thus, its total length is (4/3)^2 L. Observe that

![](img/b600ed831cda07dfedb629b85747f559_261_0.png)

Figure 7.10 Koch curve fractal.

after n iterations the length of the curve is (4/3)^n, which approaches infinity as n approaches infinity.

The Koch snowflake is constructed by applying the same process starting with the three segments of an equilateral triangle (i.e., by generating three Koch curves). Figure 7.11 shows the first iterations of the process that generates a Koch snowflake.

From a computational point of view, the problem of generating a Koch curve requires three input parameters: the two endpoints, p and q (which are two-dimensional points on a plane) of an initial line segment, and a finite number of iterations n. The size of the problem is clearly n, since it determines the number of steps needed to generate the fractal image. The simplest case occurs when n = 0, where the algorithm simply draws a line from p to q.

Figure 7.12 shows the decomposition of the problem that we will use for the recursive case. Note that a Koch curve after n iterations consists of four simpler Koch curves after n - 1 iterations. The main mathematical challenge is to define the endpoints of each simpler Koch curve. Figure 7.13 explains one way to obtain them by using vectors. Firstly, the points p and q can be understood as vectors in a plane, as shown in (a). In addition, let v = q - p. The endpoints on the original segment at one and two thirds of the distance from p to q are p + v/3, and p + 2v/3, respectively, as shown in (b) and (c). The last endpoint

![](img/b600ed831cda07dfedb629b85747f559_262_0.png)

![](img/b600ed831cda07dfedb629b85747f559_262_1.png)

![](img/b600ed831cda07dfedb629b85747f559_262_2.png)

![](img/b600ed831cda07dfedb629b85747f559_262_3.png)

![](img/b600ed831cda07dfedb629b85747f559_262_4.png)

![](img/b600ed831cda07dfedb629b85747f559_262_5.png)

Figure 7.11 Koch snowflake fractal.

![](img/b600ed831cda07dfedb629b85747f559_263_0.png)

![](img/b600ed831cda07dfedb629b85747f559_263_1.png)

Figure 7.12 Koch curve decomposition.

(x), which does not lie in the segment between p and q, can be obtained by adding p + v/3 + $R_{60^\circ}v/3$, where:

```
\(\mathbf{R}_{60^\circ} = \begin{bmatrix} \cos(\pi/3) & -\sin(\pi/3) \\ \sin(\pi/3) & \cos(\pi/3) \end{bmatrix} = \begin{bmatrix} 1/2 & -\sqrt{3}/2 \\ \sqrt{3}/2 & 1/2 \end{bmatrix}\)
```

is a rotation matrix that rotates vectors 60 degrees counterclockwise, as illustrated in (d).

Listing 7.8 relies on the Numpy and Matplotlib packages in order to generate Koch curves. The base case simply plots a line segment from p to q. The recursive case invokes the method four times with approximate endpoints, reducing the number of iterations by a unit. The Koch snowflake can be obtained by generating Koch curves for three initial segments that form an equilateral triangle. Finally, note that the code defines column vectors, in accordance with most texts in which vectors correspond to column vectors.
