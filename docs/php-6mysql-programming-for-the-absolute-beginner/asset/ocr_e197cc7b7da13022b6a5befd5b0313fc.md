The long string of characters with newlines (which normally comes from a text area) is not a useful format here, so I converted the long string into an array called $word. The split() function works perfectly for this task. I split on the string "\n". This is the newline character, so it should convert each line of the text area into an element of the new $word array.

The next task was to analyze each word in the array with a foreach loop. When I tested this part of the program, it became clear that sometimes the trailing newline character was still there, so I used the rtrim() function to trim off any unnecessary trailing whitespace.

It is impossible to create the puzzle if the user enters a word larger than the height or width of the puzzle board, so I check for this situation by comparing the length of each word to the board's height and width. Note that if the word is too long, I simply set the value of the $itWorked variable to FALSE.

Earlier in this function, I initialized the value of $itWorked to TRUE. By the time the function is finished, $itWorked still contains the value TRUE if all the words were small enough to fit in the puzzle. If any of the words were too large, the value of $itWorked is FALSE and the program stops.

# Clearing the Board

Word Search uses a crude but effective technique to generate legal game boards (boards that contain all the words in the list). It creates random boards repeatedly until it finds one that is legal. While this may seem like a wasteful approach, it is much easier to program than many more sophisticated methods and produces remarkably good results for simple problems.

# IN THE REAL WORLD

Although this program does use a "brute force" approach to find a good solution, you see a number of ways the code is optimized to make a good solution more likely. One example of this is the way the program stops if one of the words is too long to fit in the puzzle. This prevents a long processing time while the program tries to fit a word in the puzzle when it cannot be done. A number of other places in the code do some work to steer the algorithm toward good solutions and away from pitfalls. Because of these efforts, you'll find that the program is actually pretty good at finding word search puzzles. There will be some puzzles the program will not be able to create (especially if there are a lot of large words on a small puzzle board), but the program is surprisingly good at building most puzzles.