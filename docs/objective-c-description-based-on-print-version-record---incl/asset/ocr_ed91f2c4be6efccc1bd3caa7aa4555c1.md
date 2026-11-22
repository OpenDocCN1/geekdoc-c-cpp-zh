# To create a two-dimensional array:

+   1. Create a new program named array2.m.
+   2. In array2.m, enter the code shown in Listing 3.7. This code creates an array and loops over each row.
+   3. Add the code to loop over each column and display the average for each test (Listing 3.8).
+   4. Save array2.m
+   5. Run the array2.m program. You should see the following:
+      Average for test 1 is 81.8
+      Average for test 2 is 70.8
+      Average for test 3 is 86.4

```
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92, 73, 57, 98, 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    .
    .
    .
  }
  return 0;
}
```

Listing 3.7 Starting array2.m.

```
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92 , 73 , 57 , 98 , 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    for (student_index = 0, sum = 0;
        student_index < 5; student_index++)
    {
      sum +=
          scores[test_index][student_index];
    }
    printf("Average for test %i is %2.1f.\n",
        test_index + 1, sum / 5);
  }
  return 0;
}
```

Listing 3.8 The array2.m program.