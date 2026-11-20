```
```cpp
cout << fahrenheit << " degree F = "
     << celsius << " degree C. " << endl; //Line 11
return 0; //Line 12
} //Line 13
```
```

Sample Run 1: In this sample run, the user input is shaded.

Enter temperature in Fahrenheit: 32

32 degree F = 0 degree C.

Sample Run 2: In this sample run, the user input is shaded.

Enter temperature in Fahrenheit: 110

110 degree F = 0 degree C.

The result shown in the first calculation looks correct. However, the result in the second calculation is clearly not correct even though the same formula is used, because 110 degree F = 43 degree C. It means the value of celsius calculated in Line 10 is incorrect. Now, the value of celsius is given by the expression 5 / 9 * (fahrenheit - 32). So we should look at this expression closely. To see the effect of this expression, we can separately print the values of the two expression 5 / 9 and fahrenheit - 32. This can be accomplished by temporarily inserting an output statement as shown in the following program:

```
```cpp
#include <iostream> //Line 1
using namespace std; //Line 2
int main() //Line 3
{ //Line 4
    int fahrenheit; //Line 5
    int celsius; //Line 6
    cout << "Enter temperature in Fahrenheit: "; //Line 7
    cin >> fahrenheit; //Line 8
    cout << endl; //Line 9
    cout << "5 / 9 = " << 5 / 9
         << "; fahrenheit - 32 = "
         << fahrenheit - 32 << endl; //Line 9a
    celsius = 5 / 9 * (fahrenheit - 32); //Line 10
    cout << fahrenheit << " degree F = "
         << celsius << " degree C. " << endl; //Line 11
    return 0; //Line 12
} //Line 13
```
```