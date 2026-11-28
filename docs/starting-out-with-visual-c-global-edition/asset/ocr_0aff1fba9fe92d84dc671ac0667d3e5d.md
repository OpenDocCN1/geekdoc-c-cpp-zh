```
```
8 double average;
9
10 // Step through the array, adding each element to
11 // the accumulator.
12 for (int index = 0; index < scores.Length; index++)
13 {
14 total += scores[index];
15 }
16 // Calculate the average.
17 average = total / scores.Length;
18
19 // Display the average.
20 MessageBox.Show("The average is " + average);
```
```

When this code finishes, the average variable will contain the average of the values in the scores array. Notice that the last statement, which divides total by scores.Length, is not inside the loop. This statement should execute only once, after the loop has finished its iterations.

# Finding the Highest and Lowest Values in an Array

Some programming tasks require you to find the highest value in a set of data. Examples include programs that report the highest sales amount for a given time period, the highest test score in a set of test scores, the highest temperature for a given set of days, and so forth.

The algorithm for finding the highest value in an array works like this: You create a variable to hold the highest value (the following example names this variable highest). Then, you assign the value at element 0 to the highest variable. Next, you use a loop to step through the rest of the array elements, beginning at element 1. Each time the loop iterates, it compares an array element to the highest variable. If the array element is greater than the highest variable, then the value in the array element is assigned to the highest variable. When the loop finishes, the highest variable will contain the highest value in the array. The flowchart in Figure 7-24 illustrates this logic.

The following code demonstrates this algorithm:

```
```
1 // Create an array.
2 int[] numbers = { 8, 1, 12, 6, 2 };
3
4 // Declare a variable to hold the highest value, and
5 // initialize it with the first value in the array.
6 int highest = numbers[0];
7
8 // Step through the rest of the array, beginning at
9 // element 1. When a value greater than highest is found,
10 // assign that value to highest.
11 for (int index = 1; index < numbers.Length; index++)
12 {
13 if (numbers[index] > highest)
14 {
15 highest = numbers[index];
16 }
17 }
18 // Display the highest value.
19 MessageBox.Show("The highest value is " + highest);
```
```