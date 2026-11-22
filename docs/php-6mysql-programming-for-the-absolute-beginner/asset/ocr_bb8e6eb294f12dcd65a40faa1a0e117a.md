fetch each row in a result set). Each row represents a row of the eventual HTML table, so I print the HTML code to start a new row inside the while loop.

Once you've gotten a row, it's stored as an associative array. You can manipulate this array using a standard foreach loop. I assigned each element to $col and $val variables. I actually don't need $col in this case, but it can be handy to have. Inside the foreach loop, I placed code to print the current field in a table cell.

# Returning to the AdventureGame Program

At the end of Chapter 9, you created a database for an adventure game. Now that you know how to connect a PHP program to a MySQL database, you're ready to begin writing the game itself.

# Connecting to the Adventure Database

Once I built the database, the first PHP program I wrote was the simplest possible connection to the database. I wanted to ensure I got all the data correct.

The output simple program is shown in Figure 10.3.

![](bbox=[0.28, 0.51, 0.89, 0.86])

FIGURE 10.3 Start with a quick view of the data to ensure your connections are working.