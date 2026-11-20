+   - ints(long)—creates an IntStream with the specified number of random ints.
+   - ints(int, int)—creates an IntStream for an infinite stream of random int values in the half-open range starting with the first argument and up to, but not including, the second argument.
+   - ints(long, int, int)—creates an IntStream with the specified number of random int values in the range starting with the first argument and up to, but not including, the second argument.

Line 13 uses the last overloaded version of ints (which we introduced in Section 17.6) to create an IntStream of 60,000,000 random int values in the range 1–6.

# Converting an IntStream to a Stream<Integer>

We summarize the roll frequencies in this example by collecting them into a Map<Integer, Long>—in which each Integer key is a side of the die and each Long value is the frequency of that side. Unfortunately, Java does not allow primitive values in collections, so to summarize the results in a Map, we must first convert the IntStream to a Stream<Integer>. We do this by calling IntStream method boxed.

# Summarizing the Die Frequencies

Lines 15–16 call Stream method collect to summarize the results into a Map<Integer, Long>. The first argument to Collectors method groupingBy (line 15) calls static method identity from interface Function, which creates a Function that simply returns its argument. This allows the actual random values to be used as the Map’s keys. The second argument to method groupingBy counts the number of occurrences of each key.

# Displaying the Results

Lines 17–18 call the resulting Map’s forEach method to display the summary of the results. This method receives an object that implements the BiConsumer functional interface as an argument. Recall that for Maps, the first parameter represents the key and the second represents the corresponding value. The lambda in lines 17–18 uses parameter face as the key and frequency as the value, and displays the face and frequency.

# 17.15 Infinite Streams

A data structure, such as an array or a collection, always represents a finite number of elements—all the elements are stored in memory, and memory is finite. Of course, any stream created from a finite data structure will have a finite number of elements, as has been the case in this chapter’s prior examples.

Lazy evaluation makes it possible to work with infinite streams that represent an unknown, potentially infinite, number of elements. For example, you could define a method nextPrimeTime that produces the next prime number in sequence every time you call it. You could then use this to define an infinite stream that conceptually represents all prime numbers. However, because streams are lazy until you perform a terminal operation, you can use intermediate operations to restrict the total number of elements that are actually calculated when a terminal operation is performed. Consider the following pseudocode stream pipeline: