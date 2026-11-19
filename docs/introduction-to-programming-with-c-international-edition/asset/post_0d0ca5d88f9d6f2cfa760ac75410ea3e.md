
- 11. A constant function does not change the values of any data fields.
- 12. You can specify a member function to be constant by placing the const modifier at the end of the function declaration.
- 13. The object-oriented approach combines the power of the procedural paradigm with an added dimension that integrates data with operations into objects.
- 14. The procedural paradigm focuses on designing functions. The object-oriented paradigm couples data and functions together into objects.
- 15. Software design using the object-oriented paradigm focuses on objects and operations on objects.
- 16. An object can contain another object. The relationship between the two is called composition.
- 17. Some guidelines for class design are cohesion, consistency, encapsulation, clarity, and completeness.

## Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

## PROGRAMMING EXERCISES

### Sections 10.2–10.6

### 10.1 (Anagrams)

Write a function that checks whether two words are anagrams. Two words are anagrams if they contain the same letters in any order. For example, “silent” and “listen” are anagrams. The header of the function is as follows:

```
bool isAnagram(const string& s1, const string& s2)
```

Write a test program that prompts the user to enter two strings and checks whether they are anagrams. Here are sample runs:

![](img/a3e51f581794c1a71fc8822a36605679_429_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_429_1.png)

### 10.2 (Common characters)

Write a function that returns the common characters of two strings using the following header:

```
string commonChars(const string& s1, const string& s2)
```

Write a test program that prompts the user to enter two strings and display their common characters. Here are some sample runs:

```
Enter a string s1: abcd [Enter]
Enter a string s2: aecaten [Enter]
The common characters are ac
```

```
Enter a string s1: abcd [Enter]
Enter a string s2: efg [Enter]
No common characters
```

### 10.3 (Bioinformatics: find genes)

Biologists use a sequence of letters A, C, T, and G to model a *gene*. A *gene* is a substring of a genome that starts after a triplet ATG and ends before a triplet TAG, TAA, or TGA. Furthermore, the length of a gene string is a multiple of 3 and the gene does not contain any of the triplets ATG, TAG, TAA, and TGA. Write a program that prompts the user to enter a genome and displays all genes in the genome. If no gene is found in the input sequence, displays no gene. Here are the sample runs:

```
Enter a genome string: TTATGTTTTAAGGATCGGCCGTTAGTTT [Enter]
TTT
GGGTCGT
```

```
Enter a genome string: TGTGTGTATAT [Enter]
no gene is found
```

### 10.4 (Sort characters in a string)

Write a function that returns a sorted string using the following header: `string sort(string& s)` Write a test program that prompts the user to enter a string and displays the new sorted string. Here is a sample run of the program:

```
Enter a string s: silent [Enter]
The sorted string is eilnst
```

### 10.5 (Check palindrome)

Write the following function to check whether a string is a palindrome assuming letters are case-insensitive: `bool isPalindrome(const string& s)` Write a test program that reads a string and displays whether it is a palindrome. Here are some sample runs:

```
Enter a string s: AbA [Enter]
Aba is a palindrome
```

```
Enter a string s: AcBa [Enter]
Acba is not a palindrome
```

### 10.6 (Count the vowels in a string)

Write the countVowels function which counts the number of vowels using the string class as follows:

```
int countVowels(const string &s)
```

Write a test program that prompts the user to enter a string, invokes the countVowels function and displays the total number of vowels in the string.

### 10.7 (Count occurrences of each digit in an integer)

Write the countDigits function using the following header to count the occurrences of each digit:

```
void countDigits(const int & number, int dArray[], int size)
```

where size is the size of the dArray array. In this case, it is 10 to store the count of ten digits i.e., from 0 to 9.

Write a test program that prompts the user to enter an integer, invokes the countDigits function, and displays the counts of each digit in the given integer.

### 10.8 (Financial application: monetary units)

Rewrite Listing 2.12, ComputeChange.cpp, to fix the possible loss of accuracy when converting a float value to an integer value. Enter the input as a string such as "11.56". Your program should extract the dollar amount before the decimal point and the cents after the decimal amount.

### 10.9 (Guess capitals)

Write a program that repeatedly prompts the user to enter a capital for a state. Upon receiving the user input, the program reports whether the answer is correct. A sample run is shown below:

![](img/a3e51f581794c1a71fc8822a36605679_431_0.png)

Assume that fifty states and their capitals are stored in a two-dimensional array, as shown in Figure 10.18. The program prompts the user to enter ten states' capitals and displays the total correct count.

| Alabama | Montgomery |
| Alaska | Juneau |
| Arizona | Phoenix |
| ... | ... |

### FIGURE 10.18 A two-dimensional array stores states and their capitals.

### Section 10.7

### 10.10 (The MyInteger class)

Design a class named MyInteger. The class contains the following:

- An int data field named value that stores the int value represented by this object.
- A constructor that creates a MyInteger object for the specified int value.
- A constant get function that return the int value.
- Constant functions isEven(), isOdd(), isPrime() that return true if the value is even, odd, or prime, respectively.
- Static functions isEven(int), isOdd(int), isPrime(int) that return true if the specified value is even, odd, or prime, respectively.

![](img/a3e51f581794c1a71fc8822a36605679_431_1.png)

- Static functions `isEven(const MyInteger&)`, `isOdd(const MyInteger&)`, `isPrime(const MyInteger&)` that return true if the specified value is even, odd, or prime, respectively.
- Constant functions `equals(int)` and `equals(const MyInteger&)` that return true if the value in the object is equal to the specified value.
- A static function `parseInt(const string&)` that converts a string to an `int` value.

Draw the UML diagram for the class. Implement the class. Write a client program that tests all functions in the class.

### 10.11 (Modify the Loan class)

Rewrite the Loan class in Listing 9.13 to add two static functions for computing monthly payment and total payment, as follows:

```
double getMonthlyPayment(double annualInterestRate,
int numberOfYears, double LoanAmount)

double getTotalPayment(double annualInterestRate,
int numberOfYears, double LoanAmount)
```

Write a client program to test these two functions.

### Sections 10.8-10.11

### 10.12 (The Stock class)

Design a class named `Stock` that contains the following:

- A string data field named `symbol` for the stock's symbol.
- A string data field named `name` for the stock's name.
- A `double` data field named `previousClosingPrice` that stores the stock price for the previous day.
- A `double` data field named `currentPrice` that stores the stock price for the current time.
- A constructor that creates a stock with specified symbol and name.
- The constant accessor functions for all data fields.
- The mutator functions for `previousClosingPrice` and `currentPrice`.
- A constant function named `getChangePercent()` that returns the percentage changed from `previousClosingPrice` to `currentPrice`.

Draw the UML diagram for the class. Implement the class. Write a test program that creates a `Stock` object with the stock symbol MSFT, the name Microsoft Corporation, and the previous closing price of 27.5. Set a new current price to 27.6 and display the price-change percentage.

### 10.13 (Geometry: n-sided regular polygon)

An n-sided regular polygon has n sides of the same length, and all its angles have the same degree (i.e., the polygon is both equilateral and equiangular). Design a class named `RegularPolygon` that contains the following:

- A private `int` data field named `n` that defines the number of sides in the polygon.
- A private `double` data field named `side` that stores the length of the side.
- A private `double` data field named `x` that defines the x-coordinate of the center of the polygon.
- A private `double` data field named `y` that defines the y-coordinate of the center of the polygon.
- A no-arg constructor that creates a regular polygon with `n`, `side` 1, `x` 0, and `y` 0.
- A constructor that creates a regular polygon with the specified number of sides, length of side, and centered at (0, 0).
- A constructor that creates a regular polygon with the specified number of sides, length of side, and x- and y-coordinates.
