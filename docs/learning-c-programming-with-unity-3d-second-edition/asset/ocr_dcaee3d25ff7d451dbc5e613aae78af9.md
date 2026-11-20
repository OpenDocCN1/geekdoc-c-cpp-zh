The first statement in the function's code block is `int i = 0;`, this is an assignment statement, where we declare `int i` and then use the `=` to assign `i` a literal value of `0`. This is then separated from the next statement with the `;` operator.

The assignment statement is followed by `while (i < 10)`, which is called a looping condition. We'll read more on looping conditions later in Section 4.12. This looping statement is followed by an opening `{` curly brace. This indicates a code block specifically written for the while loop.

The code block contains the statement `Debug.Log(i);`, which is a function call using `i` as a parameter or argument. After the print function call is `i++;`, which applies the post-increment operator `++` to the variable `i`. This code block is ended with the closing `}` curly brace.

The while code block and the `int i = 0;` are both within the `Start()` code block. To make the code more readable, tabs are added to indicate a separation between each section of code. Now bask in the knowledge that we've got words to describe everything presented in the above code sample. We may not understand everything that has been written, but we've got some vocabulary where we can get started.

# 3.4.8 What We've Learned

Programmers are meticulous about syntax. They have to be. The following two statements are very different: `int myInt0 = -1;` and `Int myInt0 = -1;`. The first one will compile; the second one has at least five errors. You may not be able to spot the problems in the second statement, but by the end of the next section you will.

Internet forums are a great source for getting help when learning how to write code. When asking programmers for help it's best to limit your subject and consider your words carefully. Asking “How would I write a video game where you shoot zombies with a flame thrower” involves so many different concepts it's impossible for anyone to tell you where to start. At best you might get a link to a book on Amazon. In a single post, you're asking for too much.

If you formulate a smaller question, like “How do I attach flames to a zombie after it's been hit by a projectile?” you're more likely to get an answer. When talking to a programmer, using proper syntax, and providing context as to what you're code looks like and asking why it doesn't work, you are more likely you'll get the answer you were looking for.

# 3.5 Statements and Expressions

To continue, open the `StatementsAndExpressions.cs` file to follow along. When reading a book or story, you extract meaning from an ordered chain of words. In a similar way, computers extract commands from a chain of ordered instructions. In English we call this sentence: programmers call this a `statement`. A statement is considered to be any chunk of code which accomplishes some sort of task separated by a semicolon.

At the center of any given task is the `algorithm`, not to be confused with a logarithm. An algorithm is a systematic process that accomplishes a task. In many ways you can think of it as a recipe, or rather a recipe is an algorithm for making food.

It could take one or two statements to accomplish a task, or it could take many hundreds of statements. This all depends on the difficulty of a given task. Each individual statement is a step toward a goal. This is the difference between spending a few minutes frying an egg, or spending an hour baking a soufflé. Each individual step is usually fairly simple; it's the final result that matters.

These sentences, statements have different forms. Statements can declare and assign values to variables. These are called `declaration` and `assignment` statements. These statements are used to set up various types of data and give them names.