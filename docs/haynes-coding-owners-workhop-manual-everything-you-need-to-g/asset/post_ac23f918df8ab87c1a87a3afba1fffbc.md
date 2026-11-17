
## Lists and dictionaries

Up until this point, there's one thing we haven't mentioned about tuples: their contents cannot be changed. You can't treat them like collections of variables, so code like this is simply not possible:

```
LISTING 55:
1 mytuple = (1, 2, 3)
2 mytuple[0] = 9000
```

Try to run this program, and Python will throw its arms in the air and tell you that the 'tuple' object does not support item assignment'. In programming terms, we say that a tuple is 'immutable', in that its state cannot be changed once it has been created. Now that you've discovered this, you may be wondering what the point of tuples is – after all, what's the point of a data structure if the data can't be changed?

Well, non-changing data like tuples can be processed extremely quickly by Python. But Python also has a very similar data structure called a list, which offers many of the same features as tuples but with the added ability to modify the data contained therein. In terms of appearance, the most notable difference is that lists are defined using square brackets, in contrast to the rounded ones of tuples:

```
LISTING 56:
1 mylist = [100, 350, 220, 2500, 7800, 9000]
2
3 print("Single element")
4 print(mylist[0]) Elements are counted from zero onwards
5
6 print("Whole list")
7 for x in mylist:
8     print(x)
9
10 print("Last 3 elements.")
11
12 for x in mylist[-3:]:
13     print(x)
```

Apart from the use of square brackets to define the list in line 1, most of the code here should now be familiar to you,
![](img/1ce1cfa4b66d7134704755403865ddaf_62_0.png)
based on the techniques we used with tuples. The '[-3]' in the 'for' loop on line 11 is a new trick: it's a slice of the final three items. If we didn't have the extra colon after it, Python would think we're referring to the third-to-last element, and not a slice, which makes no sense in a 'for' loop so it would just show an error. So the colon is essential here to make it clear we want to iterate over a slice.

### A list within a list

You might be wondering if it's possible to embed one list inside another list – and yes, Python allows this. These 'sublists' can be a bit tricky to work with, but they can also be very useful for managing complex types of data. To create a sublist (sometimes known as a 'nested list') we use square brackets inside square brackets, like so:

```
LISTING 57:
1 mylist = [ [1, 2, 3], ["Bob", "Bill"] ]
2
3 print(mylist[0][2])
4 print(mylist[1][0:1])
5
6 for x in mylist[0]:
7     print(x)
```

In line 1 you can see that we start a list with an opening square bracket, but then we follow that with another opening square bracket for a sublist. This sublist contains 1, 2 and 3 – and then we close it with a square bracket before opening another list that contains 'Bob' and 'Bill'.

Lines 3 and 4 demonstrate how to access individual elements of the sublists. In line 3, we tell Python: look inside sublist zero (i.e. the first sublist, as we count from zero as usual) and display element 2 (the third element, again counting from zero). This prints '3' on the screen. In line 4, we choose sublist number 1 (the second sublist) and choose element zero, which displays 'Bob'. Finally, on line 6 we use a 'for' list to display all items in sublist zero, so we get '1', '2' and '3'.

It's even possible to put sublists inside other sublists – but that's something for another day! Suffice to say, you may not use complicated data structures like these until you start writing advanced programs, but it's well worth being aware of them.

### Changing elements on the fly

What should you do if you need to change an element in a list? You can simply use an assignment to place a value in the element, such as 'mylist[3] = 20' to set element 3 of 'mylist' to be 20. But in a loop, it's a bit more complicated, because you may not necessarily know which element in a list the loop is processing at any given moment.

Let's say you want to use a 'for' loop to double all of the numbers in a list. You might be tempted to do something like this:

# LISTING 58:

```
mylist = [20, 60, 500, 1200, 9000]

for x in mylist:
    x = x * 2

print(mylist)
```

The problem here is, during each iteration of the 'for' loop on line 3, the value of the current element in 'mylist' is copied into the 'x' variable. So on the first iteration of the 'for' loop, where 'x' becomes 20, changing that 'x' to something else has no effect on the actual contents of the list. That 'x' is simply a standalone variable and takes on a new value with each iteration of the loop.

So we need to approach this in a different way. During the 'for' loop, we need to change the actual contents of the list element being processed, and not just the throwaway 'x' variable. To do this, we need to keep track of exactly which element in the list is being processed. Fortunately, Python has a rather neat 'enumerate' function that helps in exactly this kind of scenario:

# LISTING 59:

```
mylist = [20, 60, 500, 1200, 9000]
Variable that starts from zero and counts up by 1 each loop iteration
for counter, x in enumerate(mylist):
    print("Counter is: ", counter)
    print("x is: ", x)
    mylist[counter] = x * 2

print(mylist)
```

![](img/1ce1cfa4b66d7134704755403865ddaf_62_1.png)

On line 3 here, we create a new 'for' loop with a twist: we not only get the contents of the current 'mylist' element into 'x' with each iteration but we also use a variable we call 'counter', which keeps track of how far through the list we've gone.

Look at it this way: when the loop starts and 'enumerate' is run, 'counter' contains 0 (for element zero of 'mylist') and 'x' contains 20. On the next iteration of the loop, 'counter' contains 1 and 'x' contains 60. On the next, 'counter' contains 2 and 'x' contains 500. And so forth. So now we're getting our values into 'x' each iteration, but thanks to 'counter' we can also keep track of exactly where we are in the list.
Lines 4 and 5 aren't necessary for the loop to function; they just show you what's going on when you run the program. Line 6 does the doubling magic: it multiplies the current value of 'x' by 2, and places the result back into 'mylist' at the appropriate place.

![](img/1ce1cfa4b66d7134704755403865ddaf_63_0.png)

### Sorting, adding and removing elements

After you've done lots of manipulation of a list, you may want to sort the data into a sensible order, especially if you're going to generate a report from it or save it onto the disk (more on that later in the book). This is really easy to do: just use the name of the list and add '.sort()' after it, like so:

# LISTING 60:

```
mylist = [9000, 20, 500, 60, 1200]
# Sort the specified list numerically
mylist.sort()
for x in mylist:
    print(x)
```

This rearranges the numbers inside 'mylist' back into numerical order, as they were at the start of Listing 59. You can also use this special '.sort()' feature on string variables as well, but watch out! By default, Python gives priority to capital letters over lower-case letters. So if you have a list containing 'My', 'name', 'is' and 'Bill', and try to sort it using the same code as in Listing 60, Python will display them in this order: 'Bill My is name'.

Obviously 'is' should come before 'My' here, but as mentioned, capital letters get priority so Python puts them first. To remedy this, we need an extra bit of information in the '.sort()' code like so:

# LISTING 61:

```
mylist = ["My", "name", "is", "Bill"]
# Do a case-insensitive string sort
mylist.sort(key=str.lower)
for x in mylist:
    print(x)
```

The 'key=str.lower' addition in line 3 here tells Python to sort without regards to upper or lower-case – so the results are 'Bill is My name' as expected.

Adding elements to a list and removing them is nice and easy. To add something to the end, we simply use the list name followed by '.append()', with the item inside brackets, like so:

# LISTING 62:

```
mylist = [20, 60, 500, 1200, 9000]
# Add this element to end of the list
mylist.append(10)
print(mylist)
```

You can use this '.append()' feature to not only add extra standalone items to a list but also to add another list as well. Be careful, though: if you use '.append()' with a list inside the brackets, it will be included as a **sublist**. To simply extend the contents of one list with the contents of another, we use '.extend()', e.g. 'mylist.extend(motherlist)'. In this case, all items in 'motherlist' are added onto the end of 'mylist'.

In many scenarios, you won't just want to tack an item on to the end of a list, but rather place it in a certain position. For this we can use 'insert()', which has two parameters: the location in the list, and the element data to add. Here's how it works:

# LISTING 63:

```
mylist = [20, 60, 500, 1200, 9000]
# Position - insert before this element
mylist.insert(1, 10)
print(mylist)
```
