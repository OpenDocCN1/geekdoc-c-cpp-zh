Then
- Increment the current position.
- Compute the tail string that contains all letters except for the current one.
- Make a new permutation iterator for the tail string.
You are done when the current position has reached the end of the string.

# P11.15 The following program generates all permutations of the numbers 0, 1, 2, ..., n - 1, without using recursion.

```
def main() :
    NUM_ELEMENTS = 4
    a = list(range(NUM_ELEMENTS + 1))
    print(a)
    while nextPermutation(a) :
        print(a)
```

```
def nextPermutation(a) :
    i = len(a) - 1
    while i > 0 :
        if a[i - 1] < a[i] :
            j = len(a) - 1
            while a[j - 1] > a[j] :
                j = j - 1
            swap(a, i - 1, j)
            reverse(a, i, len(a) - 1)
            return True
        i = i - 1
    return False
```

```
def reverse(a, i, j) :
    while i < j :
        swap(a, i, j)
        i = i + 1
        j = j - 1
```

```
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp
```

```
main()
```

The algorithm uses the fact that the set to be permuted consists of distinct numbers. Thus, you cannot use the same algorithm to compute the permutations of the characters in a string. You can, however, use this program to get all permutations of the character positions and then compute a string whose ith character is word[a[i]]. Use this approach to reimplement the permutations function of Section 11.5 without recursion.

# P11.16 Extend the expression evaluator in Section 11.7 so that it can handle the % operator as well as a “raise to a power” operator ^. For example, 2 ^ 3 should evaluate to 8. As in mathematics, raising to a power should bind more strongly than multiplication: 5 * 2 ^ 3 is 40.

# P11.17 Implement an iterator that produces the moves for the Towers of Hanoi puzzle described in Worked Example 11.2. Provide methods hasMoreMoves and nextMove. The