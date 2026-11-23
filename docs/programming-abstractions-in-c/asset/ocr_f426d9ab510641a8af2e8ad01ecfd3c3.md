# FIGURE 11-5 Implementation of selection sort using a comparison function

```
/* Function: sort
 * Usage: sort(vec, cmp);
 *
 * Sorts the vector of strings using the client-specified comparison
 * function cmp to determine the ordering.  The comparison function
 * takes two strings, s1 and s2, and returns an integer whose sign
 * indicates the result of the comparison.  If s1 and s2 are equal,
 * the comparison function must return 0.  If s1 comes before s2 in
 * the ordering, the comparison function must return some integer less
 * than 0.  If s1 comes after s2, the comparison function returns an
 * integer greater than 0.
 */
void sort(Vector<string>& vec, int (*cmp)(string, string)) {
   int n = vec.size();
   for (int lh = 0; lh < n; lh++) {
      int rh = lh;
      for (int i = lh + 1; i < n; i++) {
         if (cmp(vec[i], vec[rh]) < 0) rh = i;
      }
      string tmp = vec[lh];
      vec[lh] = vec[rh];
      vec[rh] = tmp;
   }
}
/* Function: compareIgnoringCase
 * Usage: sort(vec, compareIgnoringCase);
 *
 * Returns an integer whose sign indicates the relationship between
 * the strings s1 and s2 when considered without regard to case.
 * In most cases, this function is not called explicitly but is instead
 * passed to the sort function or some other utility that requires a
 * comparison function.  This implementation adopts the simple but
 * inefficient tactic of converting the entire string to lowercase
 * and then comparing the result using the relational operators for
 * the string class.
 */
int compareIgnoringCase(string s1, string s2) {
   s1 = toLowerCase(s1);
   s2 = toLowerCase(s2);
   if (s1 == s2) return 0;
   if (s1 < s2) return -1;
   return 1;
}
```