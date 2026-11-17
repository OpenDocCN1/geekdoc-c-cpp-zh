As we progress through each section of this book, you're picking up the invaluable tools and techniques for creating, extending and maintaining Python programs. Variables, conditions, loops and functions are all essential elements of this, and the next thing to consider is data. Any program of any significance deals with data, whether it's a word processor (textual data), an image editor (pixel data) or a web browser (network data).

So far we've been working with simple data types in our code listings, namely numerical values (like integers and floating-point numbers) along with text strings. These are very handy, but Python has some more sophisticated

data structures that we can use. They allow us to work more efficiently with data, arrange it and sort it according to our needs – and we can also link pieces of data together like in a database.

# DEALING WITH DATA

# What are data structures?

Early on we talked about variables as storage spaces in memory where we can put data that changes often. When we use a variable to store a number, this is a very simple process – Python puts the number into an empty space in memory somewhere, and keeps track of its location using the variable's name. But what about text strings? These are slightly more complicated, because they are not just single items like numbers, but rather a series of smaller items: characters (letters, numbers and punctuation marks). Consider this example. You write a Python program that, at the start, creates a variable called 'x' that stores the number 100, and also a variable called 'mystring' that contains the word 'Hello'. How does Python organise this in memory? Well, it could look something like this:

This is a simplified illustration of what happens inside your computer's memory, but it helps us to understand. In this case, when we create the 'x' variable, Python finds a free space in memory to store the contents of 'x' – and there just so happens to be free space at position 7162 in memory. (Think of your computer's memory, or RAM, as a sequence of empty storage spaces, each having a number from 1 up to however much memory you have installed.) So from here onwards, whenever we need to use whatever's stored in the 'x' variable, Python looks at location 7162 in the computer's memory. If we change the contents of 'x' to a different number, Python puts that different number into 7162. But what happens when we store a string in a variable? As mentioned, strings are actually sequences of characters, and multiple characters won't fit into a single space of memory. So instead, Python puts the string into multiple spaces – in this case, starting at position 7163. Our string is a structure of data starting from a specific point.

![](bbox=[0.05, 0.75, 0.48, 0.92])

# Working with elements

So now we know: 'x' is stored at 7162, and 'mystring' starts at 7163 (but uses multiple memory spaces). With this in mind, we can actually access the individual characters in a string, or 'elements' as they're known, using square brackets like so: