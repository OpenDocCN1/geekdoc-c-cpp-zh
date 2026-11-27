```
void displayProd(char title[][TITLE_SIZE], char desc[][DESC_SIZE],
                 double price[], int index)
{
    cout << "Title: " << title[index] << endl;
    cout << "Description: " << desc[index] << endl;
    cout << "Price: $" << price[index] << endl;
}
```

# The Entire Program

Program 8-3 shows the entire program's source code.

```
// Demetris Leadership Center (DLC) product lookup program
// This program allows the user to enter a product number
// and then displays the title, description, and price of
// that product.
#include <iostream>
using namespace std;
const int NUM_PRODS = 9; // The number of products produced
const int TITLE_SIZE = 26; // The max size of a title string
const int DESC_SIZE = 12; // The max size of a desc. string
const int MIN_PRODNUM = 914; // The lowest product number
const int MAX_PRODNUM = 922; // The highest product number
// Function prototypes
int getProdNum();
int binarySearch(int [], int, int);
void displayProd(char [][TITLE_SIZE], char [][DESC_SIZE], double [], int);
int main()
{
    // Array of product IDs
    int id[NUM_PRODS] = {914, 915, 916, 917, 918, 919, 920,
    921, 922};
    // Array of product titles
    char title[NUM_PRODS][TITLE_SIZE] =
    { "Six Steps to Leadership",
    "Six Steps to Leadership",
    "The Road to Excellence",
    "Seven Lessons of Quality",
    "Seven Lessons of Quality",
    "Seven Lessons of Quality",
    "Seven Lessons of Quality",
    "Teams Are Made, Not Born",
    "Leadership for the Future",
    "Leadership for the Future"
    };
```