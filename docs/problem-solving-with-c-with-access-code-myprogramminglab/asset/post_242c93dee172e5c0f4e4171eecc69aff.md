
course, we also must adjust the helping functions so they apply to arrays of elements of type double. So let's consider the helping functions that are called inside the body of the function sort. The two helping functions are swap_values and index_of_smallest.

We already saw that swap_values can apply to variables of any type, provided we define it as a function template (as in Display 17.1). Let's see if index_of_smallest depends in any significant way on the base type of the array being sorted. The definition of index_of_smallest is repeated next so you can study its details.

```cpp
int index_of_smallest(const int a[], int start_index,
                     int number_used)
{
    int min = a[start_index];
    int index_of_min = start_index;
    for (int index = start_index + 1;
         index < number_used; index++)
    {
        if (a[index] < min)
        {
            min = a[index];
            index_of_min = index;
            //min is the smallest of a[start_index] through
            //a[index]
        }
    }
    return index_of_min;
}
```

The function index_of_smallest also does not depend in any significant way on the base type of the array. If we replaced the two highlighted instances of the type int with the type double, then we will have changed the function index_of_smallest so that it applies to arrays whose base type is double.

To change the function sort so that it can be used to sort arrays with the base type double, we only needed to replace a few instances of the type name int with the type name double. Moreover, there is nothing special about the type double. We can do a similar replacement for many other types. The only thing we need to know about the type is that the operator < is defined for that type. This is the perfect situation for function templates. If we replace a few instances of the type name int (in the functions sort and index_of_smallest) with a type parameter, then the function sort can sort an array of values of any type provided that the values of that type can be compared using the < operator. In Display 17.2 we have written just such a function template.

Notice that the function template sort shown in Display 17.2 can be used with arrays of values that are not numbers. In the demonstration program in Display 17.3, the function template sort is called to sort an array of characters. Characters can be compared using the < operator. Although the exact meaning of the < operator applied to character values may vary somewhat from one

## DISPLAY 17.2 A Generic Sorting Function

```cpp
//This is file sortfunc.cpp

template<class T>
void swap_values(T& variable1, T& variable2)
    // The rest of the definition of swap_values is given in Display 17.1.

template<class BaseType>
int index_of_smallest(const BaseType a[], int start_index, int number_used)
{
    BaseType min = a[start_index];
    int index_of_min = start_index;

    for (int index = start_index + 1; index < number_used; index++)
        if (a[index] < min)
        {
            min = a[index];
            index_of_min = index;
            //min is the smallest of a[start_index] through a[index]
        }
    return index_of_min;
}

template<class BaseType>
void sort(BaseType a[], int number_used)
{
    int index_of_next_smallest;
    for (int index = 0; index < number_used - 1; index++)
    { // Place the correct value in a[index]:
        index_of_next_smallest =
            index_of_smallest(a, index, number_used);
        swap_values(a[index], a[index_of_next_smallest]);
        //a[0] <= a[1] <=...<= a[index] are the smallest of the original array
        //elements. The rest of the elements are in the remaining positions.
    }
}
```

implementation to another, some things are always true about how < orders the letters of the alphabet. When applied to two uppercase letters, the operator < tests to see if the first comes before the second in alphabetic order. Also, when applied to two lowercase letters, the operator < tests to see if the first comes before the second in alphabetic order. When you mix uppercase and lowercase letters, the situation is not so well behaved, but the program shown in Display 17.3 deals only with uppercase letters. In that program, an array of

## DISPLAY 17.3 Using a Generic Sorting Function (part 1 of 2)

```cpp
1 //Demonstrates a generic sorting function.
2 #include <iostream>
3 using namespace std;
4
5 //The file sortfunc.cpp defines the following function:
6 //template<class BaseType>
7 //void sort(BaseType a[], int number_used);
8 //Precondition: number_used <= declared size of the array a.
9 //The array elements a[0] through a[number_used - 1] have values.
10 //Postcondition: The values of a[0] through a[number_used - 1] have
11 //been rearranged so that a[0] <= a[1] <= ... <= a[number_used - 1].
12
13 #include "sortfunc.cpp"
14
15 int main( )
16 {
17   int i;
18   int a[10] = {9, 8, 7, 6, 5, 1, 2, 3, 0, 4};
19   cout << "Unsorted integers:\n";
20   for (i = 0; i < 10; i++)
21     cout << a[i] << " ";
22   cout << endl;
23   sort(a, 10);
24   cout << "In sorted order the integers are:\n";
25   for (i = 0; i < 10; i++)
26     cout << a[i] << " ";
27   cout << endl;
28
29   double b[5] = {5.5, 4.4, 1.1, 3.3, 2.2};
30   cout << "Unsorted doubles:\n";
31   for (i = 0; i < 5; i++)
32     cout << b[i] << " ";
33   cout << endl;
34   sort(b, 5);
35   cout << "In sorted order the doubles are:\n";
36   for (i = 0; i < 5; i++)
37     cout << b[i] << " ";
38   cout << endl;
39
40   char c[7] = {'G', 'E', 'N', 'E', 'R', 'I', 'C'};
41   cout << "Unsorted characters:\n";
42   for (i = 0; i < 7; i++)
43     cout << c[i] << " ";
44   cout << endl;
```

Many compilers will allow this function declaration to appear as a function declaration and not merely as a comment. However, including the function declaration is not needed, since the definition of the function is in the file sortfunc.cpp, and so the definition effectively appears before main.

## DISPLAY 17.3 Using a Generic Sorting Function (part 2 of 2)

```cpp
sort(c, 7);
cout << "In sorted order the characters are:\n";
for (i = 0; i < 7; ++i)
    cout << c[i] << " ";
cout << endl;
return 0;
}
```

## Output

Unsorted integers:
9 8 7 6 5 1 2 3 0 4
In sorted order the integers are:
0 1 2 3 4 5 6 7 8 9
Unsorted doubles:
5.5 4.4 1.1 3.3 2.2
In sorted order the doubles are:
1.1 2.2 3.3 4.4 5.5
Unsorted characters:
G E N E R I C
In sorted order the characters are:
C E E G I N R

uppercase letters is sorted into alphabetical order with a call to the function template sort. (The function template sort will even sort an array of objects of a class that you define, provided you overload the < operator to apply to objects of that class.)

## PROGRAMMING TIP How to Define Templates

When we defined the function template in Display 17.2, we started with a function that sorts an array of elements of type int. We then created a template by replacing the base type of the array with the type parameter T. This is a good general strategy for writing templates. If you want to write a function template, first write a version that is not a template at all but is just an ordinary function. Completely debug the ordinary function and then convert the ordinary function to a template by replacing some type names with a type parameter.
There are two advantages to this method. First, when you are defining the ordinary function you are dealing with a much more concrete case, which makes the problem easier to visualize. Second, you have fewer details to check at each stage: when worrying about the algorithm itself, you need not concern yourself with template syntax rules.

## PITFALL Using a Template with an Inappropriate Type

You can use a template function with any type for which the code in the function definition makes sense. However, all the code in the template function must make sense and must behave in an appropriate way. For example, you cannot use the swap_values template (Display 17.1) with the type parameter replaced by a type for which the assignment operator does not work at all or does not work “correctly.”

As a more concrete example, suppose that your program defines the template function swap_values as in Display 17.1. You cannot add the following to your program:

```cpp
int a[10], b[10];
// some code to fill arrays
swap_values(a, b);
```

This code will not work, because assignment does not work with array types.

## SELF-TEST EXERCISES

- 5. Display 7.10 shows a function called search, which searches an array for a specified integer. Give a function template version of search that can be used to search an array of elements of any type. Give both the function declaration and the function definition for the template. (Hint: It is almost identical to the function given in Display 7.10.)

- 6. In Programming Project 11 of Chapter 4 you were asked to overload the abs function so that the name abs would work with several of the built-in types that had been studied at the time. Compare and contrast function overloading of the abs function with the use of templates for this purpose in Self-Test Exercise 2.

2 The example in this Pitfall section uses arrays. If you have not yet covered arrays (Chapter 7), you should skip this Pitfall section and return after covering arrays.
