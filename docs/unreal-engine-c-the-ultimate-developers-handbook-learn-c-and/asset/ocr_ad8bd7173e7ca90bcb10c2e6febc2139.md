# Chapter 10 – Logging, Debug Tools and Tracing

Logging, debug tools, and tracing are tools a game developer can use while developing a game in order to make sure their code is functioning as it should. Being able to print messages to the Output Log or to the screen at certain times or when certain functions are executed can be invaluable. Drawing debug shapes to the screen can provide additional information as well. Tracing is a technique involving shooting out a ray or a shape and detecting whether an object was hit, often providing information regarding the collision such as location, the hit object, the normal vector of the hit surface, and so on. The topics we will cover in this chapter include:

+   - UE_LOG and Levels of Verbosity : We already know how to log warning messages, but there are other types of messages and verbosity levels that allow you to enable or turn off certain types of log messages.

+   - Printing Debug Messages and Creating Debug Macros : Logging messages to the screen at runtime can be extremely useful. Creating macros as shorthand for these functions can speed up development time when needing to use these capabilities.

+   - Drawing Debug Shapes : To be able to draw a shape to the screen in a certain location can be extremely useful to visualize when and where certain actions occur in the world.

+   - Performing Ray Traces : The ability to shoot a laser beam and extract information regarding whether an object was hit can be a very useful tool for developers. We will learn how to do this.

+   - Traces of Various Shapes : Straight line traces aren't the only kind we can do. Other shapes can be traced, and there are different scenarios for using different shapes. We will visit them in this section.