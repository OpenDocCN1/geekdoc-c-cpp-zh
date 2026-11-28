| Member Function | Description |
| :--- | :--- |
| `setItemNumber` | Accepts an `int` argument and copies it into the `itemNumber` member variable. |
| `setQuantity` | Accepts an `int` argument and copies it into the `quantity` member variable. |
| `setCost` | Accepts a `double` argument and copies it into the `cost` member variable. |
| `getItemNumber` | Returns the value in `itemNumber`. |
| `getQuantity` | Returns the value in `quantity`. |
| `getCost` | Returns the value in `cost`. |
| `getTotalCost` | Computes and returns the `totalCost`. |

Demonstrate the class by writing a simple program that uses it. This program should validate the user inputs to ensure that negative values are not accepted for item number, quantity, or cost.

# 8. Movie Data

Write a program that uses a structure named `MovieData` to store the following information about a movie:

+   - Title
+   - Director
+   - Year Released
+   - Running time (in minutes)

Include a constructor that allows all four of these member data values to be specified at the time a `MovieData` variable is created. The program should create two `MovieData` variables and pass each one in turn to a function that displays the information about the movie in a clearly formatted manner. Pass the `MovieData` variables to the display function by value.

# 9. Movie Profit

Modify the Movie Data program written for Programming Challenge 8 to include two more members that hold the movie's production costs and first-year revenues. The constructor should be modified so that all six member values can be specified when a `MovieData` variable is created. Modify the function that displays the movie data to display the title, director, release year, running time, and first year's profit or loss. Also, improve the program by having the `MovieData` variables passed to the display function as constant references.

# 10. Corporate Sales Data

Write a program that uses a structure named `CorpData` to store the following information on a company division:

+   - Division name (such as East, West, North, or South)
+   - First quarter sales
+   - Secod quarter sales
+   - Third quarter sales
+   - Fourth quarter sales