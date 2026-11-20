+   c. Copy the information of the 20th component of the array employees into newEmployee.

+   d. Update the salary of the 50th employee in the array employees by adding 5735.87 to its previous value.

+   15. Assume that you have the following definition of a struct:

```
struct partsType
{
    string partName;
    int partNum;
    double price;
    int quantitiesInStock;
};
```

+   Declare an array, inventory, of 100 components of type partsType. (7)

+   16. Assume the definition of Exercise 15. (7)

+   a. Write a C++ code to initialize each component of inventory as follows: partName to null string, partNum to -1, price to 0.0, and quantitiesInStock to 0.

+   b. Write a C++ code that uses a loop to output the data stored in inventory. Assume that the variable length indicates the number of elements in inventory.

+   17. Assume the definition and declaration of Exercise 15. Write the definition of a void function that can be used to input data in a variable of type partsType. Also write a C++ code that uses your function to input data in inventory. (4, 7)

+   18. Suppose that you have the following definitions: (8)

```
struct timeType
{
    int hr;
    double min;
    int sec;
};
struct tourType
{
    string cityName;
    int distance;
    timeType travelTime;
};
```

+   a. Declare the variable destination of type tourType.

+   b. Write C++ statements to store the following data in destination: cityName—Chicago, distance—550 miles, travelTime—9 hours and 30 minutes.

+   c. Write the definition of a function to output the data stored in a variable of type tourType.

+   d. Write the definition of a value-returning function that inputs data into a variable of type tourType.

+   e. Write the definition of a void function with a reference parameter of type tourType to input data in a variable of type tourType.