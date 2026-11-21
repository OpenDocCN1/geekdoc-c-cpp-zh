
between two players, one of which is the computer. Reveal one card for the computer and one card for the player at a time. Award two points for the player whose card has the higher value. (For this game, the king is the highest card, followed by the queen and jack, then the numbers 10 down to 2, and finally the ace.) If the computer and player expose cards with equal values in the same turn, award one point to each. At the end of the game, all 52 cards should have been played only once, and the sum of the player's and computer's score will be 52.

To pause the play between each dealt hand, use a call to ReadLine().

Use an array of 52 integers to store unique values for each card. Write a method named FillDeck() that places 52 unique values into this array. Write another method named SelectCard() that you call twice on each deal to select a unique card for each player, with no repetition of cards in 26 deals.

The left side of Figure 8-22 shows the start of a typical program execution.

Save the program as WarCardGame.cs. (Caution: This is a difficult exercise!)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_375_0.png)

Figure 8-22 Start of typical execution of console-based and GUI WarCardGame programs

- b. Create a GUI version of the War card game described in Exercise 11a. Let the user click a button to deal the cards, then make that button invisible and expose a Play button. Each time the user clicks Play, a pair of cards is revealed. To keep the Frame size reasonable, you might want to erase the output label's contents every four hands or so. The right side of Figure 8-22 shows a typical game in progress.

## Debugging Exercises

Each of the following files in the Chapter 08 folder of your downloadable student files has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with Fixed. For example, DebugEight1.cs will become FixedDebugEight1.cs.

- a. DebugEight1.cs
- b. DebugEight2.cs
- c. DebugEight3.cs
- d. DebugEight4.cs

## Up For Discussion

- 1. One of the advantages to writing a program that is subdivided into methods is that such a structure allows different programmers to write separate methods, thus dividing the work. Would you prefer to write a large program by yourself, or to work on a team in which each programmer produces one or more modules? Why?
- 2. Suppose you could use only one type of parameter: value, ref, or out. Which would you choose? Why?
- 3. Suppose your organization asks you to develop a code of ethics for the Information Technology Department. What would you include?

## Using Classes and Objects

- In this chapter you will:
  - Learn about class concepts
  - Create classes from which objects can be instantiated
  - Create objects
  - Create properties, including auto-implemented properties
  - Learn more about using public and private access modifiers
  - Learn about the this reference
  - Write constructors and use them
  - Use object initializers
  - Overload operators
  - Declare an array of objects and use the Sort() and BinarySearch() methods with them
  - Write destructors
  - Understand GUI application objects

Much of your understanding of the world comes from your ability to categorize objects and events into classes. As a young child, you learned the concept of “animal” long before you knew the word. Your first encounter with an animal might have been with the family dog, a neighbor’s cat, or a goat at a petting zoo. As you developed speech, you might have used the same term for all of these creatures, gleefully shouting “Doggie!” as your parents pointed out cows, horses, and sheep in picture books or along the roadside on drives in the country. As you grew more sophisticated, you learned to distinguish dogs from cows; still later, you learned to distinguish breeds. Your understanding of the class “animal” helps you see the similarities between dogs and cows, and your understanding of the class “dog” helps you see the similarities between a Great Dane and a Chihuahua. Understanding classes gives you a framework for categorizing new experiences. You might not know the term “okapi,” but when you learn it is an animal, you begin to develop a concept of what an okapi might be like.

Classes are also the basic building blocks of object-oriented programming. You already understand that differences exist among the Double, Int32, and Float classes, yet you also know items that are members of these classes possess similarities—they are all data types, you can perform arithmetic with all of them, they all can be converted to strings, and so on. Understanding classes enables you to see similarities in objects and increases your understanding of the programming process. In this chapter, you will discover how C# handles classes, learn to create your own classes, and learn to construct objects that are members of those classes.

## Understanding Class Concepts

When you write programs in C#, you create two distinct types of classes:

- Classes that are only application programs with a Main() method. These classes can contain other methods that the Main() method calls.
- Classes from which you instantiate objects. These classes can contain a Main() method, but it is not required.

When you think in an object-oriented manner, everything is an object, and every object is an instance or example of a class. You can think of any inanimate physical item as an object—your desk, your computer, and your house are all called “objects” in everyday conversation. You can think of living things as objects, too—your houseplant, your pet fish, and your sister are objects. Events also are objects—for example, the stock purchase you made, the mortgage closing you attended, or a graduation party in your honor.

Every object is an instance of a more general class. Your desk is a specific instance of the class that includes all desks, and your pet fish is an instance of the class that contains all fish. An object is an instantiation of a class; it is one tangible example of a class.

In part, the concept of a class is useful because it provides you with knowledge about objects. Objects receive their attributes from classes, so, for example, if you invite me to a graduation party, I automatically know many things about the object. I assume there will be a starting time, a number of guests, and some refreshments. I understand your party because of my previous knowledge of the Party class. I do not necessarily know the number of guests or the date or time of this particular party, but I understand that because all parties have a date and time, then this one must as well. Similarly, even though every stock purchase is unique, each must have a dollar amount and a number of shares. All objects have predictable attributes because they are instances of certain classes.

The data components of a class that differ for each object are stored in instance variables. Also, object attributes often are called fields to help distinguish them from other variables you might use. The set of contents of an object's instance variables also are known as its state. For example, the current state of a particular party is 8 p.m. and Friday; the state of a particular stock purchase is $10 and five shares.

In addition to their attributes, objects have methods associated with them, and every object that is an instance of the same class possesses the same methods. Methods associated with objects are instance methods. For example, two Party objects might possess the identifiers myGraduationParty and yourAnniversaryParty that both have access to an IssueInvitations() method. The method might operate in the same way for both Party objects, but use data appropriate to the specific object. When you program in C#, you frequently create classes from which objects will be instantiated (or other programmers create them for you). You also write applications to use the objects, along with their data and methods. Often, you will write programs that use classes created by others, as you have used the Console class; similarly, you might create a class that other programmers will use to instantiate objects within their own programs. A program or class that instantiates objects of another class is a class client or class user.
