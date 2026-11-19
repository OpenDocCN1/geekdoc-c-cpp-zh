# 3.8 Case Study: Putting All Together

In this section, we give an example that applies many of the data structures and programming techniques learned in this class, including

+   - Class definition: with private members and public members. A friend function is also defined in the Pet class, which allows the changeBreed function outside the class to access this class's members.
+   - Inheritance and inheritance hierarchy: among the Pet, Cat, Dog, and Fish classes. The Fish class has an additional member that does not exist in the Pet class.
+   - Containment: between the Container and Pet classes. The Cat, Dog, and Fish classes can be added into the Container class through polymorphic pointer of Pet.
+   - Type casting: Explicitly convert int type to enumeration type
+   - Memory management and garbage collection: heap memory is deleted in the remove function.
+   - Header files and multiple classes and organization of the program: Each class is split into a header file and a source file.
+   - File operations:

# 3.8.1 Organization of the program

The program consists of five classes: Pet, Cat, Dog, Fish, and a Container. The Container class contains a pointer to a Pet object and a pointer to the next Container object (self-containment), forming a linked list of Pet, Cat, Dog, and Fish objects. The classes and their relationships among them are shown in Figure 3.12. Each class is split into a header (.h) file and a source code (.cpp) file. The header files are stored in the “Header Files” folder, and the source files are stored in the “Source Files” folder, as shown in the Visual Studio Solution Explorer at the right-hand side of Figure 3.12. The header files are used to store the class definitions, while the source files are used to store the implementation. All the methods in the source files use scope resolution operators to associate the implementation with the class definition. Please also read Section 2.9 on module design of large programs and the scope of variables and functions.

A virtual method is defined in each class to display all the members in each class, which allows the polymorphic to call the display() functions differently implemented in each class. All the data members are defined as private members, and a get-method is defined for each data member.

Linked list manipulation functions are defined, including add, remove, and modify. A save and a load functions are defined to save to linked list data into a text file before the program exits and to load the data into the linked list at program start.