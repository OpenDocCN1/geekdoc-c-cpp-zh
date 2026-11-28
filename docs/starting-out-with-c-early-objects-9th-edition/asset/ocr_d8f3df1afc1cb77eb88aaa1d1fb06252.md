> > NOTE: Beginning with C++ 11, you may use the key word typename in place of class in the template prefix. So the template prefix can be written as template <typename T>.

# ## Checkpoint

+   - 16.6 When does the compiler actually generate code for a function template?
+   - 16.7 The function
+     `int minPosition(int arr[], int size)`
+     takes an array of integers of the given size and returns the index of the smallest element of the array. Define a template that works like this function but permits as parameter arrays of any type that can be compared using the less-than operator <.
+   - 16.8 What must you be sure of when passing a class object to a function template that uses an operator, such as * or >?
+   - 16.9 What is a good method for writing a function template?

# ### 16.3 Class Templates

**CONCEPT:** Templates may also be used to create generic classes and abstract data types.

Function templates are used whenever we need several different functions that have the same problem-solving logic, but differ only in the types of the parameters they work with. Class templates can be used whenever we need several classes that only differ in the types of some of their data members or in the types of the parameters of their member functions.

Declaring a class template is similar to declaring a function template: You write the class using identifiers such as T, T1, T2 (or whatever other identifier you choose) as generic types, and then you prefix the class declaration with an appropriately written template header. For example, suppose that we wish to define a class similar to the NumberArray class studied in Chapter 11, that represents an array of a generic type and adds an overloaded operator [] that performs bounds checking. Calling our class SimpleVector and putting in the appropriate data members and constructors, we arrive at the template:

```
template <class T>
class SimpleVector
{
   unique_ptr<T []> aprt;
   int arraySize;
public:
   SimpleVector(int); // Constructor
   SimpleVector(const SimpleVector &); // Copy constructor
   int size() const { return arraySize; }
   T &operator[](int); // Overloaded [] operator
   void print() const; // Outputs the array elements
};
```