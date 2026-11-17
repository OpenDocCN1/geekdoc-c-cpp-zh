```
C:\Users\mike\Desktop\codingmanual>python listing95.py
Enter an item ID: 1
Name: SNES
Price: 199
Games: Mario Zelda

C:\Users\mike\Desktop\codingmanual>python listing95.py
Enter an item ID: 123
Not found!

C:\Users\mike\Desktop\codingmanual>
Here's what happens when we run Listing 95 and search for an item, having converted the JSON data into a list of dictionaries.
```

## Tip

While JSON has become hugely popular in recent years, many apps and services are still using trusty old XML: the eXtensible Markup Language. XML lacks and works a lot like HTML, but it can be used to store many types of data in a structured and viewable format. One of the simplest ways to use XML in your Python programs is via the Untangle module, which is described at http://docs.python.org/guide/untangle/latest/scenarios/xml/. This converts XML into a Python data object, which you can then use to access the nodes and attributes.

Wow – that's quite an intricate program, but it teaches us a lot about searching and processing more complex structured data. The most important thing to consider here is that 'data.json' contains a single list, denoted by the square brackets, which in turn contains two dictionaries: one for the SNES, and one for the Mega Drive.

So after we get an ID from the user, we perform the searching magic on line 8. This is a new technique for us, but it's called 'list comprehension' and lets us generate one list out of another list. We know that our 'mydat'a' list loaded from the file contains two dictionaries – so line 8 generates a new list containing **only** the dictionary where their 'id' key value matches the number we got from the user.

But how does this work? Well, we want our list containing matching dictionary entries to be stored in 'result', so we put that at the start of the line. Then we open a list with square brackets, but instead of having a sequence of items as usual, we perform a 'for' loop inside the list! The 'for myitem in mydata' part goes through each item (each dictionary) in the data, storing the contents in 'myitem'. The 'if' part checks the 'id' key in 'mydata' each time, to see if it matches the 'id_to_find' number. If there's a match, we return 'myitem' back to 'result' – that's what the first 'myitem' in this line does.

These list comprehensions can be quite difficult to understand at first sight, but it helps to break them up into separate chunks: there's the 'myitem' at the start, which is the data returned back to 'result'. There's the 'for myitem in mydata' loop, and the 'if myitem...' comparison. So we have three things going on in a single line – all packed together.

Finally, we print the appropriate dictionary values based on their keys. Because 'result' is a list containing a single dictionary, we need to use 'result[0]' to refer to that dictionary inside the list. As always, the best way to really feel at home with the code is to play around with it – try changing data in the JSON file, adding new items, and searching for other values (such as price). With this knowledge, you can already start to build quite advanced data manipulation tools.

# CHALLENGE YOURSELF

+   1. What character sequence is used to refer to a newline character in Python?
+   2. What code do you use when opening a file to write to it in binary mode?
+   3. When reading binary bytes from a file, what command do you use to switch to a specific place in the file?
+   4. When two bytes are combined together into a word, what is the range of values they can contain?
+   5. If a user has entered a filename parameter when running our program, how do we access this in our code?