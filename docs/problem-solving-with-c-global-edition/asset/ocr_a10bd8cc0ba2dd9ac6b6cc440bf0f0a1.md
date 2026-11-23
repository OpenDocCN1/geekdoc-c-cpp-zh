# SELF-TEST EXERCISES

+   7. Give the definition for the member function get_element for the class template Pair discussed in the section “Syntax for Class Templates.”

+   8. Give the definition for the constructor with zero arguments for the class template Pair discussed in the section “Syntax for Class Templates.”

+   9. Give the definition of a template class called HeterogeneousPair that is like the class template Pair discussed in the section “Syntax for Class Templates,” except that with HeterogeneousPair the first and second positions may store values of different types. Use two type parameters T1 and T2; all items in the first position will be of type T1, and all items in the second position will be of type T2. The single mutator function set_element in the template class Pair should be replaced by two mutator functions called set_first and set_second in the template class HeterogeneousPair. Similarly, the single accessor function get_element in the template class Pair should be replaced by two accessor functions called get_first and get_second in the template class HeterogeneousPair.

+   10. Is the following true or false? Friends are used exactly the same for template and nontemplate classes.

# CHAPTER SUMMARY

+   Using function templates, you can define functions that have a parameter for a type.

+   Using class templates, you can define a class with a type parameter for sub-parts of the class.

# Answers to Self-Test Exercises

+   1. Function Declaration:

```
template<class T>
T maximum(T first, T second);
//Precondition: The operator < is defined for the type T.
//Returns: the maximum of first and second.
```

Definition:

```
template<class T>
T maximum(T first, T second)
{
    if (first < second)
```