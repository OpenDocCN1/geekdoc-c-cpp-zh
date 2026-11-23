# DISPLAY 14.8 Iterative Version of Binary Search (part 2 of 2)

```
int mid;
found = false; //so far
while ( (first <= last) && !(found) )
{
   mid = (first + last)/2;
   if (key == a[mid])
   {
      found = true;
      Location = mid;
   }
   else if (key < a[mid])
   {
      last = mid - 1;
   }
   else if (key > a[mid])
   {
      first = mid + 1;
   }
}
```

# PROGRAMMING EXAMPLE A Recursive Member Function

A member function of a class can be recursive. Member functions can use recursion in the same way that ordinary functions do. Display 14.9 contains an example of a recursive member function. The class BankAccount used in that display is the same as the class named BankAccount that was defined in Display 10.6, except that we have overloaded the member function name update. The first version of update has no arguments and posts one year of simple interest to the bank account balance. The other (new) version of update takes an int argument that is some number of years. This member function updates the account by posting the interest for that many years. The new version of update is recursive; has one parameter, called years; and uses the following algorithm:

+   - If the number of years is 1, then //Stopping case: call the other function named update (the one with no arguments).
+   - If the number of years is greater than 1, then //Recursive case: make a recursive call to post years-1 worth of interest, and then call the other function called update (the one with no arguments) to post one more year’s worth of interest.