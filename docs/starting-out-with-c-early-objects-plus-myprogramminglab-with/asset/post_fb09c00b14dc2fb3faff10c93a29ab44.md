
## Program 9-3 (continued)

```
public:
   Inventory()       // Default constructor
   { itemCode = "XXX"; description = " "; price = 0.0; }

   Inventory(string c, string d, double p) // 3 argument constructor
   { itemCode = c;
     description = d;
     price = p;
   }

   // Add methods setCode, setDescription, and setPrice here.

   // Get functions to retrieve member variable values
   string getCode() const
   { string code = itemCode;
     return code;
   }

   string getDescription() const
   { string d = description;
     return d;
   }

   double getPrice() const
   { return price;
   }

};
// End Inventory class declaration

// Program that uses the Inventory class

// Function prototype
int search(Inventory[], int, string);
/*********************************************************************
 *                     main                                          *
 *********************************************************************/

int main()
{
   const int SIZE = 6;

   // Create and initialize the array of Inventory objects
   Inventory silverware[SIZE] =
   { Inventory("$15", "soup spoon", 2.35),
     Inventory("$12", "teaspoon", 2.19),
     Inventory("$15", "dinner fork", 3.19),
     Inventory("$09", "salad fork ", 2.25),
     Inventory("$30", "knife", 2.35),
     Inventory("$41", "steak knife", 4.15) };

   string desiredCode;   // The itemCode to search for
   int pos;              // Position of desired object in the array
   char doAgain;         // Look up another price (Y/N)?   (program continues)
```

## Program 9-3 (continued)

```
68 do
69 {
70 // Get the itemCode to search for
71 cout << "\nEnter an item code: ";
72 cin >> desiredCode;
73
74 // Search for the object
75 pos = search(silverware, SIZE, desiredCode);
76
77 // If pos == -1, the code was not found
78 if (pos == -1)
79 {
80 cout << "That code does not exist in the array\n";
81 }
82 else
83 { // The object was found, so use pos to get the
84 // description and price
85 cout << "This " << silverware[pos].getDescription()
86 << " costs $" << silverware[pos].getPrice() << endl;
87 }
88
89 // Does the user want to look up another price?
90 cout << "\nLook up another price (Y/N)? ";
91 cin >> doAgain;
92 } while (doAgain == 'Y' || doAgain == 'y');
93
94 return 0;
95 }// End main
96
97 /****************************************************************
98 *
99 * This function performs a linear search on an array of *
100 * Inventory objects, using itemCode as the key field. *
101 * If the desired code is found, its array subscript is *
102 * returned. Otherwise, -1 is returned. *
103 *****************************************************************/
104 int search(const Inventory object[], int size, string value)
105 {
106 int index = 0; // Used as a subscript to search array
107 int position = -1; // Used to record position of search value
108 bool found = false; // Flag to indicate if the value was found
109
110 while (index < size && !found)
111 {
112 if (object[index].getCode() == value) // If the value is found
113 {
114 found = true; // Set the flag
115 position = index; // Record the value's subscript
116 index++; // Go to the next element
117 }
118 }
119 return position; // Return the position, or -1
120 }// End search
```

## Program 9-3 (continued)

### Program Output with Example Input Shown in Bold
Enter an item code: F15[Enter]
This dinner fork costs $3.19
Look up another price (Y/N)? n[Enter]

Recall from Chapter 7 when an object is passed to a function as a constant reference, any of the object’s member functions that the receiving function will call must also be defined with the key word const. This is also the case when an array of objects is passed to a function. In Program 9-3 the search function uses a const array parameter to receive the array of Inventory objects in order to safeguard it from any changes being made to it. Therefore, the Inventory class member functions it calls are also declared to be const.

## Checkpoint

- 9.1 Describe the difference between the linear search and the binary search.
- 9.2 On average, with an array of 20,000 elements, how many comparisons will the linear search perform? (Assume the items being searched for are consistently found in the array.)
- 9.3 With an array of 20,000 elements, what is the maximum number of comparisons the binary search will perform?
- 9.4 If a linear search is performed on an array, and it is known that some items are searched for more frequently than others, how can the contents of the array be reordered to improve the average performance of the search?

## 9.3 Introduction to Sorting Algorithms

CONCEPT: Sorting algorithms are used to arrange data into some order.

Often the data in an array must be sorted in some order. Customer lists, for instance, are commonly sorted in alphabetical order. Student grades might be sorted from highest to lowest. Mailing label records could be sorted by ZIP code. To sort the data in an array, the programmer must use an appropriate sorting algorithm. A sorting algorithm is a technique for scanning through an array and rearranging its contents in some specific order. This section will introduce two simple sorting algorithms: the bubble sort and the selection sort.

### The Bubble Sort

The bubble sort is an easy way to arrange data in ascending or descending order. Sorting data in ascending order means placing the values in order from lowest to highest. Sorting in descending order means placing them in order from highest to lowest. Bubble sort works by comparing each element in the array with its neighbor and swapping them if they are not in the desired order. Let’s see how it arranges the following array’s elements in ascending order:

| 7 | 2 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

The bubble sort starts by comparing the first two elements in the array. If element 0 is greater than element 1, they are exchanged. After the exchange, the array appears as

| 2 | 7 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

This process is repeated with elements 1 and 2. If element 1 is greater than element 2, they are exchanged. The array now appears as

| 2 | 3 | 7 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Next, elements 2 and 3 are compared. However, in this array, these two elements are already in the proper order (element 2 is less than element 3), so no exchange takes place.

As the cycle continues, elements 3 and 4 are compared. Once again, because they are already in the proper order, no exchange is necessary. When elements 4 and 5 are compared, however, an exchange must take place because element 4 is greater than element 5. The array now appears as

| 2 | 3 | 7 | 8 | 1 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

At this point, the entire array has been scanned. This is called the first pass of the sort. Notice that the largest value is now correctly placed in the last array element. However, the rest of the array is not yet sorted. So the sort starts over again with elements 0 and 1. Because they are in the proper order, no exchange takes place. Elements 1 and 2 are compared next, but once again, no exchange takes place. This continues until elements 3 and 4 are compared. Because element 3 is greater than element 4, they are exchanged. The array now appears as

| 2 | 3 | 7 | 1 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Notice that this second pass over the array elements has placed the second largest number in the next to the last array element. This process will continue, with the sort repeatedly passing through the array and placing at least one number in order on each pass, until the array is fully sorted. Ultimately, the array will appear as

| 1 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Here is the bubble sort in pseudocode. Notice that it uses a pair of nested loops. The outer loop, a do-while loop, iterates once for each pass of the sort. The inner loop, a for loop, holds the code that does all the comparisons and needed swaps during a pass. If two elements are exchanged, the swap flag variable is set to true. The outer loop continues iterating, causing additional passes to be made, until it finds the swap flag false, meaning that no elements were swapped on the previous pass. This indicates that the array is now fully sorted.
