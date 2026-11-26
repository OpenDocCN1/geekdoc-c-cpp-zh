Finding, sorting, reversing, and the like are standard programming requirements that should not need to be programmed by every application. This is precisely why the STL supplies these functions in the form of STL algorithms that work well with containers using iterators to help a programmer with some of the most common requirements.

Some of the most used STL algorithms are

+   • **std::find**: Helps find a value in a collection.
+   • **std::find_if**: Helps find a value in a collection using a predicate supplied by the programmer.
+   • **std::reverse**: Reverses a collection.
+   • **std::remove_if**: Helps remove an item from a collection using a predicate supplied by the programmer.
+   • **std::transform**: Helps apply a transformation function supplied by the programmer to elements in a container.

These algorithms are template functions in the `std` namespace and require that the standard header `<algorithm>` be included.

# Interaction Between Containers and Algorithms Using Iterators

Let's examine how iterators seamlessly connect containers and the STL algorithms by using an example. The program shown in Listing 15.1 uses the STL sequential container `std::vector`, which is akin to a dynamic array, to store some integers and then find one in the collection by using the algorithm `std::find`. Note that iterators form a bridge connecting a container to an algorithm. Don't worry about the complexity of the syntax or functionality. Containers such as `std::vector` and algorithms such as `std::find` are discussed in detail in Lesson 17, "STL Dynamic Array Classes," and Lesson 23, "STL Algorithms," respectively. If you find this part complicated, you can skip this section for the moment and come back to it after reading those lessons.

Input

# Listing 15.1 Finding an Element and Its Position in a Vector

```
1: #include <iostream>
2: #include <vector>
3: #include <algorithm>
4: using namespace std;
5:
6: int main ()
7: {
8:   // A dynamic array of integers
9:   vector<int> intArray;
10:
```