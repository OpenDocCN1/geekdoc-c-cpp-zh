```
LISTING 46:

mystring = "Hello"
print(mystring[1])
```

Tip

You may find it daft and confusing that we count elements in strings (and other data structures) starting from zero. Why isn't the first element referred to with 1? There's a lot of history associated with this, and while some programming languages have broken the mould and count from 1 upwards, rather than zero, Python uses the 'traditional' system. Just like with the nuances of human languages, you just have to get used to it – it soon becomes second nature. For more background on this topic, see https://en.wikipedia.org/wiki/Zero-based_numbering.

Up until this program, we have been printing strings in their entirety. This time, however, we have used square brackets to tell Python: just print element 1 from the string. So try running this program, and you'll see that it outputs the letter... 'e'.

What? Surely the first character/element in the string is 'H', right? Well, not quite. In Python – as in many programming languages – elements in a data structure are counted from zero upwards. In the case of 'Hello', 'H' is element zero, 'e' is element 1, the first 'l' is element 2 and so forth. So to print 'H', you would have to use 'mystring[0]' instead.

So now we know that a string variable in Python is not just a single space in memory, but actually a sequence of

spaces – a data structure – all kept under the same variable name. Strings are rather simple structures, in that they're just linear sequences of characters, so let's move on to the more flexible data structures that Python offers.

# DEALING WITH DATA

# The magic of tuples

A tuple is a structure that lets us group multiple pieces of data together under a single name. To create a tuple, we surround the data with brackets, and separate each piece of data – each element – using commas, like so:

```
LISTING 47:

mytuple = (10, 9000)
print(mytuple[0])
print(mytuple[1])
```

```
LISTING 48:

mytuple = (10, 'awesome')
print(mytuple[0])
print(mytuple[1])
```

Keeping in mind that elements in data structures are counted from zero upwards, you can probably guess what this program prints on the screen: 10 and 9000. But what makes tuples especially useful is that you can mix different types of data in them, such as numbers and text strings:

You may be starting to see the practical uses of tuples here, but let's look at a concrete example. Let's say you're working on a program that uses the days of the week. You don't want to hard-wire these names into the program – i.e. Monday' every time the first day of the week comes up – because you may want to translate the program's interface into other languages.

One way to deal with this is to create string variables at the start of the program, so that 'day1' contains 'Monday', 'day2' contains 'Tuesday' and so forth. In this way, your program can use those variables whenever it needs to display days, and the code doesn't care if you later change 'Monday' to 'Lundi' or 'Montag' or anything else.