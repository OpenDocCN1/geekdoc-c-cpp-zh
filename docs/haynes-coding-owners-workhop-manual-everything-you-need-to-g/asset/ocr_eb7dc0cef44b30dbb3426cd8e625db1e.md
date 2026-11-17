```
C:\Users\mike\Desktop\codingmanual>python listing30.py
Hello!
C:\Users\mike\Desktop\codingmanual>
```

> > **Tip**
> > What names can you give to functions? The rules are very much the same as for variables: they can't start with a number, can't include punctuation and shouldn't have the same name as an existing Python keyword or function. (So if you try to define your own function called 'print', expect a lot of problems!) It's also a good idea to have descriptive function names with words separated by underscores. So a function that gets the user's name could be called 'get_users_name', for instance.

defined earlier. Once 'say_hello' has finished on line 2, Python jumps back to the main code, starting on line 5, but because that doesn't exist in our code, the program simply terminates.

# Multiple functions and loops

You can define as many functions as you want (well, until your computer runs out of memory!), and call them as many times as you want to. In Listing 31, we create two functions, add a loop to the second one to demonstrate multiple levels of indentation, and then have three function calls:

# LISTING 31:

```
def say_hello():
    print("Hello!")

def count_to_10():
    for a in range(1, 11):
        print(a)

say_hello()
count_to_10()
say_hello()
```

You know what the code inside these two functions does from the previous sections of this book, so let's go straight to line 8, the first non-function line – as this is where Python starts running the program. We first call 'say_hello', then 'count_to_10' and then 'say_hello' again.

So we end up with 'Hello!' on the screen, followed by the numbers 1 to 10, and then 'Hello!' once more.

You may be thinking at this point: why do the functions have to go at the top, when they're not executed straight away? Why not have the main code at the top, and then the functions later on? Well, think of it from the perspective of the Python interpreter: if you put the main code at the top, so that the program starts with a call to 'say_hello', Python has never seen that function before. Where is it? Is it a built-in Python function? Is it somewhere else in this code file, or perhaps another file?

But by placing the function definitions at the top of the file, Python becomes aware of them straight away, and remembers where they are for later usage. When you call a function in your main code, Python knows immediately where to find that function – without having to do a search.

```
C:\Users\mike\Desktop\codingmanual>python listing31.py
Hello!
1
2
3
4
5
6
7
8
9
10
Hello!
C:\Users\mike\Desktop\codingmanual>
```