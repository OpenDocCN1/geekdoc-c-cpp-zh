# # CHAPTER 8 Searching and Sorting Arrays

+   - 8.1 Focus on Software Engineering: Introduction to Search Algorithms
+   - 8.2 Focus on Problem Solving and Program Design: A Case Study
+   - 8.3 Focus on Software Engineering: Introduction to Sorting Algorithms
+   - 8.4 Focus on Problem Solving and Program Design: A Case Study
+   - 8.5 If You Plan to Continue in Computer Science: Sorting and Searching vectors

# ## Focus on Software Engineering: Introduction to Search Algorithms

**CONCEPT:** A search algorithm is a method of locating a specific item in a larger collection of data. This section discusses two algorithms for searching the contents of an array.

It's very common for programs not only to store and process data stored in arrays, but to search arrays for specific items. This section will show you two methods of searching an array: the linear search and the binary search. Each has its advantages and disadvantages.

# ### The Linear Search

The linear search is a very simple algorithm. Sometimes called a sequential search, it uses a loop to sequentially step through an array, starting with the first element. It compares each element with the value being searched for, and stops when either the value is found or the end of the array is encountered. If the value being searched for is not in the array, the algorithm will unsuccessfully search to the end of the array.