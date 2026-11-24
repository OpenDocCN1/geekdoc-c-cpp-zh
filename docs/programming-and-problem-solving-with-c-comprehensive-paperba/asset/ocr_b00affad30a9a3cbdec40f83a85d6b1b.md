showing parameters and return types for value-returning methods. As you can also see by the plus signs, TimeOfDay's functions are all public.

# Diagramming Composition of Classes

When a class contains an instance of another class, such as the Name class field contained in the Entry class, we draw a solid diamond at the end of the line next to the containing class. (We just show the constructor as an example responsibility—in a proper UML diagram, all of the responsibilities would be listed.)

![](bbox=[0.08, 0.22, 0.7, 0.35])

This is how UML documents composition. The class with the solid diamond is composed of (among other things) an instance of the class at the other end of the arrow. Notice that the name of the instance (name) is indicated beside the arrow.

+   - 12.8.1 What is UML used for? (p. 644)
+   - 12.8.2 What symbols are used to represent public data and private data in a UML diagram? (p. 644)

# Problem-Solving Case Study

# Create an Array of Name Objects

**PROBLEM:** As a first pass of an appointment book, you decide to create a 24-hour listing of names organized by their associated hour. You have a file of entry data that needs to be converted to this form and then printed.

**INPUT:** The file of values that can be used to make Entry objects.

**OUTPUT:** The hour of the day and the associated name, ordered by hour.

**DISCUSSION:** We can read the data for an entry object, get the hour associated with the object, and use it as an index into the array. FIGURE 12.11 describes this structure.