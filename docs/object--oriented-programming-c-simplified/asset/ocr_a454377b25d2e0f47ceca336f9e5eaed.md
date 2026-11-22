# EXPLANATION : In the program we have three function templates :

+   1. One for inputting array elements.
+   2. Second for showing the array elements.
+   3. Third for sorting array element.

As we have array of two different data types, total 2 x 3 = 6 function definition are generated when specific call is made to each function i.e., 3 for integer data type int : input, show and sort and 3 for float data type. Rest is simple to understand.

```
/*PROGRAM : SELECTION SORT ASCENDING ORDER */
#include <iostream.h>
#define size 20
class array
{
    private :
        int i;
        float a[size];
    public :
        void enter(int);
        void display(int);
        void selection_sort(int);
};
//definition of the function function enter( )
void array :: enter(int n)
{
    for(i=0;i<n;i++ )
        cin >> a[i];
}
//definition of the function display( )
void array :: display(int n)
{
    for(i=0;i<n;i++ )
        cout << a[i] << " ";
}
//definition of the function selection_sort( )
void array :: selection_sort(int n)
{
    float temp;   //temp is used here for swapping
    int min_index; //min_index denotes the position of the
                   //least element during a pass
    //Now Applying Sorting
```