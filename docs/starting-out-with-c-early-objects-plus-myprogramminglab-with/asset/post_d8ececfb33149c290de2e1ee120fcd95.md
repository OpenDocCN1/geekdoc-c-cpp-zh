
## Program 3-35 (with hand trace chart empty) (continued)

```
Program Output with Example Input Shown in Bold
Enter the first number: 10[Enter]
Enter the second number: 20[Enter]
Enter the third number: 30[Enter]
The average is 40
```

Notice that the program runs, but it displays an incorrect average. The correct average of 10, 20, and 30 is 20, not 40. To find the error we will hand trace the program.

To hand trace a program, you step through each statement, you observe the operation that is taking place, and then record the contents of the variables after the statement executes. After the hand trace is complete, the chart will appear as follows. We have written question marks in the chart where we do not yet know the contents of a variable.

## Program 3-35 (with hand trace chart filled in)

```
// This program computes and displays the average of three numbers
// entered by the user. However, it contains a bug. Can you find it?
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, num3, avg;

   cout << "Enter the first number: ";
   cin >> num1;
   cout << "Enter the second number: ";
   cin >> num2;
   cout << "Enter the third number: ";
   cin >> num3;
   avg = num1 + num2 + num3 / 3;
   cout << "The average is " << avg << endl;
   return 0;
}
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| ? | ? | ? | ? |
| ? | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | 30 | ? |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

Do you see the error? By examining the statement on line 16 that computes the average, we find a mistake. The division operation takes place before the addition operations, so we must rewrite that statement as

```
avg = (num1 + num2 + num3) / 3;
```

Hand tracing is a simple process that focuses your attention on each statement in a program. Often this helps you locate errors that are not obvious.

## 3.12 Green Fields Landscaping Case Study—Part 1

### Problem Statement

One of the services provided by Green Fields Landscaping is the sale and delivery of mulch, which is measured and priced by the cubic yard. You have been asked to create a program that will determine the number of cubic yards of mulch the customer needs and the total price.

### Program Design

### Program Steps

The program must carry out the following general steps (this list of steps is sometimes called General Pseudocode):

- 1. Set the price for a cubic yard of mulch (currently 22.00).
- 2. Ask the user to input the number of square feet to be covered and the depth of the mulch to be spread over this area.
- 3. Calculate the number of cubic feet of mulch needed.
- 4. Calculate the number of cubic yards of mulch needed.
- 5. Calculate the total price for the mulch.
- 6. Display the results.

### Variables whose values will be input

```
double squareFeet       // square feet of land to be covered
int   depth             // how many inches deep the mulch is to be spread
```

### Variables whose values will be output

```
double cubicYards       // number of cubic yards of mulch needed
double totalPrice       // total price for all the cubic yards ordered
```

### Program Constants

```
double PRICE_PER_CUBIC_YD   // the price for 1 delivered cubic yard of mulch
```

### Additional Variables

```
double cubicFeet        // number of cubic feet of mulch needed
```

### Detailed Pseudocode (including actual variable names and needed calculations)

```
PRICE_PER_CUBIC_YD = 22.00
Input squareFeet        // with prompt
Input depth             // with prompt
cubicFeet = squareFeet * (depth / 12.0)
cubicYards = cubicFeet / 27
totalPrice = cubicYards * PRICE_PER_CUBIC_YD
Display cubicYards, PRICE_PER_CUBIC_YD, and totalPrice
```

### The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 3-36.

### Program 3-36

```
// This program is used by Green Fields Landscaping to compute the
// number of cubic yards of mulch a customer needs and its price.
#include <iostream>
#include <cmath>
using namespace std;

const double PRICE_PER_CUBIC_YD = 22.00;

int main()
{
   double squareFeet; // square feet of land to be covered
   int depth; // inches deep the mulch is to be spread
   double cubicFeet, // number of cubic feet of mulch needed
          cubicYards, // number of cubic yards of mulch needed
          totalPrice; // total price for all the cubic yards ordered

   // Get inputs
   cout << "Number of square feet to be covered with mulch: ";
   cin >> squareFeet;
   cout << "Number of inches deep: ";
   cin >> depth;

   // Perform calculations
   cubicFeet = squareFeet * (depth / 12.0);
   cubicYards = cubicFeet / 27;
   totalPrice = cubicYards * PRICE_PER_CUBIC_YD;

   // Display outputs
   cout << "\nNumber of cubic yards needed: " << cubicYards << endl;
   cout << fixed << showpoint << setprecision(2);
   cout << "Price per cubic yard: $" << setw(7)
        << PRICE_PER_CUBIC_YD << endl;
   cout << "Total price: " << "$" << setw(7)
        << totalPrice << endl << endl;

   return 0;
}
```

### Program Output with Example Input Shown in Bold

Number of square feet to be covered with mulch: 270[Enter]
Number of inches deep: 12[Enter]

Number of cubic yards needed: 10
Price per cubic yard: $ 22.00
Total price: $ 220.00

### Program Output with Different Example Input Shown in Bold

Number of square feet to be covered with mulch: 800[Enter]
Number of inches deep: 3[Enter]

Number of cubic yards needed: 7.40741
Price per cubic yard: $ 22.00
Total price: $ 162.96

## General Crates, Inc., Case Study

The following additional case study, which contains applications of material introduced in Chapter 3, can be found on the book's companion website.

This case study develops a program that accepts the dimensions on a crate to be built and outputs information on its volume, building cost, selling cost, and profit. The case study illustrates the major program development steps: initial problem statement, program design using hierarchy charts and pseudocode, development of the algorithm needed to create the outputs, source code for the final working program, and output created by running the program with several test cases.

## 3.13 Tying It All Together: Word Game

With the programming knowledge you have learned so far, you can start constructing simple games. Here is one that creates a program to play a word game. It will ask the player to enter the following:

- their name (name)
- the name of a city (city)
- a fun activity (activity)
- a type of animal (animal)
- a food or product you can buy (product)
- an adjective noun (petname)
- a number between 10 and 50 (age)
- a number between 0 and 15 (kids)

Then it will display a story using those words.

### Program 3-37

```
// This program uses strings to play a word game.
#include <iostream>
#include <string>

using namespace std;

int main()
{
    // Stored strings
    string s1 = "There once was a person named ",
        s2 = " who lived in ",
        s3 = " who loved ",
        s4 = ". At the age of ",
        s5 = ", ",
        s6 = " graduated \nfrom high school and went to work in a ",
        s7 = " factory.\n",
        s8 = " got married and had ",
        s9 = " children and a pet ",
        s10 = " named ",
        s11 = ". \nEvery weekend the family and ",
        s12 = " had fun ",
        s13 = " together.";

    // Values input by the user
    string name, city, activity, animal, product, petName;
    int age, kids;

    cout << "Enter the following information and I'll ";
    cout << "tell you a story.\n\n";
    cout << "Your name: ";
    getline(cin, name);

    cout << "The name of a city: ";
    getline(cin, city);

    cout << "A physical activity (e.g. jogging, playing baseball): ";
    getline(cin, activity);

    cout << "An animal: ";
    getline(cin, animal);

    cout << "A food or product you can buy: ";
    getline(cin, product);

    cout << "An adjective noun (e.g. blue car): ";
    getline(cin, petName);

    cout << "A number between 10 and 50: ";
    cin >> age;

    cout << "A number between 0 and 15: ";
    cin >> kids;

    cout << endl << s1 << name << s2 << city << s3 << activity;
    cout << s4 << age << s5 << name << s6 << product << s7;
    cout << name << s8 << kids << s9 << animal << s10 << petName;
    cout << s11 << petName << s12 << activity << s13 << endl;

    return 0;
}
```
