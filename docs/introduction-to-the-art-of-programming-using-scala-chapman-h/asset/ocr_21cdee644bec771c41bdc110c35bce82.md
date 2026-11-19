# 27.2.9 Substitute Algorithm

The last refactoring to be considered in this chapter is “Substitute Algorithm.” There are many different reasons why your first choice of an algorithm for some part of a problem might not wind up being ideal. A simple example that the author dealt with was a sort algorithm for a small number of data values. By default, the built-in sort from the libraries was selected. It was easy to use, and it was a well-tuned, general purpose merge sort algorithm. One of the language library writers had certainly worked hard to make it efficient. However, when the full application was completed, performance turned out to be quite poor. Profiling indicated that an inordinate amount of time was being spent in the sort. A simple insertion sort written with the specific comparison required for that code was put in place instead. This switch of algorithm did not alter the final results of the program at all. However, it led to a remarkable improvement in speed.

When you first solve a problem you are likely to use whatever is easiest to write correctly. That is exactly what you should do because most of the time that will work best and be the easiest to maintain. There are situations where your initial guesses about the nature of the data will be incorrect and different approaches turn out to be significantly faster. Optimizing for speed is one of the last things you should do in developing a program and even then it should only be done when you know that it is required. A well-known quote from Donald Knuth is that “We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil”. [7] When you do come to realize that an early choice of algorithm is slowing things down in an unacceptable way, do not be afraid to refactor the code and put in a different algorithm that is better suited for the specific task at hand.

# 27.3 End of Chapter Material

# 27.3.1 Summary of Concepts

+   • Smells
+   
+   – Something in the code that makes it less than ideal.
+   
+   – Sometimes related to a specific piece of code, but often deals with structure and includes many distributed elements.
+   
+   – They often build up over time as code is modified.
+   
+   – Make code harder to work with and maintain.

+   • Refactoring
+   
+   – The act of changing the structure of code or how it works without changing the end behavior.
+   
+   – Can be done to remove smells.
+   
+   – Also done to help change the structure of code to allow new features to be implemented.
+   
+   – Many IDEs include certain options for automatic refactoring.