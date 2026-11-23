
## DISPLAY 9.7 A Two-Dimensional Dynamic Array (part 2 of 2)

## Sample Dialogue

```
Enter the row and column dimensions of the array:
3 4
Enter 3 rows of 4 integers each:
1 2 3 4
5 6 7 8
9 0 1 2
Echoing the two-dimensional array:
1 2 3 4
5 6 7 8
9 0 1 2
```

## CHAPTER SUMMARY

- A pointer is a memory address, so a pointer provides a way to indirectly name a variable by naming the address of the variable in the computer's memory.

- Dynamic variables are variables that are created (and destroyed) while a program is running.

- Memory for dynamic variables is in a special portion of the computer's memory called the freestore. When a program is finished with a dynamic variable, the memory used by the dynamic variable can be returned to the freestore for reuse; this is done with a delete statement.

- A dynamic array is an array whose size is determined when the program is running. A dynamic array is implemented as a dynamic variable of an array type.

## Answers to Self-Test Exercises

- 1. A pointer is the memory address of a variable.

- 2. To the unwary, or to the neophyte, this looks like two objects of type pointer to int, that is, int*. Unfortunately, the * binds to the identifier, not to the type (that is, not to the int). The result is that this declaration declares int_ptr1 to be an int pointer, while int_ptr2 is just an ordinary int variable.

- 3. int *p; //This declares a pointer variable that can //hold a pointer to an int variable. //*p = 17; //Here, * is the dereference operator. //This assigns 17 to the memory location pointed to by p.

- 4. 10 20
  20 20
  30 30

If you replace *p1 = 30; with *p2 = 30;, the output would be the same.

- 5. 10 20
  20 20
  30 20

- 6. delete p;

- 7. typedef int* NumberPtr;
  NumberPtr my_point;

- 8. The new operator takes a type for its argument. new allocates space on the freestore of an appropriate size for a variable of the type of the argument. It returns a pointer to that memory (that is, a pointer to that new dynamic variable), provided there is enough available memory in the freestore. If there is not enough memory available in the freestore, your program ends.

- 9. typedef char* CharArray;

- 10. cout << "Enter 10 integers:\n";
  for (int i = 0; i < 10; i++)
  cin >> entry[i];

- 11. delete [] entry;

- 12. 0 1 2 3 4 5 6 7 8 9

- 13. 0 1 2 3 4 5 6 7 8 9

- 14. 0 1 2 3 4 5 6 7 8 9

- 15. 1 2 3 4 5 6 7 8 9

## PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

- 1. In the C programming language there is no pass-by-reference syntax to pass a variable by reference to a function. Instead a variable is passed by pointer (just to be confusing, sometimes passing by pointer is referred to as pass by reference). This Practice Program asks you to do the same thing as C, which in practice would be simpler to implement using C++'s reference parameter syntax. Here is the header for a function that takes as input a pointer to an integer:

```
void addOne(int *ptrNum)
```

Complete the function so it adds one to the integer referenced by ptrNum. Write a main function where an integer variable is defined, give it an initial value, call addOne, and output the variable. It should be incremented by 1.

- 2. Write a program that asks the user to enter the size of a dynamic array that stores scores obtained by students. Create the dynamic array and a loop that allows the user to enter a score into each array entry. Loop through the array, find the maximum score and output it. Delete the memory allocated to your dynamic array before exiting.

- 3. This Practice Program requires that you read the optional section about pointer arithmetic. Complete the function isPalindrome so that it returns true if the string cstr is a palindrome (the same backwards as forwards) and false if it is not. The function uses the cstring library.

```
bool isPalindrome(char* cstr)
{
    char* front = cstr;
    char* back = cstr + strlen(cstr)-1;
    while (front < back)
    {
    // Complete code here
    }
    return true;
}
```

Here is a sample main function for quick and dirty testing:

```
int main()
{
    char s1[50] = "neveroddoreven";
    char s2[50] = "not a palindrome";
    cout << isPalindrome(s1) << endl; // true
    cout << isPalindrome(s2) << endl; // false
    return 0;
}
```

## PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways.

- 1. Do the Programming Project 5 in Chapter 7 using a dynamic array. In this version, use the dynamic array to store the integers. Allow an arbitrary number of integers instead of limiting the number of integers at most 49 entries in the array.

- 2. Do Programming Project 3 in Chapter 7. In this version of the problem, return a new dynamic array where all repeated letters are deleted instead of modifying the partially filled array. Don't forget to free the memory allocated for these returned dynamic arrays when the data is no longer needed.

- 3. Do Programming Project 11 in Chapter 7 using a dynamic array (or arrays). In this version, your program will ask the user how many rows the plane has and will handle that many rows (and so not always assume the plane has 7 rows as it did in Programming Project 11 of Chapter 7).

- 4. A palindrome word reads the same both backward and forward. Write a function that takes a string as an input parameter and tests whether the string is a palindrome or not. The program should have one pointer that points to the beginning of the original string. It should have another pointer that stores the original word from its end to its beginning, thus pointing to the end of the original word. If the two words in these pointers are the same, then it prints the word as a palindrome, otherwise prints the word as a nonpalindrome word.

- 5. You run four computer labs. Each lab contains computer stations that are numbered as shown in the table below:

| Lab Number | Computer Station Numbers |
|---|---|
| 1 | 1–5 |
| 2 | 1–6 |
| 3 | 1–4 |
| 4 | 1–3 |

Each user has a unique five-digit ID number. Whenever a user logs on, the user's ID, lab number, and the computer station number are transmitted to your system. For example, if user 49193 logs onto station 2 in lab 3, then your system receives (49193, 2, 3) as input data. Similarly, when a user logs off a station, then your system receives the lab number and computer station number.

Write a computer program that could be used to track, by lab, which user is logged onto which computer. For example, if user 49193 is logged into station 2 in lab 3 and user 99577 is logged into station 1 of lab 4, then your system might display the following:

```
Lab Number Computer Stations
1 1: empty 2: empty 3: empty 4: empty 5: empty
2 1: empty 2: empty 3: empty 4: empty 5: empty 6: empty
3 1: empty 2: 49193 3: empty 4: empty
4 1: 99577 2: empty 3: empty
```

Create a menu that allows the administrator to simulate the transmission of information by manually typing in the login or logoff data. Whenever someone logs in or out, the display should be updated. Also write a search option so that the administrator can type in a user ID and the system will output what lab and station number that user is logged into, or “None” if the user ID is not logged into any computer station.

You should use a fixed array of length 4 for the labs. Each array entry points to a dynamic array that stores the user login information for each respective computer station.

The structure is shown in the figure below. This structure is sometimes called a ragged array since the columns are of unequal length.

![](img/c90b04008604404dac5baf37159858ca_567_0.png)

- 6. One problem with dynamic arrays is that once the array is created using the new operator, the size cannot be changed. For example, you might want to add or delete entries from the array as you go. You can with a vector. This project asks you to create functions that use dynamic arrays to emulate the behavior of a vector.

![](img/c90b04008604404dac5baf37159858ca_567_1.png)

First, write a program that creates a dynamic array of five strings. Store five names of your choice into the dynamic array. Next, complete the following two functions:

```
string* addEntry(string *dynamicArray, int &size, string newEntry);
```

This function should create a new dynamic array one element larger than dynamicArray, copy all elements from dynamicArray into the new array, add the new entry to the end of the new array, increment size, delete dynamicArray, and return the new dynamic array.

```
string* deleteEntry(string *dynamicArray, int &size, string entryToDelete);
```

This function should search dynamicArray for entryToDelete. If not found, the request should be ignored and the unmodified dynamicArray
