
this step simpler if they write out member function calls that are applied to a sample object, like this:

```
Menu main_menu;
main_menu.add_option("Open new account");
// Add more options
int input = main_menu.get_input();
```

Now we have a specific list of member functions.

- void add_option(string option);
- int get_input() const;

What about displaying the menu? There is no sense in displaying the menu without also asking the user for input. However, get_input may need to display the menu more than once if the user provides a bad input. Thus, display is a good candidate for a private member function.

To complete the public interface, you need to specify the constructors. Ask yourself what information you need in order to construct an object of your class. Sometimes you will want two constructors: one that sets all data members to a default and one that sets them to user-supplied values.

In the case of the menu example, we can get by with a single constructor that creates an empty menu.

Here is the public interface:

```
class Menu
{
public:
    Menu();
    void add_option(string option);
    int get_input() const;
private:
    ...
};
```

## Step 3 Document the public interface.

Supply a documentation comment for the class, then comment each member function.

```
/**
 * A menu that is displayed on a console.
 */
class Menu
{
public:
    /**
     * Constructs a menu with no options.
     */
    Menu();
    /**
     * Adds an option to the end of this menu.
     * @param option the option to add
     */
    void add_option(string option);
    /**
     * Displays the menu, with options numbered starting with 1,
     * and prompts the user for input. Repeats until a valid input
     * is supplied.
     * @return the number that the user supplied
     */
    int get_input() const;
private:
    ...;
};
```

## Step 4 Determine data members.

Ask yourself what information an object needs to store to do its job. Remember, the member functions can be called in any order! The object needs to have enough internal memory to be able to process every member function using just its data members and the member function arguments. Go through each member function, perhaps starting with a simple one or an interesting one, and ask yourself what you need to carry out the member function's task. Make data members to store the information that the member function needs.

In the menu example, we clearly need to store the menu options so that the menu can be displayed. How should we store them? As a vector of strings? As one long string? Both approaches can be made to work. We will use a vector here. Exercise P9.7 asks you to implement the other approach.

```
class Menu
{
 ...
 private:
 ...
 vector<string> options;
};
```

When checking for user input, we need to know the number of menu items. Because we store them in a vector, the number of menu items is simply obtained as the size of the vector. If you stored the menu items in one long string, you might want to keep another data member that stores the menu item count.

## Step 5 Implement constructors and member functions.

Implement the constructors and member functions in your class, one at a time, starting with the easiest ones. For example, here is the implementation of the add_option member function:

```
void Menu::add_option(string option)
{
    options.push_back(option);
}
```

Here is the get_input member function. This member function is a bit more sophisticated. It loops until a valid input has been obtained, and it calls the private display member function to display the menu.

```
int Menu::get_input() const
{
    int input;
    do
    {
        display();
        cin >> input;
    }
    while (input < 1 || input > options.size());
    return input;
}
```

Finally, here is the display member function:

```
void Menu::display() const
{
    for (int i = 0; i < options.size(); i++)
        cout << i + 1 << ") " << options[i] << endl;
}
```

The Menu constructor is a bit odd. We need to construct a menu with no options. A vector is a class, and it has a default constructor. That constructor does exactly what we want, namely to construct an empty vector. Nothing else needs to be done:

```
Menu::Menu()
{
}
```

If you find that you have trouble with the implementation of some of your member functions, you may need to rethink your choice of data members. It is common for a beginner to start out with a set of data members that cannot accurately describe the state of an object. Don't hesitate to go back and rethink your implementation strategy.

Once you have completed the implementation, compile your class and fix any compiler errors. (See ch09/menu.cpp in your book's companion code for the completed class.)

## Step 6 Test your class.

Write a short tester program and execute it. The tester program should carry out the member function calls that you found in Step 2.

```
int main()
{
   Menu main_menu;
   main_menu.add_option("Open new account");
   main_menu.add_option("Log into existing account");
   main_menu.add_option("Help");
   main_menu.add_option("Quit");
   int input = main_menu.get_input();
   cout << "Input: " << input << endl;
   return 0;
}
```

## Program Run

- 1) Open new account
- 2) Log into existing account
- 3) Help
- 4) Quit
- 5
- 1) Open new account
- 2) Log into existing account
- 3) Help
- 4) Quit
- 3
- Input: 3

## Random Fact 9.1 Electronic Voting Machines

![](img/a735f9b626e35f219906b2e4385b73b7_439_0.png)

In the 2000 presidential elections in the United States, votes were tallied by a variety of machines. Some machines processed cardboard ballots into which voters punched holes to indicate their choices (see photo below). When voters were not careful, remains of paper—the now infamous “chads”—were partially stuck in the punch cards, causing votes to be miscounted. A machine recount was possible, but it cannot be carried out everywhere due to time constraints and procedural wrangling. The election was very close, and there remain doubts in the minds of many people whether the election outcome would have been different if the voting machines had accurately counted the intent of the voters. Subsequently, voting machine manufacturers argued that electronic voting machines would avoid the problems caused by punch cards or optically scanned forms. In an electronic voting machine, voters indicate their preferences by pressing buttons or touching icons on a computer screen. Typically, each voter is presented with a summary screen for review before casting the ballot. The process is very similar to using an automatic bank teller machine. It seems plausible that these machines are more likely than a vote is counted in the same way that the voter intends. However, there has been significant controversy surrounding some types of electronic voting machines. If a machine simply records the votes and prints out the totals after the election has been completed, then how do you know that the machine worked correctly? Inside the machine is a computer that executes a program, and, as you may know from your own experience, computer programs often contain errors.

reported tallies that were impossible. When a machine reports far more or far fewer votes than voters, then it is clear that it malfunctioned. Unfortunately, it is then impossible to find out the actual votes. Over time, one would expect these bugs to be fixed in the software. More insidiously, if the results are plausible, nobody may ever investigate.

![](img/a735f9b626e35f219906b2e4385b73b7_439_1.png)

Punch Card Ballot

## WORKED EXAMPLE 9.1 Implementing a Bank Account Class

This Worked Example shows how to develop a class that simulates a bank account.

![](img/a735f9b626e35f219906b2e4385b73b7_440_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_440_1.png)

Touch Screen Voting Machine

Many computer scientists have spoken out on this issue and confirmed that it is impossible, with today's technology, to tell that software is executing on some random machine with. Many of them recommend that electronic voting machines should employ a voter verifiable audit trail. (A good source of information is http://verifiedvoting.org.) Typically, a voter verifiable machine prints out a ballot. Each voter has a chance to review the printout, and then deposits it in an old-fashioned ballot box. If there is a problem with the electronic equipment, the printouts can be scanned or counted by hand.

As this strongly written book is somewhat restricted both by careers of electronic voting manufacturers and by their customers, the cities and counties that run elections. Manufacturers are reluctant to increase the cost of the machines because they may not be able to pass the cost increase on to their customers, who tend to have tight budgets. Election officials fear problems with malfunctioning printers, and some of them have publicly stated that they actually prefer recounts that eliminate both. Use an automatic bank teller machine to get cash from your bank account. Do you review the paper record that the machine issues? Do you check your bank statement? Even if you don't, do you put your faith in other people who double-check their balances, so that the bank won't get away with widespread cheating?
At any rate, is the integrity of banking more important or less important than that of voting machines? Isn't every voting process have some room for error and fraud anyway? Is the added cost for equipment, paper, and staff time reasonable to combat a potentially slight risk of malfunction and fraud? Computer scientists cannot answer these questions—an informed society must make these tradeoffs, but, like all professionals, they have an obligation to society about the capabilities and limitations of computing equipment.

What do you think? You probably use an automatic bank teller machine
