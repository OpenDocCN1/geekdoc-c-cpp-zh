# SAVE TIME WITH FUNCTIONS

# Variable scope

Earlier on we talked about the importance of modularity, where pieces of code (such as functions) are isolated from one another, can be moved around and changed without affecting the rest of the program, and can be copied into other programs as we just mentioned. But to really make a function modular, it needs to be sure that it doesn't accidentally overwrite data elsewhere.

Look back at Listing 36 for a moment: we use different variables in the 'add_number' function and the main code for clarity. What happens if we try to re-use variables? Have a guess at what happens when you run Listing 37:

```
Listing 37:

def update_x():
    Local 'x' variable
    x = 9000

Global 'x' variable
x = 1

print(x)
update_x()
print(x)
```

This program seems straightforward enough: when execution begins on line 4, we create a new 'x' variable and set its value to 1. We then print the contents of 'x', and then call our 'update_x' function which sets 'x' to 9000. When that function completes, execution continues on line 7, which prints... '1'. What on earth is going on here? Why didn't 'update_x' do its job properly?

Tip

If you have a function that's executed hundreds or thousands of times, you may be wondering what happens to all the local copies of variables – do they just eat up memory forever? Fortunately, no. Whenever Python finishes executing a function, all of the local variables are 'freed' in memory to make space. If you want to keep the value of a variable across multiple calls to a function, you will need to mark it as global as we discuss in a moment.

The crux is this: every time we call 'update_x' and line 2 is executed, it creates its own 'local' 'x' variable, which is separate from the main code. Whatever 'update_x' does with its own 'x' has no effect on the 'x' we created in the main code on line 4. And the reason for this is simple: it keeps the code modular.

Imagine a large program with lots of functions that use many different variables. If those functions weren't using their own versions of variables, they could accidentally overwrite variables used elsewhere in the program – especially when a program is using a lot of common variable names such as 'a', 'b', 'filename' etc.

# Local vs global

So by making this distinction, we can introduce functions into a program – possibly from another program – and be sure that they won't trample all over our data whenever they're called. If we have an 'x' variable in our main code that's extremely important to us, and we call a function written by someone else that also happens to use a variable called 'x', we know that our data won't be changed without us knowing. (Otherwise we'd have the most horrendously difficult debugging tasks ahead of us!) Listing 38 also demonstrates how variables work inside and outside of functions:

```
Listing 38:

def update_x():
    Local 'x' variable
    x = 9000

    Local 'a' variable
    a = 10

x = 1
update_x()
print(a)
```

This is actually a broken program! You see, it runs until line 7, when we try to print the contents of the 'a' variable. The problem is, there is no 'a' variable in the main code – only inside the 'update_x' function. But that variable is just specific to that function, so it's not available to us anywhere else.

This concept of where variables can be used is known