

### 7.5 Which of the following statements are valid array declarations?

```cpp
double d[30];
char[30] r;
int i[] = {3, 4, 3, 2};
float f[] = {2.3, 4.5, 6.6};
```

### 7.6 What is the array index type? What is the smallest index? What is the representation of the third element in an array named a?

### 7.7 Write C++ statements to do the following:

- a. Declare an array to hold 10 double values.
- b. Assign value 5.5 to the last element in the array.
- c. Display the sum of the first two elements.
- d. Write a loop that computes the sum of all elements in the array.
- e. Write a loop that finds the minimum element in the array.
- f. Randomly generate an index and display the element at this index in the array.
- g. Use an array initializer to declare another array with initial values 3 5.5 5 4.52, and 5.6.

### 7.8 What happens when your program attempts to access an array element with an invalid index?

### 7.9 Find and fix the errors in the following code:

```cpp
int main()
{
    double[100] r;
    for (int i = 0; i < 100; i++);
        r(i) = rand() % 100;
}
```

### 7.10 What is the output of the following code?

```cpp
int list[] = {1, 2, 3, 4, 5, 6};
for (int i = 1; i < 6; i++)
    list[i] = list[i - 1];
for (int i = 0; i < 6; i++)
    cout << list[i] << " ";
```

### 7.3 Problem: Lotto Numbers

The problem is to write a program that checks if all the input numbers cover 1 to 99. Each Pick-10 lotto ticket has 10 unique numbers ranging from 1 to 99. Suppose you buy a lot of tickets and would like to have them cover all numbers from 1 to 99. Write a program that reads the ticket numbers from a file and checks whether all numbers are covered. Assume the last number in the file is 0. Suppose the file contains the numbers

```
80 3 87 62 30 90 10 21 46 27
12 40 83 9 39 88 95 59 20 37
80 40 87 67 31 90 11 24 56 77
11 48 51 42 8 74 1 41 36 53
```

```
52 82 16 72 19 70 44 56 29 33
54 64 99 14 23 22 94 79 55 2
60 86 34 4 31 63 84 89 7 78
43 93 97 45 25 38 28 26 85 49
47 65 57 67 73 69 32 71 24 66
92 98 96 77 6 75 17 61 58 13
35 81 8 15 5 68 91 50 76
0
```

Your program should display

The tickets cover all numbers

Suppose the file contains the numbers

```
11 48 51 42 8 74 1 41 36 53
52 82 16 72 19 70 44 56 29 33
0
```

Your program should display

The tickets don't cover all numbers

How do you mark a number as covered? You can declare an array with 99 bool elements. Each element in the array can be used to mark whether a number is covered. Let the array be `isCovered`. Initially, each element is false, as shown in Figure 7.2a. Whenever a number is read, its corresponding element is set to true. Suppose the numbers entered are 1, 2, 3, 99, 0. When number 1 is read, `isCovered[1 - 1]` is set to `true` (see Figure 7.2b). When number 2 is read, `isCovered[2 - 1]` is set to `true` (see Figure 7.2c). When number 3 is read, `isCovered[3 - 1]` is set to `true` (see Figure 7.2d). When number 99 is read, set `isCovered[99 - 1]` to `true` (see Figure 7.2e).

![](img/ee1edca5e149dc7b6a059a942086b278_298_0.png)

Figure 7.2 If number i appears in a lotto ticket, isCovered[i-1] is set to true.

The algorithm for the program can be described as follows:

```
for each number k read from the file,
    mark number k as covered by setting isCovered[k - 1] true;

if every isCovered[i] is true
    The tickets cover all numbers
else
    The tickets don't cover all numbers
```

The complete program is given in Listing 7.2.

### LISTING 7.2 LottoNumbers.cpp

```cpp
#include <iostream>
using namespace std;
int main()
{
   bool isCovered[99];
   int number; // number read from a file
   // Initialize the array
   for (int i = 0; i < 99; i++)
      isCovered[i] = false;
   // Read each number and mark its corresponding element covered
   cin >> number;
   while (number != 0)
   {
      isCovered[number - 1] = true;
      cin >> number;
   }
   // Check if all covered
   bool allCovered = true; // Assume all covered initially
   for (int i = 0; i < 99; i++)
   {
      if (!isCovered[i])
      {
         allCovered = false; // Find one number not covered
         break;
      }
   }
   // Display result
   if (allCovered)
      cout << "The tickets cover all numbers" << endl;
   else
      cout << "The tickets don't cover all numbers" << endl;
   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_299_0.png)

Suppose you have created a text file named LottoNumbers.txt that contains the input data 2 5 6 5 4 3 23 43 2 0. You can run the program using the following command:

```
g++ LottoNumbers.cpp -o LottoNumbers.exe
LottoNumbers.exe < LottoNumbers.txt
```

The program can be traced as follows:

| Line# | [1] | [2] | [3] | [4] | [5] | [22] | [42] | number | allCovered |
|---|---|---|---|---|---|---|---|---|---|
| 11 | false | false | false | false | false | false | false | | |
| 14 | | | | | | | | 2 | |
| 17 | true | | | | | | | | |
| 18 | | | | | | | | 5 | |
| 17 | | true | | | | | | | |
| 18 | | | | | | | | 6 | |
| 17 | | | | | true | | | 5 | |
| 18 | | | | true | | | | 4 | |
| 17 | | | true | | | | | 3 | |
| 18 | true | | | | | | | 23 | |
| 17 | | | | | | true | | 43 | |
| 18 | | | | | | | true | 2 | |
| 17 | true | | | | | | | 0 | |
| 18 | | | | | | | | | true |
| 22 | | | | | | | | | false |
| 24(i=0) | | | | | | | | | |

The program declares an array of 99 bool elements (line 6) and initializes each element to false (lines 10–11). It reads the first number from the file (line 14). The program then repeats the following operations in a loop:

- If the number is not zero, set its corresponding value in array isCovered to true (line 17);
- Read the next number (line 18).

When the input is 0, the input ends. The program checks whether all numbers are covered in lines 22–28 and displays the result in lines 31–34.

### 7.4 Problem: Deck of Cards

The problem is to create a program that will randomly select four cards from a deck of 52 cards.

All the cards can be represented using an array named deck, filled with initial values 0 to 51, as follows:

```
int deck[52];
// Initialize cards
for (int i = 0; i < NUMBER_OF_CARDS; i++)
    deck[i] = i;
```

Card numbers 0 to 12, 13 to 25, 26 to 38, 39 to 51 represent 13 spades, 13 hearts, 13 diamonds, and 13 clubs, respectively, as shown in Figure 7.3. cardNumber / 13 determines the suit of the card and cardNumber % 13 determines the rank of the card, as shown in Figure 7.4. After shuffling the array deck, pick the first four cards from deck.

![](img/ee1edca5e149dc7b6a059a942086b278_301_0.png)

FIGURE 7.3 Fifty-two cards are stored in an array named deck.

![](img/ee1edca5e149dc7b6a059a942086b278_301_1.png)

FIGURE 7.4 A card number identifies to a card.

Listing 7.3 gives the solution to the problem.

```cpp
Listing 7.3 DeckOfCards.cpp
#include <iostream>
#include <ctime>
#include <string>
using namespace std;

int main()
{
   const int NUMBER_OF_CARDS = 52;
   int deck[NUMBER_OF_CARDS];
   string suits[] = {"Spades", "Hearts", "Diamonds", "Clubs"};
   string ranks[] = {"Ace", "2", "3", "4", "5", "6", "7", "8", "9",
      "10", "Jack", "Queen", "King"};

   // Initialize cards
   for (int i = 0; i < NUMBER_OF_CARDS; i++)
      deck[i] = i;

   // Shuffle the cards
   srand(time(0));
   for (int i = 0; i < NUMBER_OF_CARDS; i++)
   {
       // Generate an index randomly
       int index = rand() % NUMBER_OF_CARDS;
       int temp = deck[i];
       deck[i] = deck[index];
       deck[index] = temp;
   }

   // Display the first four cards
   for (int i = 0; i < 4; i++)
   {
       string suit = suits[deck[i] / 13];
       string rank = ranks[deck[i] % 13];
       cout << "Card number " << deck[i] << ": "
            << rank << " of " << suit << endl;
   }

   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_302_0.png)

| Output |
|---|
| Card number 6: 7 of Spades |
| Card number 48: 10 of Clubs |
| Card number 11: Queen of Spades |
| Card number 24: Queen of Hearts |

The program defines an array deck for 52 cards (line 9). The deck is initialized with values 0 to 51 in lines 15-16. A deck value 0 represents the card Ace of Spades, 1 represents the card 2 of Spades, 13 represents the card Ace of Hearts, and 14 represents the card 2 of Hearts. Lines 20-27 randomly shuffle the deck. After a deck is shuffled, deck[i] contains an arbitrary value. deck[i] / 13 is 0, 1, 2, or 3, which determines a suit (line 32). deck[i] % 13 is a value between 0 and 12, which determines a rank (line 33). If the suits array is not defined, you would have to determine the suit using a lengthy multiway if-else statement as follows:

```
if (deck[i] / 13 == 0)
    cout << "suit is Spades" << endl;
else if (deck[i] / 13 == 1)
    cout << "suit is Hearts" << endl;
else if (deck[i] / 13 == 2)
    cout << "suit is Diamonds" << endl;
else
    cout << "suit is Clubs" << endl;
```

With suits = {"Spades", "Hearts", "Diamonds", "Clubs"} declared as an array, suits[deck[i] / 13] gives the suit for the deck. Using arrays greatly simplifies the solution for this program.

### 7.5 Passing Arrays to Functions

When an array argument is passed to a function, its starting address is passed to the array parameter in the function. Both parameter and argument refer to the same array.

Just as you can pass single values to a function, you also can pass an entire array to a function. Listing 7.4 gives an example to demonstrate how to declare and invoke this type of function.

