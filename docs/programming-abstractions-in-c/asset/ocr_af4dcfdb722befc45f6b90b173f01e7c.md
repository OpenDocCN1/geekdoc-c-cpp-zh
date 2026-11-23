19. What is the standard idiomatic pattern used in C++ to traverse a linked list?

20. Which editor operations require linear time in the linked-list representation of the editor buffer? What makes those operations slow?

21. What is a time-space tradeoff?

22. What modification can you make to the linked-list structure so that all six of the editor operations run in constant time?

23. What is the major drawback to the solution you offered in your answer to question 22? What can you do to improve the situation?

# Exercises

1. One way to reduce the cost of the array-based implementation is to change the representation from a dynamic array of characters to a dynamic array of lines, each of which is a dynamic array of characters that ends with the newline character, which is written in C++ as “\n”. Using this design, for example, the palindromic paragraph

A man,
A plan,
A canal,
Panama!

would look something like this:

![](bbox=[0.398, 0.545, 0.802, 0.705])

Rewrite the EditorBuffer class so that it uses this new representation. In doing so, you will need to keep the following points in mind:

+   • You will need to store length and capacity information for each of the dynamic arrays. This information is not shown in the diagram, and you will have to figure out how best to include it in the data structure.