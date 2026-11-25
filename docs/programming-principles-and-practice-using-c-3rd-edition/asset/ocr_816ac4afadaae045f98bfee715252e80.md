# Exercises

+   1. Rewrite the word-counting program from §20.2 to not distinguish between uppercase and lowercase letters and to treat punctuation characters as whitespace.
+   2. In the Fruit example (§20.5), we copy Fruits into the set. What if we didn't want to copy the Fruits? We could have a set<Fruit*> instead. However, to do that, we'd have to define a comparison operation for that set. Implement the Fruit example using a set<Fruit*, Fruit_comparison>. Discuss the differences between the two implementations.
+   3. Take the word-frequency example from §20.2 and modify it to output its lines in order of frequency (rather than in lexicographical order). An example line would be 3: C++ rather than C++: 3.
+   4. Read a file of integers into a vector. Measure how long the reading took. Use chrono (§20.4). Sort the vector, and measure how long the sorting took. You will need a large file to get any useful data. Generate the file of at least a million integers using random (§20.4).
+   5. Read the file of integers from the previous exercise into a set. Measure how long the reading and creation of the set took.
+   6. Do the previous exercise with an unsorted_set. Did the timings from this and the previous two exercises match your expectations?
+   7. Repeat the previous three exercises with a file of random character strings. Each string should contain only letters and digits. Each string should have between 4 and 24 characters.
+   8. Read a sequence of (name,height) pairs into a map. Names should be represented as strings and heights by ints. Output the pairs lexicographically sorted by name. Print a name : height per line.
+   9. Output the pairs from the previous exercise sorted by height in decreasing order (tallest first).
+   10. Read the lines from a file of text and output the unique lines (once only). Hint: read the lines into a map and output a line only if it hasn't been seen before. This is the AWK program {a[$0]++}.
+   11. Build a map of (English word, Spanish word) pairs of words with equivalent meaning. Each word is a string. Read the pairs from a file, and display them on the screen. A couple of dozen pairs will do. Give a user the choice of displaying the words in English lexicographical order or Spanish lexicographical order.
+   12. Repeat the previous exercise, but handle cases where a word has more than one meaning. For example, (sheet,hoja) and (leaf,hoja). Hint: multimap.

# Postscript

Choosing an appropriate data structure to hold an application's data is key to simplifying the code and to maximizing performance. Thick books have been written about this. Here, we focus on a few container types that are often good choices: map, unordered_map, set, array, string, and of course vector. These are, in fact, relatively simple and therefore compact and fast. The extensive parameterization makes them extremely flexible. Their design and implementation techniques provide a useful pattern for the development of more specific containers.