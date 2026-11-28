
Give an example of how you would use int as the data type in the declaration of a List object. (Assume the class has a default constructor.)

16.11 In the following Rectangle class declaration, the width, length, and area members are of type double. Rewrite the class as a template that will accept any numeric type for these members.

```cpp
class Rectangle
{
   private:
      double width;
      double length;
      double area;

   public:
      void setData(double w, double l)
         { width = w; length = l;}
      void calcArea()
         { area = width * length; }
      double getWidth()
         { return width; }
      double getLength()
         { return length; }
      double getArea()
         { return area; }
};
```

## 16.5 Introduction to the Standard Template Library

CONCEPT: The Standard Template Library contains many templates for useful algorithms and data structures.

In addition to its run-time library, which you have used throughout this book, C++ also provides a library of templates. The Standard Template Library (or STL) contains numerous templates for implementing data types and algorithms.

The most important data structures in the STL are the containers and iterators. A container is a class that stores data and organizes it in some fashion. An iterator is an object that works like a pointer and allows access to items stored in containers.

### Sequential Containers

There are two types of container classes in the STL: sequential containers and associative containers. Sequential containers store items in the form of sequences, meaning that there is a natural way to order the items by their position within the container. An array is an example of a sequential container. The STL provides the three sequential containers shown in Table 16-1.

### Table 16-1 STL Sequential Containers

| Container Name | Description |
| :--- | :--- |
| vector | A sequence of items implemented as an array that can automatically grow as needed during program execution. Items can be efficiently added and removed from the vector at its end. Insertions and removals from the middle or beginning of the vector are not as efficient. |
| deque | A sequence of items that has a front and a back: items can be efficiently added or removed from the front and back. Insertions and removals in the middle of a deque are not as efficient. |
| list | A sequence of items that allows quick additions and removals from any position. |

Because a sequential container organizes the items it stores as a sequence, it can be said to have a _front_ and a _back_. A container is said to provide _random access_ to its contents if it is possible to specify a position of an item within the container and then jump directly to that item without first having to go through all the items that precede it in the container.

Positions used in random access are usually specified by giving an integer specifying the position of the desired item within the container. The integer may specify a position relative to the beginning of the container, the end of the container, or relative to some other position. Arrays and vectors are examples of sequential containers that provide random access.

### Associative Containers

Sequential containers use the position of an item within the sequence to access their data. In contrast, associative containers associate a _key_ with each item stored, and then use the key to retrieve the stored item. A telephone book is an example of an associative container; the values stored are telephone numbers, and each telephone number is associated with a name. The name can later be used as a key to look up, or retrieve, the telephone number. The STL provides four associative containers, as shown in Table 16-2.

### Table 16-2 STL Associative Containers

| Container Name | Description |
| :--- | :--- |
| set | Stores a set of keys. No duplicate values are allowed. |
| multiset | Stores a set of keys. Duplicates are allowed. |
| map | Maps a set of keys to data elements. Each key is associated with a unique data element, and duplicate keys are not permitted. |
| multimap | Maps a set of keys to data elements. The same key may be associated with multiple values. |

A map is a container that requires each value stored to be associated with a key. Each key may be associated with only one value; once a key is used, no other value with the same key may be added to the map. A multimap is like a map, except a key may be associated with multiple values.

A set is like a map in which only keys are stored, with no associated values. No item may be stored twice in a set: that is, duplicates are not permitted. A multiset is like a set in which duplicates are permitted.

### Iterators

![](img/9245f44394d422ccff065269d9e9978e_1028_0.png)

Iterators are objects that behave like pointers. They are used to access items stored in containers. A typical iterator is an object of a class declared inside a container class. The iterator overloads pointer operators such as the increment operator ++ , the decrement operator -- , and the dereferencing operator * in order to provide pointer-like behavior.

Each STL container object provides member functions begin() and end() that return the beginning and ending iterators for the object. The begin() iterator points to the item at the beginning of the container if the container is nonempty, while the end() iterator points to just past the end of the container. More details on the use of these iterators will be given later.

### Table 16-3 Iterator Types

| Iterator Type | Description |
|---|---|
| Forward | Can only move forward in a container (uses the ++ operator). |
| Bidirectional | Can move forward or backward in a container (uses the ++ and -- operators). |
| Random-access | Can move forward and backward, and can jump to a specific data element in a container. |
| Input | Can be used with cin to read information from an input device or a file. |
| Output | Can be used with cout to write information to an output device or a file. |

### The Use of Iterators

Let us consider the use of iterators, including begin() and end(), to access items stored in an STL container.

Because an iterator is an object of an inner class called iterator that is defined inside a container class, the use of the scope resolution operator is necessary to obtain an iterator for a given container. For example, to define an iterator object iter that will work with a class of type vector<int>, we write:

```cpp
vector<int>::iterator iter;
```

To define an iterator for a vector of int and have it initialized to the beginning of the container vect, we write:

```cpp
vector<int> vect;
vector<int>::iterator iter = vect.begin();
```

Once an iterator is defined and made to point to the beginning of the container, the items in the container at the position of the iterator can be accessed by dereferencing the iterator. An iterator can be made to move to the next item in the container by incrementing it, and if the iterator is bidirectional, it can be made to move to the previous element by decrementing it. For example, the statements

```cpp
cout << *iter;
iter++;
```

print the value of an element in the container and then move the iterator to the next element.

Because the end iterator does not point to a legitimate element, an iterator whose value is end() should not be dereferenced. Program 16-13 illustrates the use of iterators with vector containers.

### Program 16-13

```cpp
// This program provides a simple demonstration of the
// vector STL template.
#include <iostream>
#include <vector> // Needed to use vectors
using namespace std;

int main()
{
   vector<int> vect; // Create a vector of int

   for (int x = 0; x < 10; x++)
      vect.push_back(x*x);

   // Print everything using iterators
   vector<int>::iterator iter = vect.begin();
   while (iter != vect.end())
   {
      cout << *iter << " ";
      iter++;
   }
   return 0;
}
```

### Program Output

```
0 1 4 9 16 25 36 49 64 81
```

Notice in Program 16-13 the inclusion of the vector header file, which is required for the vector container. The vector container is one of the simplest types of containers in the STL. In the following chapters, you will see examples using other types of containers.

### The vector Container

Table 16-4 lists a selection of member functions of the vector class template. Some of these accept iterators as parameters, and some of them return iterators as results.
