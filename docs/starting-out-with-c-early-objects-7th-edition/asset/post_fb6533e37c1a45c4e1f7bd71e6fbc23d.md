
- display an appropriate "sold out" message and return all input money.
- If the machine has the soda and enough money was entered, complete the sale by updating the quantity on hand and money collected information, calculating any change due to be returned to the patron, and displaying an appropriate "here is your beverage" message.

Input Validation: Only accept valid menu choices. Do not deliver a beverage if the money inserted is less than the price of the selected drink.

## 14. Bin Manager Class

Design and write an object-oriented program for managing inventory bins in a warehouse. To do this you will use two classes: InventoryBin and BinManager. The InventoryBin class holds information about a single bin. The BinManager class will own and manage an array of InventoryBin objects. Here is a skeleton of what the InventoryBin and BinManager class declarations should look like:

```
class ItemBin
{
private:
    string description;    // item name
    int qty;               // quantity of items

public:                    // in this bin

    ItemBin(string d = "Empty", int q = 0)  // 2-parameter constructor
    {
        description = d;
        qty = q;
    }              // with default values

    /* It will also have the following public member functions. They will
       be used by the BinManager class, not the client program. They
       include: */
    void setDescription(string d);
    void setQuantity(int q);
    void setQty(int q);
    int getQty();
};
```

```
class BinManager
{
private:
    ItemBin bin[30];       // Array of ItemBin objects
    int numBins;           // Number of bins currently in use

public:
    BinManager()           // Default constructor
    {
        numBins = 0;
    }

    BinManager(int size, string d[], int q[]) // 2-parameter constructor
    {
        /* Receives number of bins in use and parallel arrays of item names
           and quantities. Use this info to store values in the elements
           of the bin array. Remember, these elements are ItemBin objects.
        */
    }

    /* The class will also have the following public member functions: */
    string getDescription(int index);  // Returns name of one item
    int getQuantity(int index);        // Returns quantity of one item
    string displayAllBins();           // Returns string having one line for each item
    bool addItem(int binIndex, int q); // Adds q items to bin if the action was true and false
    bool removeItem(int binIndex, int q); // If it could not be done - see validation information
};
```

## Client Program

Once you have created these two classes, write a menu-driven client program that uses a BinManager object to manage its warehouse bins. It should initialize it to use 9 of the bins, holding the following data. The bin index where the item will be stored is also shown here.

| Bin Index | Item | Quantity |
|---|---|---|
| 1 | Regular pliers | 25 |
| 2 | N. nose pliers | 5 |
| 3 | Regular screw | 8 |
| 4 | P. head screw driver | 6 |
| 5 | Wrench-large | 7 |
| 6 | Wrench-small | 18 |
| 7 | Drill | 51 |
| 8 | Cordless drill | 16 |
| 9 | Hand saw | 12 |

Using the menu-driven object to help it, the module should be able to display the current bin data, prompt call functions to display a menu, get and validate the user's choice, and carry out the necessary activities to handle that choice. From looking at the public member functions that the BinManager class provides, it should be clear what options to include in the menu. When the user chooses the 'Quit' option, the program should display the 'Quit' message, then final bin information. All I/O should be done in the client class. The BinManager class only accepts information, keeps the array of ItemBin objects up to date, and returns information to the client program.

Input Validation in the client class: The entered menu choice must be valid.

Input Validation in the binManager class: Do not accept numbers less than 1 for the number of parts being added or removed from a bin. Do not allow the user to remove more items from a bin than it currently holds.

## Group Projects

## 15. Tic-Tac-Toe Game

Write a modular program that allows two players to play a game of tic-tac-toe. Use a two-dimensional char array with 3 rows and 3 columns as the game board. Each element of the array should be initialized with an asterisk (*). The program should display the initial board configuration and then start a loop that does the following:

- Allow player 1 to select a location on the board for an X by entering a row and column number. Then redisplay the board with an X replacing the * in the chosen location.
- If there is no winner yet and the board is not yet full, allow player 2 to select a location on the board for an O by entering a row and column number. Then redisplay the board with an O replacing the * in the chosen location.
- The loop should continue until a player has won or a tie has occurred, then display a message indicating who won, or reporting that a tie occurred.
- Player 1 wins when there are three Xs in a row, column, or a diagonal on the game board.
- Player 2 wins when there are three Os in a row, column, or a diagonal on the game board.
- A tie occurs when all of the locations on the board are full, but there is no winner.

Input Validation: Only allow legal moves to be entered. The row must be 1, 2, or 3. The column must be 1, 2, or 3. The (row, column) position entered must currently be empty (i.e., still have an asterisk in it).

## 16. Theater Ticket Sales

Create a TicketManager class and a program that uses it to sell tickets for a single performance theater production. This project is intended to be designed and written by a team of 3-4 students.

### Here are some suggestions:

- One student might design and write the class program that uses the class. The TicketManager class and all of its functions can be designed and written by other team members.
- The program requirements should be analyzed and each student given about the same work load.
- The class design and the names, parameters and return types of each function should be decided in advance.
- The project can be implemented either as a multi-file program, or all the functions can be cut and pasted into a single file.

### Here are the specifications:

- The theater's auditorium has 15 rows, with 30 seats in each row. To represent the seats, the TicketManager class should have a two-dimensional array of seats. Each of these structures should have data members to keep track of the seat's price and whether or not it is available or already sold.
- The seat prices should be read in from the SeatPrice.dat file. This file contains 15 lines of data representing the seat prices for each row. All seats in a given row are the same price, but different rows have different prices. The seat availability information should be read in from the SeatAvailability.dat file.

This file contains 450 characters (15 rows with 30 characters each row) which indicate whether each seat ('+') and which are available ('-'). Initially all seats are available. However, once the program runs and the file is updated, some of the seats will have been sold. The obvious function to read in the data from these files and set up the array is the constructor that runs when a TicketManager object is created at the beginning of the program.

- The client program should be a menu-driven program that provides the user with a menu of user interface options, accepts and validates user input, and performs the requested class functions to carry out desired tasks. The menu should include options to display the seating chart, to request tickets, to print a theater sales report, and to exit the program.
- When the user selects the display seats option, the program should display a menu called that displays a chart, similar to the one shown on the following page. It should indicate which seats are already sold (*) and which are still available for purchase (#).

```
Seats
Row 1 ***************
Row 2 ***************
Row 3 ***************
Row 4 ***************
Row 5 ***************
Row 6 ***************
Row 7 ***************
Row 8 ***************
Row 9 ***************
Row 10 ***************
Row 11 ***************
Row 12 ***************
Row 13 ***************
Row 14 ***************
Row 15 ***************
Row 16 ***************
Row 17 ***************
Row 18 ***************
Row 19 ***************
Row 20 ***************
Row 21 ***************
Row 22 ***************
Row 23 ***************
Row 24 ***************
Row 25 ***************
```

- When the user selects the request tickets menu option, the program should prompt for the number of seats the patron wants, the desired row number, and the desired starting seat number. A TicketManager ticket request function should then be called and passed the information so that it can handle the request. If any of the requested seats do not exist, or are not available, an appropriate message should be displayed. If
