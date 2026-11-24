
That is certainly simple, and the function will work correctly. But watch the output closely as you run the test program. The first few calls to the fib function are fast. For larger values, though, the program pauses an amazingly long time between outputs. That makes no sense. Armed with pen, paper, and a pocket calculator you could calculate these numbers pretty quickly, so it shouldn't take the computer anywhere near that long.

To see the problem, let us insert trace messages into the function:

### ch11/recursivefibtrace.py

```
1 ##
2 # This program prints trace messages that show how often the
3 # recursive function for computing Fibonacci numbers calls itself.
4 #
5
6 def main() :
7     n = int(input("Enter n: "))
8     for i in range(1, n + 1) :
9         f = fib(i)
10        print("fib(%d) = %d" % (i, f))
11
12 ## Computes a Fibonacci number.
13 # @param n an integer
14 # @return the nth Fibonacci number
15
16 def fib(n) :
17     print("Entering fib: n =", n)
18     if n <= 2 :
19         f = 1
20     else :
21         f = fib(n - 1) + fib(n - 2)
22     print("Exiting fib: n =", n, "return value =", f)
23     return f
24
25 # Start the program.
26 main()
```

### Program Run

```
Enter n: 6
Entering fib: n = 6
Entering fib: n = 5
Entering fib: n = 4
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Exiting fib: n = 4 return value = 3
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Exiting fib: n = 5 return value = 5
Entering fib: n = 4
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Exiting fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 4
Exiting fib: n = 4 return value = 3
Exiting fib: n = 6 return value = 8
fib(6) = 8
```

Figure 1 shows the pattern of recursive calls for computing fib(6). Now it is becoming apparent why the function takes so long. It is computing the same values over and over again. For example, the computation of fib(6) calls fib(4) twice and fib(3) three times. That is very different from the computation we would do with pencil and paper. There we would just write down the values as they are computed and add up the last two to get the next one until we reached the desired entry; no sequence value would ever be computed twice.

![](img/750b92790cdabe8df976962ba8bc905d_592_0.png)

Figure 1 Call Pattern of the Recursive Fib Function

If we imitate the pencil-and-paper process, then we get the following program:

### ch11/loopfib.py

```
##
# This program computes Fibonacci numbers using an iterative function.
#
def main() :
    n = int(input("Enter n: "))
    for i in range(1, n + 1) :
        f = fib(i)
        print("fib(%d) = %d" % (i, f))
## Computes a Fibonacci number.
# @param n an integer
# @return the nth Fibonacci number
#
def fib(n) :
    if n <= 2 :
        return 1
    else :
        olderValue = 1
        oldValue = 1
        newValue = 1
        for i in range(3, n + 1) :
            newValue = oldValue + olderValue
            olderValue = oldValue
            oldValue = newValue

    return newValue

# Start the program.
main()
```

### Program Run

```
Enter n: 50
fib(1) = 1
fib(2) = 1
fib(3) = 2
fib(4) = 3
fib(5) = 5
fib(6) = 8
fib(7) = 13
fib(8) = 21
...
fib(50) = 12586269025
```

This function runs *much* faster than the recursive version.
In this example of the fib function, the recursive solution was easy to program
because it exactly followed the mathematical definition, but it ran far more slowly
than the iterative solution, because it computed many intermediate results multiple
times.

Can you always speed up a recursive solution by changing it into a loop? Frequently, the iterative and recursive solution have essentially the same performance.
For example, here is an iterative solution for the palindrome test:

Occasionally, a recursive solution runs much slower than its iterative counterpart. However, in most cases, the recursive solution is only slightly slower.

```
def isPalindrome(text) :
    start = 0
    end = len(text) - 1
    while start < end :
        first = text[start].lower()
        last = text[end].lower()
        if first.isalpha() and last.isalpha() :
            if first == last :
                start = start + 1
                end = end - 1
            else :
                return False
        if not last.isalpha() :
            end = end - 1
        if not first.isalpha() :
            start = start + 1

    return True
```

This solution keeps two index variables: start and end. The first index starts at the beginning of the string and is advanced whenever a letter has been matched or a nonletter has been ignored. The second index starts at the end of the string and moves toward the beginning. When the two index variables meet, the iteration stops.

Both the iteration and the recursion run at about the same speed. If a palindrome has n characters, the iteration executes the loop between n/2 and n times, depending on how many of the characters are letters, because one or both index variables are moved in each step. Similarly, the recursive solution calls itself between n/2 and n times, because one or two characters are removed in each step.

In such a situation, the iterative solution tends to be a bit faster, because each recursive function call takes a certain amount of processor time. In principle, it is possible for a smart compiler to avoid recursive function calls if they follow simple patterns, but Python's compiler does not do that. From that point of view, an iterative solution is preferable.

> In many cases, a recursive solution is easier to understand and implement correctly and implement this can be an iterative solution.

However, many problems have recursive solutions that are easier to understand and implement correctly than their iterative counterparts. Sometimes there is no obvious iterative solution at all—see the example in the next section. There is a certain elegance and economy of thought to recursive solutions that makes them more appealing. As the computer scientist (and creator of the GhostScript interpreter for the PostScript graphics description language) L. Peter Deutsch put it: “To iterate is human, to recurse divine.”

![](img/750b92790cdabe8df976962ba8bc905d_594_0.png)

- 14. Is it faster to compute the triangle numbers recursively, as shown in Section 11.1, or is it faster to use a loop that computes 1 + 2 + 3 + ... + width?
- 15. You can compute the factorial function either with a loop, using the definition that n! = 1 x 2 x ... x n, or recursively, using the definition that 0! = 1 and n! = (n - 1)! x n. Is the recursive approach inefficient in this case?
- 16. To compute the sum of the values in a list, you can split the list in the middle, recursively compute the sums of the halves, and add the results. Compare the performance of this algorithm with that of a loop that adds the values.

Practice It Now you can try these exercises at the end of the chapter: R11.7, R11.9, P11.5, P11.25.

## 11.5 Permutations

> The permutations of a string can be obtained more naturally through recursion than with a loop.

In this section, we will study a more complex example of recursion that would be difficult to program with a simple loop. (As Exercise P11.15 shows, it is possible to avoid the recursion, but the resulting solution is quite complex, and no faster). We will design a function that lists all permutations of a string. A permutation is simply a rearrangement of the letters in the string.

![](img/750b92790cdabe8df976962ba8bc905d_595_0.png)

For example, the string "eat" has six permutations (including the original string itself):

```
"eat"
"eta"
"aet"
"ate"
"tea"
"tae"
```

Now we need a way to generate the permutations recursively. Consider the string "eat". Let's simplify the problem. First, we'll generate all permutations that start with the letter "e", then those that start with "a", and finally those that start with "t". How do we generate the permutations that start with "e"? We need to know the permutations of the substring "at". But that's the same problem—to generate all permutations—with a simpler input, namely the shorter string "at". Thus, we can use recursion. Generate the permutations of the substring "at". They are

```
"at"
"ta"
```

For each permutation of that substring, prepend the letter "e" to get the permutations of "eat" that start with "e", namely

```
"eat"
"eta"
```

Now let's turn our attention to the permutations of "eat" that start with "a". We need to produce the permutations of the remaining letters, "et". They are:

```
"et"
"te"
```

We add the letter "a" to the front of the strings and obtain

```
"aet"
"ate"
```

We generate the permutations that start with "t" in the same way.

That's the idea. The implementation is fairly straightforward. In the permutations function, we loop through all positions in the word to be permuted. For each of them, we compute the shorter word that is obtained by removing the ith letter:

```
shorter = word[:i] + word[i + 1 :]
```

We compute the permutations of the shorter word:

```
shorterPermutations = permutations(shorter)
```

Finally, we add the removed letter to the front of all permutations of the shorter word.

```
for s in shorterPermutations :
    result.append(word[i] + s)
```

As always, we have to provide a special case for the simplest strings. The simplest possible string is the empty string, which has a single permutation—itself.

Here is the complete program:

### ch11/permutations.py

```
1 ##
2 # This program computes permutations of a string.
3 #
```
