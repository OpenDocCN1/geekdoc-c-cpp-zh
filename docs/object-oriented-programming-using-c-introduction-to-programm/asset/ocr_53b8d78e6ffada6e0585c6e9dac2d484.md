![](bbox=[0.196, 0.116, 0.683, 0.432])

Figure 11-28 Output of program in Figure 11-27

You can see from Figure 11-28 that when you use the showList() function, each list appears correctly no matter how many elements the array contains. With both showList() and showFirst(), each element of each array appears in the proper format, integers and doubles appear in the usual way that they appear within C++, and Books and Clients appear as their overloaded insertion operators were programmed.

Understand that you usually would not create an application that displayed such diverse types as integers, doubles, Books, and Clients. Instead, you would most often use the Array class with integers in one application, Books in another, and so on. The beauty of having the container class at your disposal is that you don't have to re-create similar code every time you want to display an array of a different type of object. Instead, you can use one set of easy-to-remember function names to display any type of array.

If the Array class is carefully constructed, and new member functions are added as needed by various applications, you can handle any type of array. You might find it useful to add functions to the Array class such as any of the following:

+   » a function that displays the last element in an array
+   » a function that displays an element in a specified position in an array
+   » a function that reverses the order of elements in array
+   » a function that sorts the elements in an array in ascending or descending order
+   » a function that removes duplicate elements from an array

In future applications, whether you create arrays of people, equipment, college courses, or any other items, you will have tried-and-true methods for performing common tasks with the arrays. For example, you have probably already written code that, by mistake, failed to display