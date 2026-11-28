
## STEP 5

Close the command prompt or Terminal and relaunch the IDLE Shell. When you now enter: import pygame, the module will be imported into the code without any problems. You'll find that most code downloaded or copied from the internet will contain a module, mainstream of unique, these are usually the source of errors in execution due to them being missing.

```
import pygame
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_0.png)

## STEP 8

Multiple modules can be imported within your code. To extend our example, use:

```
import random
import math
for i in range(5):
    print(random.randint(1, 25))
print(math.pi)
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_1.png)

## STEP 6

The modules contain the extra code needed to achieve a certain result within your own code, as we've previously experimented with. For example:

```
import random
```

Brings in the code from the random number generator module. You can then use this module to create something like:

```
for i in range(10):
    print(random.randint(1, 25))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_2.png)

## STEP 9

The result is a string of random numbers followed by the value of Pi as pulled from the math module using the print(math.pi) function. You can also pull in certain functions from a module by using the from import commands, such as:

```
from random import randint
for i in range(5):
    print(randint(1, 25))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_3.png)

## STEP 7

This code, when saved and executed, will display ten random numbers from 1 to 25. You can play around range to display more or less, and from a greater or lesser range. For example:

```
import random
for i in range(25):
    print(random.randint(1, 100))
```

![](img/140ffc487d82ceeb0aea36a604da7885_42_4.png)

## STEP 10

This helps create a more streamlined approach to programming. You can also import *, which will import everything defined within the named module. However, it's often regarded as a waste of resources but it works nonetheless. Finally, modules can be imported as aliases:

```
import math as m
print(m.pi)
```

Of course, adding comments helps to tell others what's going on.

![](img/140ffc487d82ceeb0aea36a604da7885_42_5.png)

## Working with Data

![](img/140ffc487d82ceeb0aea36a604da7885_43_0.png)

![](img/140ffc487d82ceeb0aea36a604da7885_44_0.png)

Data is everything. With it you can display, control, add, remove, create and manipulate Python to your every demand. Over coming pages we look at how you can create lists, tuples, dictionaries and multi-dimensional lists; and see how to use them to forge exciting and useful programs.

Then, you can learn how to use date and time functions, write to files in your system and even create graphical user interfaces that take your coding skills to new levels and into new project ideas.

- 46 Lists
- 48 Tuples
- 50 Dictionaries
- 52 Splitting and Joining Strings
- 54 Formatting Strings
- 56 Date and Time
- 58 Opening Files
- 60 Writing to Files
- 62 Exceptions
- 64 Python Graphics

## Lists

Lists are one of the most common types of data structures you will come across in Python. A list is simply a collection of items, or data if you prefer, that can be accessed as a whole, or individually as wanted.

### WORKING WITH LISTS

Lists are extremely handy in Python. A list can be strings, integers and also variables. You can even include functions in lists, and lists within lists.

#### STEP 1

A list is a sequence of data values called items. You use square brackets. Lists are followed by an equals sign, then square brackets and the items separated by commas; note that strings use quotes:

```
numbers = [1, 4, 7, 21, 98, 156]
```

```
mythical_creatures = ["Unicorn", "Bairog", "Vampire", "Dragon", "Minotaur"]
```

![](img/140ffc487d82ceeb0aea36a604da7885_45_0.png)

#### STEP 3

You can also access, or index, the last item in a list by using the minus sign before the item number [-1], or the second to last item with [-2] and so on. Trying to reference an item that isn't in the list, such as [10] will return an error.

```
numbers[-1]
```

```
mythical_creatures[-4]
```

![](img/140ffc487d82ceeb0aea36a604da7885_45_1.png)

#### STEP 2

Once you've defined your list you can call each item, starting with the first item entry as 0, followed by 1, 2, 3 and so on. Lists by referring to its name, followed by a number. For example:

numbers

To call up the entire contents of the list.

```
numbers[3]
```

To call the third from zero item in the list (21 in this case).

![](img/140ffc487d82ceeb0aea36a604da7885_45_2.png)

#### STEP 4

Slicing is similar to indexing but you can retrieve a range by separating item numbers with a colon.

```
numbers[1:3]
```

Will output the 4 and 7, being item numbers 1 and 2. Note that the returned values don't include the second index position; numbers[1:3] returns 4 and 7, not 4, 7 and 21.

![](img/140ffc487d82ceeb0aea36a604da7885_45_3.png)

#### STEP 5

You can update items within an existing list, remove items, join two lists and even join lists together. For example, to join two lists you can use:

`everything = numbers + mythical_creatures`

Then view the combined list with:

`everything`

![](img/140ffc487d82ceeb0aea36a604da7885_46_0.png)

#### STEP 8

You can view what can be done with lists by entering dir(list) into the Shell. The output is the available functions, for example, insert and pop are used to add and remove items at certain positions. To insert the number 62 at item index 4:

`numbers.insert(4, 62)`

To remove it:

`numbers.pop(4)`

![](img/140ffc487d82ceeb0aea36a604da7885_46_1.png)

#### STEP 6

Items can be added to a list by entering:

`numbers=numbers+[201]`

Or for strings:

`mythical_creatures=mythical_creatures+["Griffin"]`

Or by using the append function:

`mythical_creatures.append("Nessie")`
`numbers.append(278)`

![](img/140ffc487d82ceeb0aea36a604da7885_46_2.png)

#### STEP 9

You also use the list function to break a string down into its components. For example:

`list("David")`

Breaks the name David into 'D', 'a', 'v', 'i', 'd'. This can then be passed to a new list:

```
name_list=["David Hayward"]
name_list
age=[44]
user = name_list + age
user
```

![](img/140ffc487d82ceeb0aea36a604da7885_46_3.png)

#### STEP 7

Removal of items can be done in two ways. The first is by item number:

`del numbers[7]`

Alternatively, by item name:

`mythical_creatures.remove("Nessie")`

![](img/140ffc487d82ceeb0aea36a604da7885_46_4.png)

#### STEP 10

Based on that, you can create a program to store someone's name and age as a list:

```
name=input("What's your name: ")
lname=list(name)
age=int(input("How old are you: "))
lage=[age]
user = lname + lage
```

The combined name and age list is called user, which can be called by entering user into the Shell. Experiment and see what you can do.

![](img/140ffc487d82ceeb0aea36a604da7885_46_5.png)

## Tuples

Tuples are very much identical to lists. However, where lists can be updated, deleted or changed in some way, a tuple remains a constant. This is called immutable and they're perfect for storing fixed data items.

### THE IMMUTABLE TUPLE

Reasons for having tuples vary depending on what the program is intended to do. Normally, a tuple is reserved for something special but they're also used for example, in an adventure game, where non-playing character names are stored.

#### STEP 1

A tuple is created the same way as a list but in this instance you use curved brackets instead of square brackets. For example:

```
months=("January", "February", "March", "April", "May", "June")
months
```

![](img/140ffc487d82ceeb0aea36a604da7885_47_0.png)

#### STEP 3

You can create grouped tuples into lists that contain multiple sets of data. For instance, here is a list of tuples containing Non-Playable Characters (NPC) with character names: NPC=[("Conan", 100), ("Belit", 80), ("Valeria", 95)]

![](img/140ffc487d82ceeb0aea36a604da7885_47_1.png)

#### STEP 2

Just as with lists, the items within a named tuple can be indexed according to their position in the data range, i.e.:

```
months[0]
months[5]
```

However, any attempt at deleting or adding to the tuple will result in an error in the Shell.

![](img/140ffc487d82ceeb0aea36a604da7885_47_2.png)

#### STEP 4

Each of these data items can be accessed as a whole by entering NPC into the Shell; or they can be indexed according to their position NPC[0]. You can also index the individual tuples within the NPC list:

```
NPC[0][1]
```

Will display 100.

![](img/140ffc487d82ceeb0aea36a604da7885_47_3.png)
