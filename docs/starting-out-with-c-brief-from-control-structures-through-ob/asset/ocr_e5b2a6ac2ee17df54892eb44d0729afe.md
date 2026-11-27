loop controls the row subscript. The inner loop calculates the sum of a column, which is stored in an accumulator. The following code demonstrates.

```
```cpp
const int NUM_STUDENTS = 3; // Number of students
const int NUM_SCORES = 5; // Number of test scores
double total; // Accumulator is set in the loops
double average; // To hold each score's class average
double scores[NUM_STUDENTS][NUM_SCORES] = {{88, 97, 79, 86, 94},
                                           {86, 91, 78, 79, 84},
                                           {82, 73, 77, 82, 89}};

// Get the class average for each score.
for (int col = 0; col < NUM_SCORES; col++)
{
   // Reset the accumulator.
   total = 0;

   // Sum a column.
   for (int row = 0; row < NUM_STUDENTS; row++)
      total += scores[row][col];

   // Get the average.
   average = total / NUM_STUDENTS;

   // Display the class average.
   cout << "Class average for test " << (col + 1)
        << " is " << average << endl;
}
```
```

# ## 7.9 Arrays of Strings

**CONCEPT:** A two-dimensional array of characters can be used as an array of strings.

Because strings are stored in single-dimensional character arrays, an array of strings would be a two-dimensional character array. Figure 7-19 depicts such an array.

# ### Figure 7-19

```
```cpp
char scientists[4][9] = {"Galileo",
                         "Kepler",
                         "Newton",
                         "Einstein"};
```
```

| G | a | l | i | l | e | o | \0 |   |
|---|---|---|---|---|---|---|---|---|
| K | e | p | l | e | r | \0 |   |   |
| N | e | w | t | o | n | \0 |   |   |
| E | i | n | s | t | e | i | n | \0 |