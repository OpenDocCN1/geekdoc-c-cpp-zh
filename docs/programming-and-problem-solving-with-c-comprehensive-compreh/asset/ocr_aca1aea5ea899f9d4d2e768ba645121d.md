correctly, an instance of the ADT should be manipulated *only* through the operations that form the public interface. We will have more to say about this issue later in the chapter.

C++ does not require you to declare public and private class members in a fixed order. By default, class members are private; the word **public** is used to “open up” any members for public access. Once you have done so, if you wish to declare subsequent members as private, you must insert the **private** reserved word, as we did in the preceding example. A class can contain any number of public and private sections.

Regarding public versus private accessibility, we can now describe more fully the difference between C++ structs and classes. C++ defines a struct to be a class whose members are all, by default, public. In contrast, members of a class are, by default, private. Furthermore, it is common to use only data— not functions—as members of a struct. Note that you *can* declare struct members to be private and you *can* include member functions in a struct—but then you might as well use a class! Hence, most programmers use the struct in the manner that is traditional from C, as a way to represent a record structure, and implement ADTs only with classes.

# MATTERS OF STYLE Declaring Public and Private Class Members

![](bbox=[0.35, 0.6, 0.64, 0.78])

Because the members of a class are private by default, we could write the **TimeOfDay** class declaration as follows: