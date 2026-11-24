| Line | Prog 5-26.c | Output window |
| :--- | :--- | :--- |
| 1 | //n-ary recursion | Generating permutations of 1 to n |
| 2 | #include<stdio.h> | Enter the value of n[0] 3 |
| 3 | //Definition of n-ary recursive function | 123 |
| 4 | permute(int array[], int parray[],int L,int N) | 132 |
| 5 | { | 213 |
| 6 | int i,j; | 231 |
| 7 | //Base case: Processing the permutations | 312 |
| 8 | if(L>N) | 321 |
| 9 | { | Remarks: |
| 10 | for(i=1;i<=N;i++) | • permute is an n-ary recursive function |
| 11 | printf("%d ",parray[i]); | • The number of time recursive calls are given to parameter depends upon the value of the parameter n |
| 12 | printf("\n"); | • Since the parameter n is a variable, the number of recursive calls in the activation of permute varies |
| 13 | } | • Trace the program to understand it clearly |
| 14 | //Recursive Case: Number of case depends upon the parameter | |
| 15 | //value N. Number of time recursive calls are given is variable. | |
| 16 | else | |
| 17 | { | |
| 18 | for(i=L;i<=N;i++) | |
| 19 | { | |
| 20 | if(array[i]==0) | |
| 21 | { | |
| 22 | parray[L]=i; | |
| 23 | array[i]=1; | |
| 24 | permute(parray,array,L+1,N); | |
| 25 | array[i]=0; | |
| 26 | } | |
| 27 | } | |
| 28 | } | |
| 29 | } | |
| 30 | main() | |
| 31 | { | |
| 32 | int array[10]={0}, parray[10];n; | |
| 33 | printf("Generating permutations of 1 to \n"); | |
| 34 | printf("Enter the value of n<10>"); | |
| 35 | scanf("%d",&n); | |
| 36 | permute(array,parray,1,n); | |
| 37 | } | |

Program 5-26 | A program that illustrates the use of recursion to print permutations

# 5.3.1.1.8 Pointers to Functions

Like recursion, pointers to functions provide an extremely interesting, efficient and elegant programming technique. The following concepts allow the creation of a pointer to a function:

+   1. Like variables, a compiled code upon execution gets some space in the main memory. Thus, a function in the program code is placed at some memory location in the Code Segment.