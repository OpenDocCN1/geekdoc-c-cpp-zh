cannot use local structure variables outside from that function or block in which they are declared. Following is a simple structure that stores the data of a student record:

```
struct student
{
char names[10]; //Students name
char fnames[10]; //Fathers name
int marks; //Students marks
float percentage; //Students percentage
long phone; //Students phone number
}st1;
```

In the above declaration we declared a structure student. The structure student is a structure that stores data of the students. A structure variable is used to send data to the structure. A single structure variable sends or stores a single data or record in a structure therefore the above structure can store the data of a single student because in the above declaration we declared only a single structure variable st1. If we want to store the record of the two students then we will declare two structure variables and if we want to store the record of the three students then we will declare three structure variables and so on, but it is not an efficient way because if we want to store the record of 100 or 1000 or above students then it is very difficult to create 1000 or more variables, it will create a big ambiguity and also we cannot handle very large amount of variables. To reduce this difficulty and complexity we declare an array of type structure called array of structure.

# Array of Structure

An array is the collection of different values of the same data type stored in the contiguous memory locations and they are arranged in the form of rows and columns like a table. The entire array is represented by a single name and it is declared by a single data type. An array of a structure is an array like an ordinary array but the main difference is that each index of an ordinary array contains a single attribute and each index of an ordinary array stores the data of