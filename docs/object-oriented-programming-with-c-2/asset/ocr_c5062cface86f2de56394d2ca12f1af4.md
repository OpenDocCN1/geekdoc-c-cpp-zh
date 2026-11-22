```
// Display the content of array A after sorting
for(int i=0; i<4; i++)
cout<<A[i]<<"/t";
cout<<endl;

// Sort the array without using function object
sort (B, B+5);

// Display the content of array B after sorting
for (int i=0; i<4; i++)
cout<<B[i]<<"/t";
cout<<endl;
```

# Explanation

In Program 23.4, A and B are the two arrays to be sorted. Array A is sorted in ascending order with the help of function object greater<int>() with sort() algorithm and array B is sorted without using function object in descending order.

# SUMMARY

+   - STL is a part of C++ standard library available with most of the compiler and contains features and functions for generic programming.
+   - Major components of STL are containers, iterators and algorithms.
+   - Containers are categorized into sequence containers, associated containers and derived containers. Each of the containers holds objects of same type. Container defines number of functions for manipulating the data items stored such as copying, searching, sorting, merging, etc.
+   - Iterators are similar to pointer used to access the data items of container. They are the interface between containers and algorithms. They can be moved from one data item to next
+   - Algorithms are available in the header file <algorithm>.
+   - Function objects are functions embedded in a class and behaves like objects. They are used as arguments with various algorithms and container.

# REVIEW QUESTIONS

+   - 23.1 What is STL? Discuss its significance.
+   - 23.2 List the components of STL.
+   - 23.3 What is a container? List the different categories of containers.
+   - 23.4 What is an iterator? What is its function?
+   - 23.5 List the characteristics of iterators.