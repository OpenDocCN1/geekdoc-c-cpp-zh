+   3. There is no provision for stopping the recursion. When a number < 10 isn't 8, then the function should return False and stop.

```
4. def pow2(n) :
    if n == 0 :
        return 1
    else :
        return 2 * pow2(n - 1)
```

+   5. mystery(4) calls mystery(3)
+   mystery(3) calls mystery(2)
+   mystery(2) calls mystery(1)
+   mystery(1) calls mystery(0)
+   mystery(0) returns 0.
+   mystery(1) returns 0 + 1 * 1 = 1
+   mystery(2) returns 1 + 2 * 2 = 5
+   mystery(3) returns 5 + 3 * 3 = 14
+   mystery(4) returns 14 + 4 * 4 = 30

+   6. In this problem, any decomposition will work fine. We can remove the first or last character and then remove punctuation marks from the remainder. Or we can break the string in two substrings, and remove punctuation marks from each.

+   7. If the last character is a punctuation mark, then you simply return the shorter string with punctuation marks removed. Otherwise, you reattach the last character to that result and return it.

+   8. The simplest input is the empty string. It contains no punctuation marks, so you simply return it.

+   9. If str is empty, return str.
+   last = last letter in str
+   simplerResult = removePunctuation(
+       str with last letter removed)
+   If last is a punctuation mark
+       Return simplerResult.
+   Else
+       Return simplerResult + last.

+   10. Only one function can have a given name. In order to separate the two, one has to be called by a different name. Here we chose substringIsPalindrome because it is testing a substring.

+   11. When start > end, that is, when the investigated string is either empty or has length 1.

+   12. The function sumHelper(a, start) adds a[start] and sumHelper(a, start + 1).

+   13. sum(a) can compute a[0] + sum(a[1:]). But it is inefficient to make a slice of the list in each step.

+   14. The loop is slightly faster. It is even faster to simply compute width * (width + 1) / 2.

+   15. No, the recursive solution is about as efficient as the iterative approach. Both require n - 1 multiplications to compute n!.

+   16. The recursive algorithm performs about as well as the loop. Unlike the recursive Fibonacci algorithm, this algorithm doesn't call itself again on the same input. For example, the sum of the list [1, 4, 9, 16, 25, 36, 49, 64] is computed as the sum of [1, 4, 9, 16] and [25, 36, 49, 64], then as the sums of [1, 4], [9, 16], [25, 36], and [49, 64], which can be computed directly.

+   17. They are b followed by the six permutations of eat, e followed by the six permutations of bat, a followed by the six permutations of bet, and t followed by the six permutations of bea.

+   18. Change if len(word) == 0 to if len(word) <= 1, because a word with a single letter is also its sole permutation.

+   19. An iterative solution would have a loop whose body computes the next permutation from the previous ones. But there is no obvious mechanism for getting the next permutation. For example, if you already found permutations eat, eta, and aet, it is not clear how you use that information to get the next permutation. Actually, there is an ingenious mechanism for doing just that, but it is far from obvious—see Exercise P11.15.

+   20. We want to check whether any queen[i] attacks any queen[j], but attacking is symmetric. That is, we can choose to compare only those for which i < j (or, alternatively, those for which i > j). We don't want to call the attacks function when i equals j; it would return true.

+   21. One solution:

![](bbox=[0.65, 0.84, 0.72, 0.89])