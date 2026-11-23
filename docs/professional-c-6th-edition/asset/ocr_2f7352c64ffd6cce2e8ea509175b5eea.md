# Things to Remember

+   - Overloading stream operators, because they are commonly overloaded operators, and are conceptually unique
+   - What a functor is (a callable object) and how to create one
+   - What the benefit is of making a class's function call operator `static` (C++23)
+   - Choosing between a member function operator and a global function
+   - How some operators can be expressed in terms of others (for example, `operator<=` can be written by negating the result of `operator>`)
+   - The multidimensional subscript operator and what it can be used for (C++23)
+   - The fact that you can define your own user-defined literals, but without the syntactical details

# Types of Questions

It's impossible to predict the exact questions that you'll get, but the number of operators is finite. As long as you've seen an example of overloading each operator that makes sense to overload, you'll do fine!

One possible question is to write a simple class, for instance, a `Fraction` class to store mathematical fractions. The interviewer might then ask you to add support for some operators such as addition and subtraction. If you're unsure how to add or subtract fractions, ask the interviewer as that's not the point of the question; the point is writing overloaded operators.

Besides asking you to implement an overloaded operator, you could be asked high-level questions about operator overloading. A find-a-bug question could contain an operator that is overloaded to do something that is conceptually wrong for that particular operator. In addition to syntax, keep the use cases and theory of operator overloading in mind.

# CHAPTERS 16–20 AND 25: THE STANDARD LIBRARY

As you've seen, certain aspects of the Standard Library can be difficult to work with. Few interviewers would expect you to recite the details of Standard Library classes unless you claim to be a Standard Library expert. If you know that the job you're interviewing for makes heavy use of the Standard Library, you might want to write some Standard Library code the day before to refresh your memory. Otherwise, recalling the high-level design of the Standard Library and its basic usage should suffice.

# Things to Remember

+   - The different types of containers and their relationships with iterators
+   - Use of `vector`, which is the most frequently used Standard Library class
+   - The `span` class and why you should use it
+   - What an `mdspan` is (C++23)