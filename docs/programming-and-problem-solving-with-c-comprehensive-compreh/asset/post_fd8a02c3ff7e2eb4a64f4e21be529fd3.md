
6. Wrap the For loop written in Exercise 5 in an **int**-returning function called **Greatest** that takes the array and its size as parameters and returns the value in **max** after the array is deleted. Be sure to change the loop to work with the given array size rather than the constant 100.

7. Write an **int**-returning function that prompts the user for the number of values to be entered, creates an **int** array of that size, and reads that many values into it. The function then passes this array to the **Greatest** function defined in Exercise 6, and returns the result from that function as its own result. Call the new function **GetGreatestInput**.

8. A class called **Circuit** has two private dynamic array data members called **source** and **sink**. Write a destructor for the class that ensures that the dynamic data is destroyed.

9. Write a code segment that checks whether the pointer **oldValue** actually points to a valid memory location. If it does, then its contents are assigned to **newValue**. If not, then **newValue** is assigned a new **int** variable from the heap.

10. Write a code segment that checks whether the pointers **oldValue** and **newValue** point to different locations. If they do, then delete the value pointed to by **oldValue**; otherwise, do nothing.

11. Given the dynamic linked implementation of a linked list shown below, write expressions that do the following, assuming that **currPtr** is somewhere in the middle of the list: **a.** Access the component member of the first list element. **b.** Advance **currPtr** to point to the next element. **c.** Access the component member of the next element (the one that follows the current element). **d.** Access the component member of the element that follows the next element.

```cpp
typedef int ComponentType;
struct NodeType;
typedef NodeType* NodePtr;
struct NodeType
{
    ComponentType component;
    NodePtr link;
};

NodePtr lastPtr;
NodePtr listPtr;
NodePtr currPtr;
NodePtr newNodePtr;
```

- 12. Given the declarations in Exercise 11, write a code segment that creates a new node, assigns the value 100 to the component member, links listPtr to the new node, and sets currPtr to also point to the node.

- 13. Given the declarations in Exercise 11, and the fact that the first node has been inserted into the list as in Exercise 12, write a code segment that creates a new node with the component value equal to 212 and inserts this node at the end of the list, updating any pointers as necessary.

- 14. Given the declarations in Exercise 11, assume that the list has a large collection of members and that currPtr is somewhere in the middle of the list. Write a code segment to insert a new node with the component value of 32 following the node pointed to by currPtr, and update currPtr to point to the new node.

- 15. Given the declarations in Exercise 11, assume that the list has a large collection of members and that currPtr is somewhere in the middle of the list. Write a code segment to remove the node following the node pointed to by currPtr and reinsert it at the head of the list.

- 16. Given the declarations in Exercise 11, write a void function that sorts the elements of the list in ascending order. The sort algorithm will scan the list, keeping a pointer to the lowest value seen thus far. When the end of the list is reached, the lowest value will be removed from that point and inserted at the end of a new list. After all of the elements have been moved from the original list to the new sorted list, change listPtr and currPtr to point to the first element of the new list. That way, when the function returns, the client code will simply see the list as having been sorted.

- 17. Given the code for the sorted delete operation on page 739, walk through the following deletions.

  - a. Delete from an empty list.
  - b. Delete 20 from the list on page 740.
  - c. Delete 30 from the list on page 740.

- 18. Write the code for the sorted version of IsThere.

## Programming Problems

- 1. Imagine you have been asked by a first grade teacher to create a hangman game for her students to help them with spelling and word recognition. In the game of hangman you are first presented with a list of blanks representing unknown letters of a hidden word. You must then guess a letter to see if that letter exists in the word. If it does, the blank that corresponds to the guessed letter is then displayed along with blanks for the letters that have not been guessed yet. If you guess a previously guessed letter you get to try again. If you guess wrong you incrementally move toward being hung. You have eight bad guesses until you lose the game. To represent the different states of “being hung” we will use the values PLATFORM, HEAD, BODY, LEFT_ARM, RIGHT_ARM, LEFT_LEG, RIGHT_LEG, and HUNG. To implement the game you should use the Linked List ADT to represent the word being guessed. Each element in the list should be an object of type Slot that stores the letter of the word and a boolean that indicates if the letter is to be displayed or if a blank should be displayed. The Slot class should provide the appropriate observer and mutator methods for accessing and manipulating a slot. You should use a second linked list to represent the letters that have already been guessed and an enumeration to represent the states of the game. Your program should keep asking the user for another guess until either the entire word has been guessed or the state of the game is HUNG. After each guess, the program should display the current state of the word to be guessed, the list of characters already guessed, and the state of the game.

- 2. You are working for your state’s motor vehicle registry, and it has been discovered that some people in the driver’s license database have multiple records. The license records are stored in alphabetical order on a set of files, one file per letter in the alphabet. The first file is licensesa.dat, and the last is licensesz.dat. For this problem, we'll just focus on getting the program to work for the licensesa.dat file. Each record consists of a license number (an eight-digit integer), a name, and an address, all on a single line. For the purposes of this problem, the name and address can be stored in a single string because they are not processed separately. The license number and the corresponding string should be kept together in a struct.
Use the functions of the SortedList class to create a list of numbers that contains no duplicates. If a duplicate is found in the data file, write the contents of the original entry (first one encountered) and the contents of any duplicates in the file on file duplicates.dat.

- 3. You're working for a company that wants to take client contact information as it is entered by a salesperson from a stack of business cards that he or she has collected, and output the information to a file (contacts.dat) in alphabetical order. The program should prompt the salesperson for each of the following values for each card:

  - Last name
  - First name
  - Middle name or initial
  - Title
  - Company name
  - Street address
  - City
  - State
  - ZIP code
  - Phone number
  - Fax number
  - Email address

After the data are entered for each card, the user should be asked if there is another card to enter. Each card should be inserted into a sorted list, whose key is the last name. After all the data are entered, iterate through the list, writing each card onto file contacts.dat. Use the SortedList modified in the Problem-Solving Case Study.

- 4. You are working for a company that has a collection of files, each of which contains information from business cards. The files are created by another program (see Problem 3 for a description of what this program outputs). The company would like to merge the files into a single file, sorted alphabetically by last name. The user should be prompted to enter the names of the files, until a file name of “done” is entered. Once all of the data has been input, the sorted data should be written back out to a file called mergedcontacts.dat.

- 5. Create a new List ADT where duplicates are allowed. Define the delete operation to delete all copies of an item. Implement both an unordered version of the list and a sorted version.

- 6. Use the sorted list version defined and implemented in Problem 5 to solve Problem 2.

- 7. Use the sorted list version defined and implemented in Problem 5 to solve Problem 4.

## Case Study Follow-Up

- 1. We did not discuss a copy-constructor or a destructor for the revised SortedList class. Would these functions have to be changed to use ComparedTo? Explain.

- 2. The classes in this case study have been built up over several chapters. Does this process demonstrate functional decomposition or object-oriented design? Explain.

- 3. Outline the next step in constructing an appointment calendar.

1. In Chapter 16, we will see how operators such as = can be given new meaning through a mechanism called overloading. Using overloading, it becomes possible to create an = operation for a class that implements deep copying. For example, that is how the string class avoids performing a shallow copy when one string is assigned to another.
