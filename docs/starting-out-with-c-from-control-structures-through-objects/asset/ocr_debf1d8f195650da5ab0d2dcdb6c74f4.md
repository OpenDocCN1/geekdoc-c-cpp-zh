```
void showValues(int [], int);

int main()
{
    const int ARRAY_SIZE = 7;
    int set[ARRAY_SIZE] = {1, 2, 3, 4, 5, 6, 7};

    // Display the initial values.
    cout << "The array's values are:\n";
    showValues(set, ARRAY_SIZE);

    // Double the values in the array.
    doubleArray(set, ARRAY_SIZE);

    // Display the resulting values.
    cout << "<After calling doubleArray the values are:\n";
    showValues(set, ARRAY_SIZE);

    return 0;
}

//////////////////////////////////////////////////////////////
// Definition of function doubleArray *
// This function doubles the value of each element *
// in the array passed into nums. The value passed *
// into size is the number of elements in the array. *
//////////////////////////////////////////////////////////////
void doubleArray(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        nums[index] *= 2;
}

//////////////////////////////////////////////////////////////
// Definition of function showValues. *
// This function accepts an array of integers *
// the array's size as its arguments. The contents *
// of the array are displayed. *
//////////////////////////////////////////////////////////////
void showValues(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

# Program Output

The array's values are:
1 2 3 4 5 6 7
After calling doubleArray the values are:
2 4 6 8 10 12 14