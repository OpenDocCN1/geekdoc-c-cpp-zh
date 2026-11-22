
In other words, the second Student object's memory address is stored in the pointer that belongs to the first Student. The second element in the linked list chain holds the second Student object and a pointer to the address of a third Student, and so on. The last Student's pointer typically holds a dummy value, such as a null character, to indicate the end of the list.

The diagram in Figure 11-23 illustrates a linked list of Students. The first Student, Ewa Shannon, is stored at memory address 2000. Besides her Student data, the linked list object holds a pointer to address 2500, where George Thoma's Student data is stored. The last Student link, Don Anderson, holds null in the linking pointer, because there is no one else in the list.

![](img/931ae0131a3043a96531f0f62c6ccd8c_547_0.png)

Figure 11-23 A linked list of Students

The school that uses the linked list to link Students in order of registration might want to link Employee objects by Social Security number, InventorySupply objects by item number, and Alumnus objects by a combination of major, year of graduation, and student ID number. Although each of the diverse objects Student, Employee, and Alumnus has a different size, different data members, and different functions, the procedures involved in creating the linked lists are basically the same.

Many linked lists provide more than a pointer to the next logical object. For example, they might contain another pointer to the previous object, enabling the list to be traversed backwards as well as forward. Providing this extra link adds complexity to the programming task, but adds functionality to the linked list.

No matter what types of objects are linked, procedures must be developed to establish links between objects and to insert new member objects into appropriate spots within the linked list. The procedures include assigning the correct linking pointer values to the new list members. Other common procedures are deleting a member from the list, reordering the list, and retrieving and displaying the objects from a list. You also might want functions that count the number of items in a list or functions that search through a list for a certain object and pinpoint its position. Each of these functions may prove useful in a linked list, regardless of what type of object is being linked.

A generic class that holds an object and a link, and holds all linked list functions that handle the list's chores, is a useful tool when working with lists, whether they link students, employees, supplies, or alumni. Because a generic class of this type is so useful, the developers of C++ have already created such a container class. Its name is list, and it contains functions such as merge() and reverse(). The list container class is a template class because the programmers who designed your compiler could not have predicted the exact characteristics of all classes you might create. Even if they could, it would have been pointless to develop an Employee linked list class, a Student linked list class, and an InventorySupply linked list class when the "linking" aspects are identical in each case. If you use the list container class, you never have to write your own linked list class, and you can use this tool with any class you create.

Different compilers include different built-in container classes. Indeed, some compilers may not offer any. The more container classes your compiler supplies, the less often you will need to write your own template classes. Nevertheless, it is still beneficial to understand how you would create your own container class if you found a need to do so.

In Microsoft C++ .NET, the list class is called forward_list because it's an older compiler. In older compilers, the class was named list.

The list class is a built-in class in most C++ compilers. In this chapter, you will learn about another built-in class.

## TWO TRUTHS AND A LIE: UNDERSTANDING THE USEFULNESS OF CONTAINER CLASSES

- 1. A container class is a template class that has been written to perform common class tasks; the purpose of container classes is to manage groups of other classes.
- 2. A linked list is the name for a class that contains an array of objects.
- 3. The developers of C++ have created a container class named list that contains functions such as merge() and reverse().

The lie is statement #2. A linked list is a chain of objects each of which consists of at least two parts—the object itself and a pointer to another object.

## CREATING AN ARRAY TEMPLATE CLASS

When you create an array, you create a list of same-type objects at adjacent memory locations. You perform many standard operations on array data, no matter what type is involved. For example, whether you are working with integers, characters, or Employees, you often want to perform generic tasks such as storing the data into array locations, displaying the array, and displaying only the first element of the array. Class templates offer the perfect way to create generic functions that accomplish these tasks for any type of array.

You can create a generic Array class with two private data members: a pointer to the beginning of the array, and an integer representing the size of the array. The public functions include a constructor and member functions that show every element in the Array, and show the first Array element only. Figure 11-24 contains the Array class definition.

```
template<class T>
class Array
{
    private:
        T *data; // T is the type of the array
        int size;
    public:
        Array(T *d, int s);
        void showList();
        void showFirst();
};

template<class T>
Array<T>::Array(T *d, int s)
{
    data = d;
    size = s;
}

template<class T>
void Array<T>::showList()
{
    cout << "Enter list: " << endl;
    for(int x = 0; x < size; ++x)
        cout << data[x] << endl;
    cout << "____________________" << endl;
}

template<class T>
void Array<T>::showFirst()
{
    cout << "First element is ";
    cout << data[0] << endl;
}
```

Figure 11-24 The Array class

The Array class constructor assigns the argument's array address to the Array class array address, and assigns the argument's array size to the Array class member size. For example, if an array of three integers is sent to the constructor, then the data pointer holds the address of the integer array, and the size variable holds 3.

The showList() function displays each element of the Array, from element 0 up through 1 less than size. The last cout statement in the showList() function displays a dashed line that serves as a separator that shows where the list ends. This statement is part of the function for cosmetic reasons—when you display several lists in a row, the dashed line makes it easy to see where one list ends and another begins.

Remember that an array subscript for an array can hold a value of 0 through 1 less than the array's size. For example, a 10-element array uses subscripts 0 through 9.

The showFirst() function is even simpler than the showList() function—it simply shows element 0 of the Array.

When you create an Array object, you must supply the beginning address of the array and the size of the array. Assuming you have declared an array such as int nums[4]; , then you can call the constructor for an arrayOfIntegers with the following statement:

```
Array<int> arrayOfIntegers(nums, 4);
```

The two arguments to the Array object are the name of the nums array and the number of elements it contains.

You first learned about the sizeof() operator in Chapter 1.

Instead of hard-coding the size of the array with a constant such as 4, you can calculate the array size. If you divide the size of an array in bytes by the size of one element of the array in bytes, the result is the number of elements in the array. For example, the following statement serves to calculate the arraySize by dividing the size of nums (the array) by the size of nums[0] (one element of the array).

```
int arraySize = sizeof(nums)/sizeof(nums[0]);
```

Later in this chapter you will be introduced to the vector class. When you use the vector class, determining the number of elements in a list is easier.

You can use the calculated value arraySize in the declaration of arrayOfIntegers, as in the following:

```
Array<int> arrayOfIntegers(nums, arraySize);
```

Using a calculated array size means that if you change the size of the array later, this argument to the Array constructor will not have to be changed; its value will automatically be recalculated.

The Array class can be used with arrays of ints, doubles, chars, or any other data type. For example, Figures 11-25 and 11-26 show a Book class and a Client class, respectively. Neither contains anything unusual; you have created many similar classes. Each contains some private data, a function that sets values, and an overloaded insertion operator. (Any type of object that will be stored in the Array class must be able to be displayed using << either the showList() or showFirst() function will be used.) Arrays of these objects can be used with the Array class as well as the simpler data types can.
