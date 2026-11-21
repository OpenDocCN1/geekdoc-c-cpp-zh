# Helping functions

course, we also must adjust the helping functions so they apply to arrays of elements of type double. So let's consider the helping functions that are called inside the body of the function sort. The two helping functions are swap_values and index_of_smallest.

We already saw that swap_values can apply to variables of any type, provided we define it as a function template (as in Display 17.1). Let's see if index_of_smallest depends in any significant way on the base type of the array being sorted. The definition of index_of_smallest is repeated next so you can study its details.

```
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