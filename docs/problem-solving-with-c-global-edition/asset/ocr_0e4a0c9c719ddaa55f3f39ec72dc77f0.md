# PROGRAMMING TIP Do Not Skimp on Formal Parameters

Notice the function fill_array in Display 7.9. When fill_array is called, the declared array size MAX_NUMBER_SCORES is given as one of the arguments, as shown in the following function call from Display 7.9:

```
fill_array(score, MAX_NUMBER_SCORES, number_used);
```

You might protest that MAX_NUMBER_SCORES is a globally defined constant and so could be used in the definition of fill_array without the need to make it an argument. You would be correct, and if we did not use fill_array in any program other than the one in Display 7.9, we could get by without making MAX_NUMBER_SCORES an argument to fill_array. However, fill_array is a generally useful function that you may want to use in several different programs. We do in fact also use the function fill_array in the program in Display 7.10, discussed in the next subsection. In the program in Display 7.10, the argument for the declared array size is a different named global constant. If we had written the global constant MAX_NUMBER_SCORES into the body of the function fill_array, we would not have been able to reuse the function in the program in Display 7.10.

# PROGRAMMING EXAMPLE Searching an Array

A common programming task is to search an array for a given value. For example, the array may contain the student numbers for all students in a given course. To tell whether a particular student is enrolled, the array is searched to see if it contains the student's number. The program in Display 7.10 fills an array and then searches the array for values specified by the user. A real application program would be much more elaborate, but this shows all the essentials of the sequential search algorithm. The sequential search algorithm is the most straightforward searching algorithm you could imagine: The program looks at the array elements in the order first to last to see if the target number is equal to any of the array elements.

In Display 7.10, the function search is used to search the array. When searching an array, you often want to know more than simply whether or not the target value is in the array. If the target value is in the array, you often want to know the index of the indexed variable holding that target value, since the index may serve as a guide to some additional information about the target value. Therefore, we designed the function search to return an index giving the location of the target value in the array, provided the target value is, in fact, in the array. If the target value is not in the array, search returns -1. Let's look at the function search in a little more detail.

The function search uses a while loop to check the array elements one after the other to see whether any of them equals the target value. The variable