# ## Answers to Multiple-choice Questions

+   71. a. 72. b. 73. d. 74. c. 75. a. 76. b. 77. d. 78. a. 79. b. 80. a. 81. d. 82. a. 83. c. 84. d
+   85. b. 86. a. 87. a. 88. b. 89. a. 90. b. 91. b. 92. a. 93. c. 94. b. 95. a

# ## Programming Exercises

| Program 1 | Maximum-Minimum: Find the maximum and minimum element in a set of n elements |
|---|---|
| Algorithm: |
| Step 1: Start |
| Step 2: Assign the first array element to two different variables (i.e. max and min) that will hold the maximum and minimum value |
| Step 3: Loop through the remaining elements, starting from the second element. When a value larger than the present maximum value is found, it becomes the new maximum. Similarly, when a value smaller than the present minimum value is found, it becomes the new minimum |
| Step 4: After the termination of the loop, print the maximum and minimum values |
| Step 5: Stop |

| | PE 4-1.c | Output window |
|---|---|---|
| 1 | #include <stdio.h> | Enter the number of elements in the set (max. 20) 5 |
| 2 | #include<studio.h> | Enter the elements: |
| 3 | main() | 12 |
| 4 | { | 3 |
| 5 | int elements[20], num, i, max, min; | 45 |
| 6 | printf("Enter the number of elements in the set (max. 20)\n"); | 67 |
| 7 | scanf("%d",&num); | 8 |
| 8 | printf("Enter the elements\n"); | Maximum element in the set is 67 |
| 9 | for(i=0;i<num;i++) | Minimum element in the set is -3 |
| 10 | scanf("%d",&elements[i]); | |
| 11 | max=min=elements[0]; //let max and min is the first item | |
| 12 | for(i=1;i<num;++i) | |
| 13 | if(elements[i]>max) //<if element[i]>max, then set max=element[i] | |
| 14 | max=elements[i]; | |
| 15 | else if(elements[i]<min) //<else if element[i]<min, then | |
| 16 | min=elements[i]; //< set min=element[i] | |
| 17 | printf("Maximum element in the set is %d\n",max); | |
| 18 | printf("Minimum element in the set is %d\n",min); | |
| 19 | } | |

| Program 2 | Find arithmetic mean, variance and standard deviation of n elements |
|---|---|
| Arithmetic mean is given as: \(\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}\) | |
| Variance is given as: \(\sigma_x = \frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n}\) | |