```
template<class T1, class T2>
void HeterogeneousPair<T1, T2>::set_second(T2 value)
{
    second = value;
}
```

+   10. True.

# PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

+   1. Write a function template for a function that has parameters for a partially filled array and a value of the base type of the array. If the value is in the partially filled array, then the function returns the index of the first indexed variable that contains the value. If the value is not in the array, the function returns -1. The base type of the array is a type parameter. Notice that you need two parameters to give the partially filled array: one for the array and one for the number of indexed variables used. Also, write a suitable test program to test this function template.

+   2. Write a template version of the iterative binary search from Display 14.8. Specify and discuss the requirements on the template parameter type.

+   3. Write a template version of the recursive binary search from Display 14.6. Specify and discuss the requirements on the template parameter type.

# PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways. Visit www.mypprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

+   1. Rewrite the definition of the class template GenericList given in Display 17.4 and Display 17.6 so that it is more general. This more general version has the added feature that you can step through the items on the list in order. One item is always the current item. You can ask for the current item, change the current item to the next item, change the current item to the previous item, start at the beginning of the list by making the first item on the list the current item, and ask for the nth item on the list. To do this, you will add the following members: an additional member variable that records the position on the list of the current item, a member function that makes the next item the current item, a member function that makes the previous item the current item, a member function that makes the first item on the