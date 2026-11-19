
For an extra challenge, make it so your program has a Graphical User Interface (GUI). It should load puzzles from a file and use a `Table` or a `GridPanel` to display the puzzle. Users should be able to select a solve option to have other spaces filled in.

- 3. For this project, you will write a program that recursively parses an arithmetic expression and returns the value of it. Examples would be `5*7` or `9*(54+7.5)/2`. Your parser should do proper order of operations (things in parentheses bind highest, `*` and `/` before `+` and `-`, and go from left to right for the same level of priority). The approach I want you to take for solving this problem is with a divide and conquer recursive algorithm that breaks the problem into pieces starting with the lowest priority operation. You will write a function `parse(exp:String):Double`. This function will return the value of the expression in the `String` exp. First it should find the lowest priority operator (it can not be in parentheses). If it finds one, it recurses twice with the substrings on either side of that operator (use the `substring` method of `String` or `take` and `drop`). If there is not an operator that is not in parentheses you can check if the `String` starts with `(` and pull the bounding parentheses off and recurse on what is left. If it does not start with `(` you know that part of the expression is just a number so use `toDouble` to get the value. The user will give you a formula, that does not include any spaces, at the command-line and you should simply print the value it evaluates to. So a potential invocation of your program might be as follows: `scala parser.scala 5*3+(70/5)`.

- 4. If you did project 7 (p.367), you can extend it in this project. If you go further into chapter 1 of “The Algorithmic Beauty of Plants”, you will find that you can use L-systems to model grasses and trees. We will not do the 3-D implementation, but you can add handling for `[` and `]` to allow branching structures. This is best done using recursive calls that start on a `[` and return on a `]`. Instead of passing in a `String`, pass in the `Iterator[Char]` that you get by calling the `iterator` method on a `String`. The advantage of the `Iterator[Char]` is that the elements are consumed when you call next so that when you return from a function call, the code will automatically be working on what remains after the `]`.

- 5. Determining if a particular recipe can be made with items from your pantry is not all that hard and does not require using recursion. Planning an entire meal for a large dinner party is another matter. To do this, the recipes need to be annotated with what type of dish they are: entrée, dessert, side, etc. When planning a meal, the user must be able to specify how many of each type of dish they wish to make for the meal. You can then use recursion to find the meals that can be made fitting those requirements with ingredients that are on hand. You should attach information on how much the user likes certain recipes so that only the top 5 or so meals are shown. If you want a bit of an extra challenge, consider handling the situation where there are not any meals that can be made with what is on hand and then you list top meals that need few additional ingredients.

- 6. If you have been doing the schedule building problems, you can now extend the functionality using recursion. Annotate each course with how it fits into your curriculum. Then you can specify not only how many hours you want to take, but also what requirements you want to fulfill. This is a problem that you could solve using `permutations` and `combinations`, but as the number of course options grows, those options become less efficient. Using recursion, you can cut the recursion short for any combination if you determine that it can not possibly work. For example, if you hit the proper number of hours before you are done with courses, you do not need to consider variations in the remaining courses, just check if you have satisfied the other requirements.

- 7. Having the ability to do recursion opens up a lot of possibilities for the motion of computer-controlled characters in games that have barriers. Moving straight to a location is fine if the playing space is open and empty, but when there are obstacles, like in a maze, it is important to have a way to navigate them. Recursion gives you a way to do this. For this project you can implement your choice of simple game with enemies that use recursion to find ways around obstacles. Note that you probably do not want the enemy to have the ability to follow the shortest path to the player unless the player has a significant speed advantage. Instead, you can throw in some randomness to take choices that are somewhat less than optimal.

- 8. If you have been doing the text-adventure/text-map project options, you can write some utility functions that can be used to help check out the map. Recursion can let you see things like if you can get from one room to another, how many steps it takes, how many paths there are, or even the paths themselves. You can implement these as new commands when you run the program. For example a "canReach" command could be given a room number/identifier to see if the specified room can be reached from the current room.

- 9. If you have been working on the music library, you can throw some recursion into that as well if you give a few hints. You would need to annotate songs with hints as to what are good options for songs to follow it. You can make the recursion only follow from one song to another when the user has recommended that it is worth doing. Those recommendations can be given a "strength" as well. The user should select a starting song and the program should find the playlist with the highest total strength for all the connections.

Note that this is a problem where you could run into problems if there are lots of songs with lots of connections. Doing this with a simple recursive algorithm could lead to extremely long runtimes. However, assuming that the user does not enter too many connections, recursion should work fine as long as you do not test song combos that have not been marked by the user. This is why you can not simply consider every ordering of songs.

Additional exercises and projects, along with data files, are available on the book's website.

## Part II

## Object-Orientation, Abstraction, and Data Structures

## Chapter 16

### Object-Orientation

- 16.1 Basics of Object-Orientation .................................... 394
- 16.1.1 Methods and Members ........................................ 394
- 16.1.1.1 Parameters as Members ................................... 395
- 16.1.1.2 Visibility .............................................. 396
- 16.1.2 this Keyword .............................................. 399
- 16.1.3 Encapsulation/Separating Interface from Implementation .... 399
- 16.1.4 Special Methods ........................................... 400
- 16.1.4.1 Operator Methods ........................................ 400
- 16.1.4.2 Unary Operators ......................................... 402
- 16.1.4.3 Property Assignment Methods ............................. 403
- 16.1.4.4 The apply Method ........................................ 404
- 16.1.4.5 The update Method ....................................... 405
- 16.1.4.6 Overloading Methods ..................................... 405
- 16.1.4.7 Vector Example .......................................... 406
- 16.1.5 object Declarations ....................................... 408
- 16.1.5.1 Applications ............................................ 408
- 16.1.5.2 Introduction to Companion Objects ....................... 409
- 16.1.6 Object Decomposition ...................................... 409
- 16.2 Revisiting the API .......................................... 409
- 16.3 Meaning of case classes ................................... 410
- 16.4 import Options .............................................. 410
- 16.5 End of Chapter Material ................................... 412
- 16.5.1 Summary of Concepts ....................................... 412
- 16.5.2 Exercises ................................................. 414
- 16.5.3 Projects .................................................. 415

From the beginning we have said that Scala is a completely object-oriented language. You have been using objects and calling methods on them since back in chapter 3 when we were taking our first steps in the language. Despite this, we have actually done very little with object-orientation. This has been intentional. So far we have been building up your logic skills and teaching you to break problems up into different functional units. Now that your problem-solving skills have reached a sufficient level, we will take the next step to have you doing full object-oriented decomposition of problems. Beginning with this chapter we will also start really revealing many of the details behind things that we have been using all along.
