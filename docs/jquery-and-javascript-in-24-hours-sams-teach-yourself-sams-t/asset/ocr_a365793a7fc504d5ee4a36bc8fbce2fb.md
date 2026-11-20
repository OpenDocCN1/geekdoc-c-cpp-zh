```
There are 3 robots left!
Deleting the one which is 2 years old
There are 2 robots left!
Deleting the one which is 3 years old
There are 1 robots left!
Deleting the one which is 4 years old
```

On lines 3-14, the simplified class Robot is declared. On line 10, howManyRobots is declared to be a static member variable of type int.

The declaration of howManyRobots does not define an integer; no storage space is set aside. Unlike the non-static member variables, no storage space is set aside for static members as a result of instantiating a Robot object, because the howManyRobots member variable is not in the object. Therefore, on line 16 the variable is defined and initialized.

It is a common mistake to forget to define the static member variables of classes. You don't need to do this for age on line 13 because it is a non-static member variable and is defined each time you make a Robot object, which is done here on line 24.

The constructor for Robot increments the static member variable on line 6. The destructor decrements it on line 7. Therefore, at any moment, howManyRobots has an accurate count of how many Robot objects were created but not yet destroyed.

The main function that begins on line 18 instantiates five Robot objects and puts them in an array. This calls five Robot constructors; thus howManyRobots is incremented from 0 to 5.

The program then loops through each of the five positions in the array and displays the value of howManyRobots before deleting the current Robot pointer. The output reflects that the starting value is 5 (after all, five are constructed), and that each time the loop is run, one fewer Robot remains.

Note that howManyRobots is public and is accessed directly by main(). It is preferable to make it private along with the other member variables and provide a public accessor, as long as you always will access the data through an instance of Robot. If you'd like to access this data directly without necessarily having a Robot object available, you have two options: Keep it public or provide a static member function.

# # Static Member Functions

Static member functions are like static member variables: They exist not in an object but in the scope of the class. Therefore, they can be called without having an object of that class, as illustrated in Listing 20.2.