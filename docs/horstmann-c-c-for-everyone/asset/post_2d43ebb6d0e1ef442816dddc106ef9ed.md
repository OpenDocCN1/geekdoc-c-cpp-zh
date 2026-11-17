
## Table 7 Formatting Output

| Output Statement | Output | Comment |
|---|---|---|
| `cout << 12.345678;` | `12.3457` | By default, a number is printed with 6 significant digits. |
| `cout << fixed << setprecision(2) << 12.3;` | `12.30` | Use the fixed and setprecision manipulators to control the number of digits after the decimal point. |
| `cout << ":" << setw(6) << 12;` | `: 12` | Four spaces are printed before the number, for a total width of 6 characters. |
| `cout << ":" << setw(2) << 123;` | `:123` | If the width not sufficient, it is ignored. |
| `cout << setw(6) << ":" << 12;` | `:12.3` | The width only refers to the next item. Here, the : is preceded by five spaces. |

![](img/a735f9b626e35f219906b2e4385b73b7_78_0.png)

- **15.** What is wrong with the following statement sequence?
  ```
  cout << "Please enter the unit price: ";
  double unit_price;
  cin >> unit_price;
  int quantity;
  cin >> quantity;
  ```

- **16.** What is problematic about the following statement sequence?
  ```
  cout << "Please enter the unit price: ";
  int unit_price;
  cin >> unit_price;
  ```

- **17.** What is the output of the following statement sequence?
  ```
  double bottles = 10;
  cout << "The total volume is " << 2 * bottles;
  ```

- **18.** How do you print the floating-point variable total_price in dollars and cents, like this: $1.22?

- **19.** Using the setw manipulator, improve the output statement
  ```
  cout << "Bottles: " << bottles << endl;
  cout << "Cans: " << cans << endl;
  ```
  so that the output looks like this:
  ```
  Bottles: 8
  Cans: 24
  ```
  The numbers to the right should line up. (You may assume that the numbers have at most 8 digits.)

**Practice It** Now you can try these exercises at the end of the chapter: R2.7, R2.8, P2.6, P2.7.

## 2.4 Problem Solving: First Do It By Hand

A very important step for developing an algorithm is to first carry out the computations by hand. If you can't compute a solution yourself, it's unlikely that you'll be able to write a program that automates the computation.

To illustrate the use of hand calculations, consider the following problem. A row of black and white tiles needs to be placed along a wall. For aesthetic reasons, the architect has specified that the first and last tile shall be black.

Your task is to compute the number of tiles needed and the gap at each end, given the space available and the width of each tile.

![](img/a735f9b626e35f219906b2e4385b73b7_79_0.png)

Pick concrete values for a typical situation to use in a hand calculation.

To make the problem more concrete, let's assume the following dimensions:

- - Total width: 100 inches
- - Tile width: 5 inches

The obvious solution would be to fill the space with 20 tiles, but that would not work—the last tile would be white.

Instead, look at the problem this way: The first tile must always be black, and then we add some number of white/black pairs:

![](img/a735f9b626e35f219906b2e4385b73b7_79_1.png)

The first takes up 5 inches, leaving 95 inches to be covered by pairs. Each pair is 10 inches wide. Therefore the number of pairs is 95 / 10 = 9.5. However, we need to discard the fractional part since we can't have fractions of tile pairs. Therefore, we will use 9 tile pairs or 18 tiles, together with the initial black tile.

Altogether, we require 19 tiles.

The tiles span 19 x 5 = 95 inches, leaving a total gap of 100 - 19 x 5 = 5 inches. The gap should be evenly distributed at both ends. At each end, the gap is (100 - 19 x 5) / 2 = 2.5 inches.

This computation gives us enough information to devise an algorithm with arbitrary values for the total width and tile width.

```
number of pairs = Integer part of (total width - tile width) / (2 x tile width)
number of tiles = 1 + 2 x number of pairs
gap at each end = (total width - number of tiles x tile width) / 2
```

As you can see, doing a hand calculation gives enough insight into the problem that it becomes easy to develop an algorithm.

- 20. Translate the pseudocode for computing the number of tiles and the gap width into C++.

- 21. Suppose the architect specifies a pattern with black, gray, and white tiles, like this:

![](img/a735f9b626e35f219906b2e4385b73b7_80_0.png)

Again, the first and last tile should be black. How do you need to modify the algorithm?

- 22. A robot needs to tile a floor with alternating black and white tiles. Develop an algorithm that yields the color (0 for black, 1 for white), given the row and column number. Start with the specific figures for the row and column, and then generalize.

![](img/a735f9b626e35f219906b2e4385b73b7_80_1.png)

![](img/a735f9b626e35f219906b2e4385b73b7_80_2.png)

- 23. For a particular car, repair and maintenance costs in year 1 are estimated at $100; in year 10, at $1,500. Assuming that the repair cost increases by the same amount every year, develop pseudocode to compute the repair cost in year 3 and then generalize to year n.

- 24. The shape of a bottle is approximated by two cylinders of radius $r_1$ and $r_2$ and heights $h_1$ and $h_2$, joined by a cone section of height $h_3$. Using the formulas for the volume of a cylinder, $V = \pi r^2 h$, and a cone section, $V = \pi \frac{(r_1^2 + r_1 r_2 + r_2^2)b}{3}$, develop pseudocode to compute the volume of the bottle. Using an actual bottle with known volume as a sample, make a hand calculation of your pseudocode.

**Practice It** Now you can try these exercises at the end of the chapter: R2.13, R2.15, R2.16.

## WORKED EXAMPLE 2.1 Computing Travel Time

In this Worked Example, we develop a hand calculation to compute the time that a robot requires to retrieve an item from rocky terrain.

![](img/a735f9b626e35f219906b2e4385b73b7_80_3.png)

![](img/a735f9b626e35f219906b2e4385b73b7_80_4.png)

## Carrying out Computations

![](img/a735f9b626e35f219906b2e4385b73b7_81_0.png)

Many programming problems require that you carry out arithmetic computations. This How To shows you how to turn a problem statement into pseudocode and, ultimately, a C++ program.

For example, suppose you are asked to write a program that simulates a vending machine. A customer selects an item for purchase and inserts a bill into the vending machine. The vending machine dispenses the purchased item and gives change. We will assume that all item prices are multiples of 25 cents, and the machine gives all change in dollar coins and quarters. Your task is to compute how many coins of each type to return.

### Step 1 Understand the problem: What are the inputs? What are the desired outputs?

- The denomination of the bill that the customer inserts
- The price of the purchased item
- There are two desired outputs:
  - The number of dollar coins that the machine returns
  - The number of quarters that the machine returns

### Step 2 Work out examples by hand.

Let's assume that a customer purchased an item that cost $2.25 and inserted a $5 bill. The customer is due $2.75, or two dollar coins and three quarters.

That is easy for you to see, but how can a C++ program come to the same conclusion? The computation is simpler if you work in pennies, not dollars. The amount due the customer is 275 pennies. Dividing by 100 yields 2, the number of dollars. Dividing the remainder (75) by 25 yields 3, the number of quarters.

### Step 3 Write pseudocode for computing the answers.

In the previous step, you worked out a specific instance of the problem. You now need to come up with a method that works in general.

Given an arbitrary item price and payment, how can you compute the coins due? First, compute the amount due in pennies:

```
amount due = 100 x bill value - item price in pennies
```

To get the dollars, divide by 100 and discard the remainder:

```
dollar coins = amount due / 100 (without remainder)
```

![](img/a735f9b626e35f219906b2e4385b73b7_81_1.png)

A vending machine takes bills and gives change in coins.
