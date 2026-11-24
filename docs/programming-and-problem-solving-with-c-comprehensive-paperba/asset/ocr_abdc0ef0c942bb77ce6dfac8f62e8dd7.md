overall program is easier to understand as a result. Other factors can affect this decision, but for now this is the simplest heuristic (strategy) to use.

If a module is a single line only, it is usually best to write it directly in the program. Turning it into a function merely complicates the code, which defeats the purpose of using functions. Conversely, if a module is many lines long, it is natural to turn it into a function.

One case where we might implement a small module as a function is when the module is used in several places within the program. Coding the module in one place and calling it from many places yields a better design for two reasons. First, if we code the module directly in multiple places, there are more opportunities for us to make a mistake. We are less likely to introduce an error if we code the module once and just call it where it’s needed. Second, if we later must change the module algorithm, we would need to search the code for every place that it was directly inserted. But given a function implementation, we need make the change only once within the function, and it affects every place that the function is called.

Keep in mind that implementing a module as a function should affect only the readability of the program and may make it more or less convenient to change the program later. It should not alter the functioning of the program. We say should because whether this is true depends on what we call the module’s interface. We have not yet examined this aspect of module design, which we now consider.

# Why Do Modules Need an Interface Design?

Before we look at how to convert a module to a function, we need to revisit how we design a module. Until now, our modules have simply been groups of statements that have access to all of the values in a program. That’s fine for small problems, but it doesn’t work when we have big problems with lots of modules.

To see why allowing every module to access every value is a bad idea, consider an analogy. At home, people tend to keep their doors open, and they share most of their belongings. Now suppose that you check into a hotel that’s based on the same principle—none of the rooms have doors. There would be no privacy or security. Everyone would have free access to everyone else’s things. (And the snoring would be terrible!) To make the hotel safe, we need to have a lockable door on each room.

Modules in larger problems need to be designed with the equivalent of doors. They should not have direct access to each other’s values, and information should enter and leave them via just one carefully controlled route. We call this aspect of a module’s design its interface. There are two views that we can take of the interface: external and internal. In your hotel room analogy, from outside you can see just the door to the room. From inside, you can see the door and the contents of the room. We start the interface design process with the external view.

# Designing Interfaces

From now on, we consider a module as a separate block within a design whose implementation details are “hidden” (walled-off) from view.

How can we work with such a module? From the external perspective, as long as you know what a module does and how to call it, you can use the module without knowing how it accomplishes its task. For example, you don’t know how the code for a library function like sqrt is written (its implementation is hidden from view), yet you still can use it effectively.