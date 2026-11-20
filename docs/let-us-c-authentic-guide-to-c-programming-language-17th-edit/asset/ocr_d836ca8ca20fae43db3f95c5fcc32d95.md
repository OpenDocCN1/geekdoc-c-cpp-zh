*(p + i)   OR   *(i + p)   OR
p[i]       OR   i[p]

+   To pass an array to a function we must always pass two things :
+   i) Base address of the array 2) Size of the array

+   Array can neither grow nor shrink in size during execution of the program

+   We cannot declare an array using int arr[n] and then receive the value of n from keyboard

+   We can make the array size flexible by changing the value of MAX suitably :
+   #define MAX 20
+   Int arr[MAX] ;

+   To create a variable sized array, use the following :
+   int *p ;
+   p = (int *) malloc ( n * sizeof ( int ) ) ;
+   Then to access all elements we can use p[i]