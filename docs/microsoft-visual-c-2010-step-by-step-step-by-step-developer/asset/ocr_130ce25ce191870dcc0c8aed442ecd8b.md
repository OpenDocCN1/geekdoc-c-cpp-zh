# # Chapter 7
# Creating and Managing Classes and Objects

After completing this chapter, you will be able to:

+   - Define a class containing a related set of methods and data items.
+   - Control the accessibility of members by using the public and private keywords.
+   - Create objects by using the new keyword to invoke a constructor.
+   - Write and call your own constructors.
+   - Create methods and data that can be shared by all instances of the same class by using the static keyword.
+   - Explain how to create anonymous classes.

In Part I, “Introducing Microsoft Visual C# and Microsoft Visual Studio 2010,” you learned how to declare variables, use operators to create values, call methods, and write many of the statements you need when implementing a method. You now know enough to progress to the next stage—combining methods and data into your own classes.

The Microsoft .NET Framework contains thousands of classes, and you have used a number of them already, including Console and Exception. Classes provide a convenient mechanism for modeling the entities manipulated by applications. An entity can represent a specific item, such as a customer, or something more abstract, such as a transaction. Part of the design process of any system is concerned with determining the entities that are important to the processes that the system implements, and then performing an analysis to see what information these entities need to hold and what operations they should perform. You store the information that a class holds as fields and use methods to implement the operations that a class can perform.

The chapters in Part II, “Understanding the C# Language,” provide you with all you need to know to be able to create your own classes.

# ## Understanding Classification

Class is the root word of the term classification. When you design a class, you systematically arrange information and behavior into a meaningful entity. This arranging is an act of classification and is something that everyone does—not just programmers. For example, all cars share common behaviors (they can be steered, stopped, accelerated, and so on)