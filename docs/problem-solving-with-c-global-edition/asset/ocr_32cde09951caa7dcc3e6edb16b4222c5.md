list the current item, and a member function that returns the nth item on the list given n as an argument. (Number items as in arrays, so that the first item is the 0th item, the next is item number 1, and so forth.)

Note that there are situations in which some of these function actions are not possible. For example, an empty list has no first item, and there is no item after the last item in any list. Be sure to test for the empty list and handle it appropriately. Be sure to test for the beginning and end of the list and handle these cases appropriately. Write a suitable test program to test this class template.

+   2. Write a template for a function that has a parameter for a vector, and two other parameters of type integer that indicates certain positions in the vector whose values are to be exchanged. If the given positions are on the vector then the function interchanges the values stored in the specified positions and returns the interchanged vector. If the positions are not in the vector the function prints the relevant error message. The first position on the vector is position 0, the next is 1, and so forth. The type of the items on the vector should be a type parameter that is a template-based type.

+   3. Redo Practice Program 3 in Chapter 7, but his time make the function swapFrontBack a template function with a type parameter for the base type of the array. It would help if you first did the nontemplate version; in other words, it would help if you first did the Practice Program 3 in Chapter 7, if you have not already done it.

+   4. Display 17.3 gives a template function for sorting an array using the selection sort algorithm. Write a similar template function for sorting an array, but this time use the bubble sort algorithm as described in Display 7.13 of Chapter 7. The code snippet there describes the nontemplate version of bubble sorting an array. Your task is to write a corresponding template version for the bubble sort algorithm. Write a test program that tests your function against different arrays that stores different types of data.

+   5. (This project requires that you know what a stack is and how to use dynamic arrays. Stacks are covered in Chapter 14; dynamic arrays are covered in Chapter 9. This is an appropriate project only if you have covered Chapters 9 and 14.)

Write a template version of a stack class. Use a type parameter for the type of data that is stored in the stack. Use dynamic arrays to allow the stack to grow to hold any number of items.

+   6. Write a template version of a class that implements a priority queue. Queues are discussed in Chapter 13 and priority queues are discussed in Chapter 18. To summarize, a priority queue is essentially a list of items