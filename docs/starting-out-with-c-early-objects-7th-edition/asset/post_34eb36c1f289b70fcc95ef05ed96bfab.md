
complete.

## Program 9-9

```
// Include needed header files here.

int main()
{
    const int SIZE = 20;
    string names[SIZE] = {
        "Collins, Bill", "Smith, Bart", "Michalski,"
        "Griffin, Jim", "Sanchez, Manny", "Rubin, Sarah",
        "Taylor, Tyrone", "Johnson, Jill", "Whitman, Jean",
        "Garcia, Rosa", "Harrison, Dave", "Martinez, Ruth",
        "Boone, Jimmy", "Williams, Sam", "West, Joe",
        "Harris, Tom", "Pinski, Jean", "Patel, Mary",
        "Perez, Hector", "Smith, Jane", "Kline, Sally",
        "Van, Judy", "Moreno, Bill", "Wolfe, Bill"
    };
    // Insert your code to complete this program.
}
```

## 7. Binary String Search

Modify the binary search function presented in this chapter so it searches an array of strings instead of an array of ints. Test the function with a driver program. (See Programming Challenge 6.)

(The array must be sorted before the binary search will work.)

## 8. Search Benchmarks

Write a program that has an array of at least 20 integers. It should call a function that uses the linear search algorithm to locate one of the values in the array. The function should keep a count of the number of comparisons it makes until it finds the value. The program then should call a function that uses the binary search algorithm to locate the same value. It should also keep count of the number of comparisons it makes. Display these values on the screen.

## 9. Sorting Benchmarks

Write a program that uses two identical arrays of at least 20 integers. It should call a function that uses the bubble sort algorithm to sort one of the arrays in ascending order. The function should count the number of exchanges it makes. The program should then call a function to sort the other array in descending order. It should also count the number of exchanges it makes. Display these values on the screen.

## 10. Sorting Orders

Write a program that uses two identical arrays of eight integers. It should call a function that displays the array, then applies the bubble sort algorithm to the array, then calls a function to display the array again. The bubble sort should be modified to print out the array contents after each pass of the sort. Next the program should display the contents of the second array, then call a function to sort the array using an ascending order selection sort modified to print out the array contents after each pass of the sort.

## 11. Ascending Circles

Program 8-31 from Chapter 8 creates an array of four Circle objects, then displays the area of each object. Using a copy of that program as a starting point, modify it to create an array of eight Circle objects with the following radii: 2.5, 4.0, 1.0, 3.0, 6.0, 5.5, 2.0, 2.0. Then use a selection sort to arrange the objects in ascending order of radius size before displaying the area of each object.

## 12. Modified Bin Manager Class

Modify the BinManager class you wrote for Programming Challenge 14 in Chapter 8 to overload its getQuantity, addPart, and removeParts functions as shown here:

```
bool addInventory(string description, int qty);
bool removeParts(string description, int qty);
int getQuantity(string description);
```

These new functions allow parts to be added, parts to be removed, and the quantity in stock for a particular item to be retrieved by using an item description, rather than a bin number, as an argument. In addition to writing the three overloaded functions, you will need to create a private helper class function that uses the index of the desired bin search key to locate the index of the desired bin.

Test the new class functions with the same client program you wrote for Programming Challenge 14 in Chapter 8, modifying it to call the new functions. Be sure to use some descriptions that match bins in the array and some that do not.

As you did in the previous Bin Manager program, if an add or remove operation is successfully carried out, make the function return true. If it cannot be done—for example, because the string passed to it does not match any item description in the array—make the function return false. If the getQuantity function cannot locate any item description that matches the one passed to it, make it return -1.

## 13. Using Files—String Selection Sort Modification

Modify the program you wrote for Programming Challenge 6 so it reads the 20 strings from a file. The data can be found in the names.dat file.

## 14. Using Vectors—String Selection Sort Modification

Modify the program you wrote for Programming Challenge 13 so it stores the names in a vector of strings, rather than in an array of strings. Create the vector without specifying a size and then use the push_back member function to add an element holding each string to the vector as it is read from the file. Instead of assuming there are always 20 strings, read in the strings and add them to the vector until there is no data left in the file. The data can be found in the names.dat file.

## CHAPTER 10 Pointers

### TOPICS

- 10.1 Pointers and the Address Operator.
- 10.2 Pointer Variables
- 10.3 The Relationship Between Arrays and Pointers.
- 10.4 Pointer Arithmetic.
- 10.5 Initializing Pointers
- 10.6 Comparing Pointers
- 10.7 Pointers as Function Parameters
- 10.8 Pointers to Constants and Constant Pointers
- 10.9 Focus on Software Engineering: Dynamic Memory Allocation
- 10.10 Focus on Software Engineering: Returning Pointers from Functions
- 10.11 Pointers to Class Objects and Structures
- 10.12 Focus on Software Engineering: Selecting Members of Objects
- 10.13 United Cause Relief Agency: Case Study
- 10.14 Tying It All Together: Pardon Me, Do You Have the Time?

### 10.1 Pointers and the Address Operator

Operator

CONCEPT: Every variable is assigned a memory location whose address can be retrieved using the address operator &. The address of a memory location is called a pointer.

Every variable in an executing program is allocated a section of memory large enough to hold a value of that variable's type. Current C++ compilers that run on PCs usually allocate a single byte to variables of type char, two bytes to variables of type short, four bytes to variables of type float and long, and eight bytes to variables of type double.

Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose that the following variables are defined in a program:

```
int letter;
float number;
double amount;
```

### Figure 10-1

![](img/c9f24889fd2f47832bbfd58a740f2229_1004_0.png)

In Figure 10-1, the variable letter is shown at address 1200, number is at address 1201, and amount is at address 1203.

The addresses of the variables shown in Figure 10-1 are somewhat arbitrary, and are used for illustrative purposes only. In fact, most compilers allocate space in such a way that individual variables are always assigned even addresses. This is because current computer hardware can access data that resides at even addresses faster than data that resides at odd addresses.

C++ has an address operator & that can be used to retrieve the address of any variable. To use it, place it before the variable whose address you want. Here is an expression that returns the address of the variable amount:

```
&amount;
```

And here is a statement that displays the variable's address on the screen:

```
cout << &amount << endl;
```

By default, C++ prints addresses in hexadecimal. Here we have used a function-style cast to long to make the address print in the usual decimal format. Program 10-1 demonstrates the use of the address operator & to display addresses of variables.

## Program 10-1

```
// This program uses the & operator to determine a
// variable's address.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   short number;
   float amount;
   char ch;

   short *numberPtr;
   float *amountPtr;
   char *chPtr;

   numberPtr = &number; // The cast to long forces addresses print in decimal
   amountPtr = &amount; // rather than in hexadecimal.
   chPtr = &ch;

   cout << "Address of number is " << (long)numberPtr << endl;
   cout << "Address of amount is " << (long)amountPtr << endl;
   cout << "Address of ch is " << (long)chPtr << endl;

   cout << "Address of number is " << &number << endl;
   cout << "Address of amount is " << &amount << endl;
   cout << "Address of ch is " << &ch << endl;

   cout << "Address of numberPtr is " << &numberPtr << endl;
   cout << "Address of amountPtr is " << &amountPtr << endl;
   cout << "Address of chPtr is " << &chPtr << endl;

   return 0;
}
```

### Program Output

```
Address of number is 4488792
Address of amount is 4488794
Address of ch is 4488798
Address of number is 4488792
Address of amount is 4488794
Address of ch is 4488798
Address of numberPtr is 4488768
Address of amountPtr is 4488760
Address of chPtr is 4488768
```

The value amount specifies the location of the variable amount in the computer's memory. In a sense, it points to amount. A value that represents the address of a memory location, or holds the address of some variable, is called a pointer.

### 10.2 Pointer Variables

**CONCEPT:** A pointer variable is a variable that holds addresses of memory locations.
