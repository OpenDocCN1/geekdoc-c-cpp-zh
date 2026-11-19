script file into the REPL. There are times when this can be handy, but you need to understand the difference between these two approaches.

When you run a file as a script, the only thing that the user sees is the values that are printed out. If your file doesn't contain a print statement, nothing will be shown on screen and it will appear to the user that it didn't work. If all the file has in it are declarations, statements beginning with val, var, or def⁵, the script doesn't really do anything. You have to have statements that use the declarations for them to matter in the script.

This isn't the case when you load a file into the REPL. In that usage, feedback is shown for every declaration in the form of a line that is printed with the type and value of the declaration. If you declared functions in the file, you can call them in the REPL after the file has been loaded. For this reason, files you load into the REPL don't always need statements at the end that call functions and they often don't include print statements to display output.

Basically, the REPL gives you the ability to "play around" with the code. Using a script simply runs it and does what it says. You should ask your instructor about this, but odds are good that any code you submit for grading should be in the form of a script that includes calls that demonstrate the functionality of the script and prompt users for input. In this case, you can use the :load option in the REPL when you are working on the program, but before you turn it in, make sure it runs properly and does what you want when used as a script.

# 5.9 End of Chapter Material

# 5.9.1 Problem-Solving Approach

The material learned in this chapter adds significant flexibility to our approach to problem solving. It also adds a number of choices you can consider when you think about what you might write for any particular line of code. You can now write functions. Technically, function declarations can go anywhere, including inside of other functions. It is best that they have some logical organization to them. In the text we will tend to group top-level functions together at the top of scripts.

We also learned in this chapter about functions that are called only for their side effects. Technically this was part of our list previously in the form of calls of print and println. We now know that these are special cases of a general class of options. Given what we have learned, here is a revised list of what any productive line of code might be doing.

+   1. Call a function just for the side effects. Previously print or println were the only examples we had of this, but we can now be more general.

+   2. Declare something:

+   • A variable with val or var.

+   • A function with def. Inside of the function will be statements that can pull from any of these rules.

+   3. Assign a value to a variable.

5. There are other types of declarations that we will learn about later, but these three cover what we know at this point.