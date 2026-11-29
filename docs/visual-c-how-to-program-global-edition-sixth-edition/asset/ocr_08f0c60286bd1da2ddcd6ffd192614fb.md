```
Console.WriteLine(
   "\n\nThe references refer to different arrays");
}
}

// modify elements of array and attempt to modify reference
static void FirstDouble(int[] array)
{
   // double each element's value
   for (var i = 0; i < array.Length; ++i)
      array[i] *= 2;

   // create new object and assign its reference to array
   array = new int[] {11, 12, 13};
}

// modify elements of array and change reference array
// to refer to a new array
static void SecondDouble(ref int[] array)
{
   // double each element's value
   for (var i = 0; i < array.Length; ++i)
      array[i] *= 2;

   // create new object and assign its reference to array
   array = new int[] {11, 12, 13};
}
```

Test passing firstArray reference by value
Contents of firstArray before calling FirstDouble:
1 2 3
Contents of firstArray after calling FirstDouble
2 4 6

The references refer to the same array
Test passing secondArray reference by reference
Contents of secondArray before calling SecondDouble:
1 2 3
Contents of secondArray after calling SecondDouble:
11 12 13

The references refer to different arrays

# Fig. 8.25 | Testing the effects of passing an array reference by value and by reference. (Part 3 of 3.)

Method FirstDouble
The for statement in method FirstDouble (lines 94–97) multiplies the values of all the elements in the array by 2. Line 100 creates a new array containing the values 11, 12 and