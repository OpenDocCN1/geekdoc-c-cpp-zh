# Conditionals

Set iteration is easy to add to a program recorded by demonstration. There is still a single path through the program. Conditionals are more difficult. A conditional means there is a fork in the program; some piece of the program may not be executed when the program runs. This means that when giving an example, the user may not include some necessary piece of the final program.

To solve this problem, some programming by demonstration systems require the user to give multiple complete examples. The user records different examples that cover all the alternate paths in the program, and specifies predicates that choose between the paths. I did not choose this method for SmallStar. Instead, the user records a single straight-line program, and then edits it to add if-then-style conditionals. Program steps that were not recorded in the initial example are added later as necessary by recording extra actions. This saves the effort of having to construct and record a complete example for the alternate program paths.

Consider a simple example. The user receives a filled-in mailing form ( Figure 9), which is to be printed for use in the mail room.

Normally, items are shipped by fourth-class mail. However, if an item weighs less than one pound, it is shipped by first-class mail. The user wants to write a program to automate this policy.

To do so, the user first writes a program that unconditionally changes “Fourth” to “First” in the Class field in the mailing form, and then prints the form. The user then selects the statements that should be executed conditionally. Figure 10 shows the program, with those statements selected.

Using the pop-up menu in the program window, the user wraps the statements in an if statement. The edited program is shown in Figure 11.

The user has not yet specified the predicate for the if statement. The user selects the predicate ( – fill this in– = – fill this in–), and opens its property sheet.