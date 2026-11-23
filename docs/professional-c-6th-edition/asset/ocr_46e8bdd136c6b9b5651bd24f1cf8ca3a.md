aims to overcome an annoying feature or language deficiency. Other times, a design technique is a piece of code that you use in many different programs to solve a common C++ problem.

Design techniques are C++ idioms that aren't necessarily built-in parts of the language but are nonetheless frequently used. The first part of this chapter covers the language features in C++ that are common, but for which you might have forgotten the syntax. This material is a review, but it is a useful reference tool when the syntax escapes you. The topics covered include the following:

+   - Starting a class from scratch
+   - Extending a class by deriving from it
+   - Writing a lambda expression
+   - Implementing the copy-and-swap idiom
+   - Throwing and catching exceptions
+   - Defining a class template
+   - Constraining class and function template parameters
+   - Writing to a file
+   - Reading from a file

The second part of this chapter focuses on higher-level techniques that build upon C++ language features. These techniques offer a better way to accomplish everyday programming tasks. Topics include the following:

+   - Resource Acquisition Is Initialization (RAII)
+   - The double dispatch technique
+   - Mixin classes

The chapter concludes with an introduction to frameworks, a coding technique that greatly eases the development of large applications.

# "I CAN NEVER REMEMBER HOW TO TO . . ."

Chapter 1, "A Crash Course in C++ and the Standard Library," explains that the C++ standard specification is more than 2,000 pages long. The standard defines a lot of keywords and a very large number of language features. It is impossible to memorize it all. Even C++ experts need to look things up sometimes. With that in mind, this section presents examples of coding techniques that are used in almost all C++ programs. When you remember the concept but forgot the syntax, turn to the following sections for a refresher.

# .. Write a Class

Don't remember how to get started? No problem—here is the definition of a `Simple` class defined in a module interface file: