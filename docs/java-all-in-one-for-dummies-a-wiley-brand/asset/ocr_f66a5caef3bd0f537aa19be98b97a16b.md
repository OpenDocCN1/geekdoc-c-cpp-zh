# Witnessing an exception

Submitted for your approval is a tale of a hastily written Java program, quickly put together to illustrate certain Java programming details while ignoring others. Out of sight, out of mind, as they say. Said program played a guessing game with the user, accepting numeric input via a class called Scanner. Yet this same program ignored the very real possibility that the user may enter strange and unexpected data — data that could hardly be considered numeric, at least not in the conventional sense. The time: Now. The place: Here. This program is about to cross over into ... the Exception Zone.

The program I'm talking about here is, of course, the guessing-game program that appeared in several forms in recent chapters. (You can find the most recent version at the end of Book II, Chapter 7.) This program includes a validation routine that prevents the user from making a guess that isn't between 1 and 10. That validation routine, however, assumes that the user entered a valid integer number. If the user enters something other than an integer value, the nextInt method of the Scanner class fails badly.

Figure 8-1 shows an example of what it looks like if the user enters text (such as five) instead of a number. The first line after the user enters the incorrect data says the program has encountered an exception named InputMismatchException. In short, this exception means that the data entered by the user couldn't be matched with the type of data that the Scanner class expected. The nextInt method expected to find an integer, and instead, it found the word five.

![](bbox=[0.23, 0.58, 0.82, 0.82])

Figure 8-1: This program has slipped into the Exception Zone.