Input: S=[s_1, ..., s_n] for odd n
Output: Median m of S.

+   1. Pick n^{3/4} random elements of S (with replacement). Let R be this multiset.

+   2. Sort R

+   3. Let l be \frac{1}{2}n^{3/4} - \sqrt{n} smallest of R, & u be \frac{1}{2}n^{3/4} + \sqrt{n} smallest of R.

+   4. Let C = \{x \in S: l \le x \le u\} & S_{<l} & S_{>u}
+   Find by 1 scan of S.

+   5. If |S_{<l}| > \frac{n}{2} or |S_{>u}| > \frac{n}{2}
+   then output FAIL.

+   6. If |C| \le 4n^{3/4} then sort C
+   else output FAIL.

+   7. Output (\frac{n}{2} - |S_{<l}|)^{th} smallest of C.