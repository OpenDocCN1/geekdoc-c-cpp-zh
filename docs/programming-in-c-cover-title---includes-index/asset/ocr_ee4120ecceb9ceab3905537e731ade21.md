The pointer i is moved till element greater than the pivot element is encountered. Since there is no element greater than the pivot element, the pointer i will stop at the appended largest element. If ∞ would have not been appended, the pointer i would have strayed into garbage field.

The pointer j points to the element lesser than the pivot element.

Since pointer j is towards the le of pointer i, swap the pivot element with the element pointed to by j. The pivot element comes to its final position.

The pivot element 12 has moved to its final position. It divides the list into two sub-lists. One containing the elements lesser than the pivot element and one containing elements greater than the pivot element (empty in this case). This clearly indicates that the divided sub-list may have a significantly different size. The divided sub-list are recursively sorted by using Quick Sort.

| Line | PE 5-5.c | Output window |
| :--- | :--- | :--- |
| 1 | //Quick Sort | Enter the number of elements(max. 20) 6 |
| 2 | #include<stdio.h>. | Enter the elements: |
| 3 | int quicksort(int list[], int high, int low); | 12 |
| 4 | int partition(int list[], int low, int high); | 10 |
| 5 | int swap(int list[], int i, int j); | 5 |
| 6 | main() | -3 |
| 7 | { | 14 |
| 8 | int list[20], num, i; | 2 |
| 9 | printf("Enter the number of elements (max. 20)\n"); | After sorting, elements are: |
| 10 | scanf("%d",&num); | -3 |
| 11 | printf("Enter the elements \n"); | 2 |
| 12 | for(i=0;i<num;++i) | 5 |
| 13 | scanf("%d",&list[i]); | 10 |
| 14 | list[num]=0000; | 12 |
| 15 | quicksort(list, 0, num-1); | 14 |
| 16 | printf("After sorting, elements are\n"); | Remarks: |
| 17 | for(i=0;i<num;++i) | • In the given code it is assumed |
| 18 | printf("%d\n",list[i]); | that the elements entered in the |
| 19 | } | array will be less than 10000 |
| 20 | int quicksort(int list[], int low, int high) | |
| 21 | { | |
| 22 | int pos; | |
| 23 | if(low<high) | |
| 24 | { | |
| 25 | pos=partition(list, low, high+1); | |
| 26 | quicksort(list, low, pos-1); | |
| 27 | quicksort(list, pos+1, high); | |
| 28 | } | |
| 29 | } | |
| 30 | int partition(int list[], int low, int high) | |