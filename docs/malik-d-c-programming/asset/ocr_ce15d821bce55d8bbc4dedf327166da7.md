Use an array, menuList, of the struct menuItemType, as defined in Programming Exercise 3. Your program must contain at least the following functions:

+   Function getData: This function loads the data into the array menuList.

+   Function showMenu: This function shows the different items offered by the restaurant and tells the user how to select the items.

+   Function printCheck: This function calculates and prints the check. (Note that the billing amount should include a 5% tax.) A sample output is:

```
Welcome to Johnny's Restaurant
Bacon and Egg   $2.45
Muffin          $0.99
Coffee          $0.50
Tax             $0.20
Amount Due      $4.14
```

Format your output with two decimal places. The name of each item in the output must be left justified. You may assume that the user selects only one item of a particular type.

+   5. Redo Exercise 4 so that the customer can select multiple items of a particular type. A sample output in this case is:

```
Welcome to Johnny's Restaurant
1 Bacon and Egg   $2.45
2 Muffin          $1.98
1 Coffee          $0.50
Tax               $0.25
Amount Due        $5.18
```

+   6. Write a program whose main function is merely a collection of variable declarations and function calls. This program reads a text and outputs the letters, together with their counts, as explained below in the function printResult. (There can be no global variables! All information must be passed in and out of the functions. Use a structure to store the information.) Your program must consist of at least the following functions:

+   Function openFile: Opens the input and output files. You must pass the function streams as parameters (by reference, of course). If the file does not exist, the program should print an appropriate message and exit. The program must ask the user for the names of the input and output files.

+   Function count: Counts every occurrence of capital letters A-Z and small letters a-z in the text file opened in the function openFile. This information must go into an array of structures. The array must be passed as a parameter, and the file identifier must also be passed as a parameter.