+   12. An integer may be added or subtracted from a pointer. The pointer is incremented or decremented by that integer times the size of the element to which the pointer points.

+   13. A pointer argument can be passed by value or by reference.

+   14. A pointer may be returned from a function. But you should not return the address of a local variable from a function, because a local variable is destroyed after the function is returned.

+   15. The new operator can be used to allocate persistent memory on the heap.

+   16. You should use the delete operator to release the memory created using the new operator, when the memory is no longer needed.

+   17. You can use pointers to reference an object and access object data fields and invoke functions.

+   18. You can create objects dynamically in a heap using the new operator.

+   19. The keyword this can be used as a pointer to the calling object.

+   20. Destructors are the opposite of constructors.

+   21. Constructors are invoked to create objects, and destructors are invoked automatically when objects are destroyed.

+   22. Every class has a default destructor, if the destructor is not explicitly defined.

+   23. The default destructor does not perform any operations.

+   24. Every class has a default copy constructor, if the copy constructor is not explicitly defined.

+   25. The default copy constructor simply copies each data field in one object to its counterpart in the other object.

# Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

# PROGRAMMING EXERCISES

# Sections 11.2-11.11

+   11.1 (Analyze input) Write a program that first reads an integer for the array size, then reads numbers into the array, counts the even numbers and the odd numbers and displays them.

+   **11.2 (Print the consonants) Write a program that first reads an integer for the array size, then reads characters into the array, and displays the consonants (i.e., a character is displayed only if it is a consonant. (Hint: Read a character and store it to an array if it is not a vowel. If the character is a vowel, discard it. After the input, the array contains only the consonants.)