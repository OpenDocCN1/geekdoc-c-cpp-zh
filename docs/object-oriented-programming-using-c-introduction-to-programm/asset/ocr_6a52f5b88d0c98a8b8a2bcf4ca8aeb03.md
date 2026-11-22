> 30 You first learned the phrase “black box” in Chapter 6 and read about functions in Chapter 8. Like functions, objects hide their internal components from the outside.

have to think about its internal fields. You think about the fields only when necessary, such as when you need to assign a value to a Student’s idNum or when you want to display it. A hallmark of object-oriented programming is that you think about program objects in the same way you think about their real-world counterparts.

For example, when you use a real-world object such as a radio, you usually don’t think or care about how it works. Sometimes, however, you change some of the states of the radio’s attributes, such as volume level or frequency selection. Just as the internal components of a radio are hidden when you create a class name for a group of associated variables, you contain, or encapsulate, the individual components. Sometimes you want to change the state or value of some components, but often you want to think about the entity as a whole and not concern yourself with the details. Programmers sometimes refer to encapsulation as an example of using a “black box.” A black box is a device that you can use, but cannot look inside to see how it works. When you use a class, you are using a group name without being concerned with the individual components; the details are hidden.

When you work with concrete, real-world objects, you think about more than what components they contain or what states they possess; you also think about what the objects can do. For example, a radio’s states or values include its present volume and frequency selection, but a radio also possesses a means for changing these states. In other words, radios have methods as well as attributes. When you change the volume or frequency, you use an interface, such as a dial or button. The interface intercedes between you and the more complicated inner workings of the radio. When you design C++ classes, you should think about what the instantiations of the class (the objects) will do and how programmers will make them do it, as well as what objects contain. Therefore your classes will contain fields, and functions that often act as interfaces to the objects. Typically, the fields in your classes will be private, but your interfacing functions will be public.

# DESIGNING CLASSES

You can think of the built-in scalar types of C++ as classes. You do not have to define those classes; the creators of C++ have already done so. For example, when the int type was first created, the programmers who designed it had to think of the following:

+   - Q: What shall we call it?
+     A: int.
+   - Q: What are its attributes?
+     A: An int is stored in four bytes (or possibly some other number, depending on your system); it holds whole-number values.
+   - Q: What methods are needed by int?
+     A: A method to assign a value to a variable (for example, num = 32;).
+   - Q: Any other methods?
+     A: Some operators to perform arithmetic with variables (for example, num + 6;).
+   - Q: Any other methods?
+     A: Of course, there are even more attributes and methods of an int, but these are a good start.