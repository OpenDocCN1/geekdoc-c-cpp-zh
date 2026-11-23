+   10. Write a template-based class that implements a set of items. A set is a collection of items in which no item occurs more than once. Internally, you may represent the set using the data structure of your choice (for example, list, vector, arrays, etc.). However, the class should externally support the following functions:
+   
+   a. Add a new item to the set. If the item is already in the set then nothing happens.
+   b. Remove an item from the set.
+   c. Remove the number of items in the set.
+   d. Determine if an item is a member of the set.
+   e. Return a pointer to a dynamically created array containing each item in the set. The caller of this function is responsible for deallocating the memory.

Test your class by creating different sets of different data types (for example, strings, integers, or other classes). If you add objects to your set, then you may need to overload the == and != operators for the object’s class so your template-based set class can properly determine membership.

11. This project requires that you complete Programming Project 10 from this chapter and Programming Project 11 from Chapter 14. Programming Project 11 asked you to write a program to find all permutations of a set. Modify the program so that it generates permutations given an instance of the template-based set class defined in Programming Project 10. You may wish to also use your template-based set class to help simplify the implementation of the permutation algorithm itself.

The algorithm requires that you store a set of lists. C++ allows you to create a set of lists with your template-based set class. For example, myset<vector<T> > will define a set containing a vector of type T. Be careful to place a space between the last two >’s, or the compiler may get confused. The code myset<vector<T>> without a space will likely produce a compiler error.

Your program should print all permutations of sets of several different sizes and comprised of several different types of data (for example, a set of three integers, a set of four strings, or a set of five doubles).

12. In this chapter we used only a single template class type parameter. C++ allows you to specify multiple type parameters. For example, the following code specifies that the class accepts two type parameters:

```
template<class T, class V>
class Example
{
    ...
}
```