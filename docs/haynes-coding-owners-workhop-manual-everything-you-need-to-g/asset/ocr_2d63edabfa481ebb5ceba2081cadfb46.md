At this point, you know how to write and run Python programs with various features: displaying text on the screen, getting input from the user, working with variables and performing mathematical operations. These are vitally important first steps on your programming journey, but now we come to a new phase: changing how a program works, based on the contents of variables.

This allows us to create much more flexible programs than the ones we've written so far, which have been merely sequences of instructions for the Python interpreter to follow. In this section you'll learn how to jump to different

parts of a program depending on various 'conditions', so that you can do more interesting things with user input. You'll also learn how to automatically repeat entire sets of instructions – making Python do all the grunt work for you!

# CHANGING THE FLOW

# The ifs and buts of Python

Life is full of ifs. If the weather is good, I'll go for a walk. If I have enough money, I'll buy a shiny new laptop. If I learn Python, I'll try to develop a career as a programmer. These are all 'conditions' – states of something or circumstances on which we then act. Indeed, we often bundle together multiple conditions in our daily lives: if the weather is good, I'll go for a walk; and on that walk, if I have enough money with me, I'll buy an ice cream.

It's exactly the same in programming: Python (and most other languages) make extensive use of 'if' instructions to decide what to do. Let's see this in action, in Listing 16:

# LISTING 16:

```
a = 1
if a == 2:
    print("a is 2")
print("Program ended")
```

This short program introduces a bunch of new concepts, so let's go through them. You already know what line 1 does: it creates a new variable called 'a' and places the number 1 inside it. Line 2 is blank (see the tip box for an explanation), and then on line 3 we meet Python's 'if' instruction for the first time.

Now, you can probably work out what's going on here: we check to see if the contents of the 'a' variable are equal to the number 2. But why do we have two equals signs?

> In Listing 16, you'll notice that line 2 is blank – so what's the purpose of that? It doesn't have any effect on the program but is merely blank to help break up the different sections of code. It's always a good idea to put blank lines around 'if' sections (and code loops as we'll see later) to keep things clear and distinguish them from other chunks of code.