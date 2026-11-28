17. Rewrite the following two statements to get them to compile correctly.

pAnimal = new Dog;
pDog = pAnimal;

# Algorithm Workbench

18. Write a C++ class that has an array of integers as a member variable, a pure virtual member function

bool compare(int x, int y) = 0;

that compares its two parameters and returns a boolean value, and a member function

void sort()

that uses the comparison defined by the compare virtual function to sort the array. The sort function will swap a pair of array elements a[k] and a[j] if

compare (a[k], a[j])

returns true. Explain how you can use this class to produce classes that sort arrays in ascending order and descending order.

# Find the Errors

19. Find all errors in the following fragment of code.

class MyClass
{
public:
    virtual myFun() = 0;
    { cout << "Hello"; }
};

# Soft Skills

20. Suppose that you need to have a class that can sort an array in ascending order or descending order upon request. If an array is already sorted in ascending or descending order, you can easily sort it the other way by reversing it. Now suppose you have two different classes that encapsulate arrays. One provides a member function to reverse its array, while the other provides a member function to sort its array. Can you use multiple inheritance to obtain a quick solution to your problem? Should you? Write a couple of paragraphs explaining whether using multiple inheritance will or will not work to solve this problem, and, if it can, whether this is a good way to solve the problem.

# Programming Challenges

# 1. Analysis of Sorting Algorithms

Design a class AbstractSort that can be used to analyze the number of comparisons performed by a sorting algorithm. The class should have a member function compare that is capable of comparing two array elements, and a means of keeping track of the number of comparisons performed. The class should be an abstract class with a pure virtual member function

```
void sort(int arr[], int size)
```