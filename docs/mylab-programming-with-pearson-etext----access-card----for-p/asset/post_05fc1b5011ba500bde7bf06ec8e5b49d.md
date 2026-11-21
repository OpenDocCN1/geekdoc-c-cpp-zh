
```cpp
return second;
else
    return first;
}
```

- 2. Function Declaration:

```cpp
template<class T>
T absolute(T value);
//Precondition: The expressions x < 0 and -x are defined
//whenever x is of type T.
//Returns the absolute value of its argument.
```

Definition:

```cpp
template<class T>
T absolute(T value)
{
    if (value < 0)
        return -value;
    else
        return value;
}
```

- 3. Templates provide a facility to allow the definition of functions and classes that have parameters for type names.

- 4. Any type, whether a primitive type (provided by C++) or a type defined by the user (a class or struct type, an enum type, or a defined array type, or int, float, double, etc.).

- 5. The function declaration and function definition are given here. They are basically identical to those for the versions given in Display 7.10 except that two instances of int are changed to BaseType in the parameter list.

Function Declaration:

```cpp
template<class BaseType>
int search(const BaseType a[],
           int number_used, BaseType target);
//Precondition: number_used is <= the declared size of a.
//Also, a[0] through a[number_used-1] have values.
//Returns the first index such that a[index] == target,
//provided there is such an index; otherwise, returns -1.
```

Definition:

```cpp
template<class BaseType>
int search(const BaseType a[], int number_used,
           BaseType target)
{
    int index = 0, found = false;
    while ((!found) && (index < number_used))
        if (target == a[index])
            found = true;
        else
            index++;
    if (found)
        return index;
    else
        return -1;
}
```

- 6. Function overloading only works for types for which an overloading is provided. Overloading may work for types that automatically convert to some type for which an overloading is provided but may not do what you expect. The template solution will work for any type that is defined at the time of invocation, provided that the requirements for a definition of < are satisfied.

- 7.

```cpp
// Uses iostream and cstdlib:
template<class T>
T Pair<T>::get_element(int position) const
{
    if (position == 1)
        return first;
    else if (position == 2)
        return second;
    else
    {
        cout << "Error: Illegal pair position.\n";
        exit(1);
    }
}
```

- 8. There are no natural candidates for the default initialization values, so this constructor does nothing. But it does allow you to declare (uninitialized) objects without giving any constructor arguments.

```cpp
template<class T>
Pair<T>::Pair()
{
    // Do nothing.
}
```

- 9. // Class for a pair of values: the first of type T1
// and the second of type T2:

```cpp
template<class T1, class T2>
class HeterogeneousPair
{
public:
    HeterogeneousPair();
    HeterogeneousPair(T1 first_value, T2 second_value);
    void set_first(T1 value);
    void set_second(T2 value);
    T1 get_first() const;
    T2 get_second() const;

private:
    T1 first;
    T2 second;
};
```

The member function definitions are as follows:

```cpp
template<class T1, class T2>
HeterogeneousPair<T1, T2>::HeterogeneousPair()
{
//Do nothing.
}
```

```cpp
template<class T1, class T2>
HeterogeneousPair<T1, T2>::HeterogeneousPair
(T1 first_value, T2 second_value)
: first(first_value), second(second_value)
{
//Body intentionally empty.
}
```

```cpp
template<class T1, class T2>
T1 HeterogeneousPair<T1, T2>::get_first() const
{
return first;
}
```

```cpp
template<class T1, class T2>
T2 HeterogeneousPair<T1, T2>::get_second() const
{
return second;
}
```

```cpp
template<class T1, class T2>
void HeterogeneousPair<T1, T2>::set_first(T1 value)
{
first = value;
}
```

```cpp
template<class T1, class T2>
void HeterogeneousPair<T1, T2>::set_second(T2 value)
{
    second = value;
}
```

- 10. True.

## PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

- 1. Write a function template for a function that has parameters for a partially filled array and a value of the base type of the array. If the value is in the partially filled array, then the function returns the index of the first indexed variable that contains the value. If the value is not in the array, the function returns -1. The base type of the array is a type parameter. Notice that you need two parameters to give the partially filled array: one for the array and one for the number of indexed variables used. Also, write a suitable test program to test this function template.

- 2. Write a template version of the iterative binary search from Display 14.8. Specify and discuss the requirements on the template parameter type.

- 3. Write a template version of the recursive binary search from Display 14.6. Specify and discuss the requirements on the template parameter type.

## PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways. Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. Rewrite the definition of the class template GenericList given in Display 17.4 and Display 17.6 so that it is more general. This more general version has the added feature that you can step through the items on the list in order. One item is always the current item. You can ask for the current item, change the current item to the next item, change the current item to the previous item, start at the beginning of the list by making the first item on the list the current item, and ask for the nth item on the list. To do this, you will add the following members: an additional member variable that records the position on the list of the current item, a member function that makes the next item the current item, a member function that makes the previous item the current item, a member function that makes the first item on the list the current item, and a member function that returns the nth item on the list given n as an argument. (Number items as in arrays, so that the first item is the 0th item, the next is item number 1, and so forth.)

Note that there are situations in which some of these function actions are not possible. For example, an empty list has no first item, and there is no item after the last item in any list. Be sure to test for the empty list and handle it appropriately. Be sure to test for the beginning and end of the list and handle these cases appropriately. Write a suitable test program to test this class template.

- 2. Write a template for a function that has parameters for a list of items and for a possible item on the list. If the item is on the list, then the function returns the position of the first occurrence of that item. If the item is not on the list, the function returns -1. The first position on the list is position 0, the next is position 1, and so forth. The type of the items on the list is a type parameter. Use the class template GenericList that you defined in Project 1. Write a suitable program to test this function template.

- 3. Redo Programming Project 3 in Chapter 7, but this time make the function delete_repeats a template function with a type parameter for the base type of the array. It would help if you first did the nontemplate version; in other words, it would help if you first did Programming Project 3 in Chapter 7, if you have not already done it.

- 4. Display 17.3 gives a template function for sorting an array using the selection sort algorithm. Write a similar template function for sorting an array, but this time use the insertion sort algorithm as described in Programming Project 6 of Chapter 7. If you have not already done it, it would be a good idea to first do the nontemplate version; in other words, it would be a good idea to first do the nontemplate Programming Project 6 from Chapter 7.

- 5. (This project requires that you know what a stack is and how to use dynamic arrays. Stacks are covered in Chapter 14; dynamic arrays are covered in Chapter 9. This is an appropriate project only if you have covered Chapters 9 and 14.) Write a template version of a stack class. Use a type parameter for the type of data that is stored in the stack. Use dynamic arrays to allow the stack to grow to hold any number of items.

- 6. Write a template version of a class that implements a priority queue. Queues are discussed in Chapter 13 and priority queues are discussed in Chapter 18. To summarize, a priority queue is essentially a list of items
