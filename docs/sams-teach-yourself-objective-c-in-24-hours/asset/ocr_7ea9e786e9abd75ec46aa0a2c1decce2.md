# Workshop

# Quiz

+   1. How can you use associative references as if they were properties?
+   2. In what way can fast enumeration make your code safer to run?

# Quiz Answers

+   1. Declare a property and make it dynamic in your implementation file. Build your own getter and setter that use the associative reference functions behind the scenes.
+   2. Fast enumeration can raise an exception if the underlying collection changes as you are enumerating across it.

# Activities

Take some existing code that uses traditional loops and convert it to fast enumeration. Look for the gnarliest and ugliest looping code so that you can see what the conversion to fast enumeration can give you. If you are new to a project, ask people who have worked on it for a while to show you the nightmare looping code. They'll probably know just where to look.