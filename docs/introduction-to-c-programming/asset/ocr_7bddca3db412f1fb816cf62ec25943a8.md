This example demonstrates some additional operations on arrays, including matrices. Note that each loop that is to reference every element in an array is written in the same way. For example, a loop to process all the elements in an array that has 20 elements would always look like:

**for (i=0; i < 20; i++)**

In the comparison portion of the loop, the operator will always be less than (<), and the value that the loop counter compares against will always be the same as the number of elements in the array.

ArrayEx3.cpp

```
// Array Examples 3

#include <iostream>

int main () {
    float F[5];
    float F1[0] = { 1.2, 1.1, -10.9, 7.34 }; // rest will be 0
    int TableA[3][4] = { (6,15,-2,0), {12,90,5,43}, {-50,20,1,10} };
    int i,j,sum;

    for (i=0; i < 5; i++)
        cin >> F[i];
    cout << endl;

    for (i=0; i < 5; i++)
        cout << F[i] << endl;

    sum = 0;
    for (i=0; i < 3; i++)
        for (j=0; j < 4; j++)
            sum += TableA[i][j];

    cout << endl;
    for (i=0; i < 3; i++)
        for (j=0; j < 4; j++)
            if (TableA[i][j] > 0)
                cout << "Position " << i << ", " << j
                << " is positive: " << TableA[i][j]
                << endl;

    return 0;
}
```