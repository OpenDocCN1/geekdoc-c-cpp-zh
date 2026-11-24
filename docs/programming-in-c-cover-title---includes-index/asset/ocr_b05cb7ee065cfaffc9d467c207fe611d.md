Standard deviation is given as: 
 \(\frac{\sum_{i=1}^n (x_i - \bar{x})^2}{n}\)

| PE 4-2.c | Output window |
|---|---|
| 1 //Arithmetic mean, variance and standard deviation | Enter the number of elements(max. 20) 6 |
| 2 #include<stdio.h> | Enter the elements: |
| 3 #include<math.h> | 2 |
| 4 main() | 2.9 |
| 5 { | 2.3 |
| 6 float elements[20], sum=0.0, mean, var, sd; | 2.4 |
| 7 int num, i; | 1.8 |
| 8 printf("Enter the number of elements (max. 20)\n"); | 2.5 |
| 9 scanf("%d",&num); | Arithmetic mean is 2.333333 |
| 10 printf("Enter the elements: \n"); | Variance is 0.155556 |
| 11 for(i=0;i<num;++i) | Standard deviation is 0.393935 |
| 12 scanf("%f",&elements[i]); | |
| 13 for(i=0;i<num;++i) | |
| 14 sum+=elements[i]; | |
| 15 mean=sum/num; | |
| 16 sum=0.0; | |
| 17 for(i=0;i<num;++i) | |
| 18 sum+=pow(elements[i]-mean, 2); | |
| 19 var=sum/num; | |
| 20 sd=sqrt(var); | |
| 21 printf("Arithmetic mean is %f\n",mean); | |
| 22 printf("Variance is %f\n",var); | |
| 23 printf("Standard deviation is %f\n",sd); | |
| 24 } | |

# Program 3 | Linear Search: Given a list of n elements and a key, Find whether the given key exists in the list or not. If it exists, print its position in the list

+   Algorithm:
+   Step 1: Start
+   Step 2: Read the elements present in the list and store them in an array
+   Step 3: Read the key to be searched in the list
+   Step 4: Loop to compare every element in the array with the key. When an equal value is found, print the location where the match has been found. If the loop finishes without finding a match, the search fails and print the message that key is not present in the list
+   Step 5: Stop

| PE 4-3.c | Output window |
|---|---|
| 1 //Linear Search | Enter the number of elements(max. 20) 6 |
| 2 #include<stdio.h> | 12 |
| 3 main() | 10 |
| 4 { | 10 |
| 5 int elements[20], num, i, key, found=0; | 5 |
| 6 printf("Enter the number of elements (max. 20)\n"); | -3 |
| 7 scanf("%d",&num); | 14 |
| 8 printf("Enter the elements: \n"); | 2 |
| 9 for(i=0;i<num;++i) | Enter the key that you want to search -3 |