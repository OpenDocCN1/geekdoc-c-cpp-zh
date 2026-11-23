# # Ad Hoc Comments

Most of the time, you use comments on an as-needed basis. Here are some guidelines for comments that appear within the body of your code:

+   - Before adding a comment, first consider whether you can rework the code to make the comment redundant—for example, by renaming variables, functions, and classes; by reordering steps in the code; by introducing intermediate well-named variables; and so on.
+   - Imagine someone else is reading your code. If there are subtleties that are not immediately obvious, then you should document those.
+   - Don’t put your initials in the code. Version control systems will track that kind of information automatically for you.
+   - If you are doing something with an API that isn’t immediately obvious, include a reference to the documentation of that API where it is explained.
+   - Remember to update your comments when you update the code. Nothing is more confusing than code that is fully documented with incorrect comments.
+   - If you use comments to separate a function into sections, consider whether the function can be broken up into multiple, smaller functions.
+   - Avoid offensive or derogatory language. You never know who might look at your code someday.
+   - Liberal use of inside jokes is generally considered OK. Check with your manager.

# # Self-Documenting Code

Well-written code often doesn’t need abundant commenting. The best code is written to be readable. If you find yourself adding a comment for every line, consider whether the code could be rewritten to better match what you are saying in the comments. For example, use descriptive names for your functions, parameters, variables, classes, and so on. Properly make use of `const`; that is, if a variable is not supposed to be modified, mark it as `const`. Reorder the steps in a function to make it clearer what it is doing. Introduce intermediate well-named variables to make an algorithm easier to understand. Remember that C++ is a language. Its main purpose is to tell the computer what to do, but the semantics of the language can also be used to explain its meaning to a reader.

Another way to write self-documenting code is to break up, or decompose, your code into smaller pieces. That is the topic of the next section.

> **NOTE** Good code is naturally readable and only requires comments to provide useful additional information.

# # DECOMPOSITION

Decomposition is the practice of breaking up code into smaller pieces. There is nothing more daunting in the world of coding than opening up a file of source code to find 300-line functions and