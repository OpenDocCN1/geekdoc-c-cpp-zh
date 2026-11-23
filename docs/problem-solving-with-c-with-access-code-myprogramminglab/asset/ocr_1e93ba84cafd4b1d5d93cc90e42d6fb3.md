```
int search(const int a[], int number_used, int target)
{
   int index = 0;
   bool found = false;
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

# Sample Dialogue

```
Enter up to 20 nonnegative whole numbers.
Mark the end of the list with a negative number.
10 20 30 40 50 60 70 80 -1
Enter a number to search for: 10
10 is stored in array position 0.
(Remember: The first position is 0.)
Search again?(y/n followed by Return): y
Enter a number to search for: 40
40 is stored in array position 3.
(Remember: The first position is 0.)
Search again?(y/n followed by Return): y
Enter a number to search for: 42
42 is not on the list.
Search again?(y/n followed by Return): n
End of program.
```

found is used as a flag to record whether or not the target element has been found. If the target element is found in the array, found is set to true, which in turn ends the while loop.

Even if we used fill_array in only one program, it can still be a good idea to make the declared array size an argument to fill_array. Displaying the declared size of the array as an argument reminds us that the function needs this information in a critically important way.