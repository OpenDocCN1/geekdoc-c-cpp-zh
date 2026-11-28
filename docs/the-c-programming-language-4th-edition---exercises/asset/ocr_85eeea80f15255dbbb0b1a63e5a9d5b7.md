functionality offered by the nonstandard `vector` but not by the standard `vector`?

+   1. [15] (\*1.5) What is seriously wrong with this function?:
+      ```cpp
+      void duplicate(vector<string&> v)
+      // not the way to do it
+      {
+         for (auto p = v.begin(); p!=v.end(); ++v)
+            v.insert(p, *p);
+      }
+      ```
+      Outline the possible behavior of `duplicate_elements()` for a `vector<string>` with the three elements `don't` `do` `this`.
+      [16] (\*2.5) Understand the “Big-” notation (§31.3). Do some measurements of operations on standard containers to determine the constant factors involved.
+      [17] (\*2) Many phone numbers don't fit into a `long`. Write a `phone_number` type and a class that provides a set of useful operations on a container of `phone_numbers`.
+      [18] (\*2) Write a program that lists the distinct words in a file in alphabetical order. Make two versions: one in which a word is simply a whitespace-separated sequence of characters and one in which a word is a sequence of letters separated by any sequence of non-letters.
+      [19] (\*2.5) Implement a simple solitaire card game.
+      [20] (\*1.5) Implement a simple test of whether a word is a palindrome (that is, if its representation is symmetric; examples are `ada`, `otto`, and `tot`). Implement a simple test of whether an integer is a palindrome. Implement a simple test of whether a sentence is a palindrome. Generalize.
+      [21] (\*1.5) Define a queue using `only` `two` `stacks`.
+      [22] (\*1.5) Define a stack similar to `stack` (§31.3.6), except that it doesn't copy its underlying container and that it allows iteration over its elements.
+      [23] (\*3) Your computer will have support for concurrent activities through the concept of a thread, task, or process. Figure out how that is done. The concurrency mechanism will have a concept of locking to prevent two tasks accessing the same memory simultaneously. Use the machine's locking mechanism to implement a lock class.
+      [24] (\*2.5) Read a sequence of dates such as `Dec85`, `Dec50`, `Jan76`, etc., from input and then output them so that later dates come first. The format of a date is a three-letter month followed by a two-digit year. Assume that all the years are from the same century.
+      [25] (\*2.5) Generalize the input format for dates to allow dates such as `Dec1985`, `12/3/1990`, `(Dec,30,1950)`, `3/6/2001`, etc. Modify exercise §X.32[24] to cope with the new formats.
+      [26] (\*1.5) Use a `bitset` to print the binary values of some numbers, including `0`, `1`, `-1`, `18`, `-18`, and the largest positive `int`.
+      [27] (\*1.5) Use `bitset` to represent which students in a class were present on a given day. Read the `bitsets` for a series of 12 days and determine who was present every day. Determine which students were present at least 8 days.
+      [28] (\*2) Implement and test a doubly-linked list so that an empty list takes up only the space for a `Link*`.
+      [29] (\*1.5) Write a `List` of pointers that `deletes` the objects pointed to when it itself is destroyed or if the element is removed from the `List`.
+      [30] (\*1.5) Given a `stack` object, print its elements in order (without changing the value of the stack).