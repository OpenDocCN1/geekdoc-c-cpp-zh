# IN THE REAL WORLD

The underlying web protocol (HTTP) that web servers use does not keep connections open any longer than necessary. This behavior is referred to as being a stateless protocol. Imagine if your program were kept running as long as anybody anywhere on the web were looking at it. What if a person fired up your program and went to bed? Your web server would have to maintain a connection to that page all night. Also, remember that your program might be called by thousands of people all at the same time.

It can be very hard on your server to have all these concurrent connections open. Having stateless behavior improves your web server's performance, but that performance comes at a cost. Essentially, your programs have complete amnesia every time they run. You need a mechanism for determining the current state.

# Counting with Form Fields

You can store information a couple of ways, including files, XML, and databases. The second half of this book details these important ideas. The easiest approach to achieving data permanence is to hide the data in the user's page using a special trick called session variables. The first example shows how to use hidden form data. To illustrate, take a look at Figures 4.11 and 4.12.

![](bbox=[0.15, 0.62, 0.7, 0.95])

FIGURE 4.11 The program has two counters that read 1 when the program is run the first time.