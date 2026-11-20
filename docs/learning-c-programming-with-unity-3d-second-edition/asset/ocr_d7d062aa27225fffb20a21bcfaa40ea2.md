From here you can select a new CSharp MonoBehaviour or Editor script to build new scripts on. By default a file is called NewBehaviourScript.cs. In here, Unity 3D wrote some directives, declares a class called NewBehaviourScript, then adds in some base functions to get started. We'll go through the same steps to understand why the file is written like it is. And we'll start with the class declaration. Compare the NewBehaviourScript with the ClassConstruction script to see what the differences are.

```
Debug.Log(dataOne.myNumber);
// 1
Debug.Log(dataTwo.myNumber);
// 7
Debug.Log(dataThree.myNumber);
// 11
```

# 4.4.1 Class Declaration

A “class declaration” makes an announcement to tell Unity 3D that your object exists. In the preceding example we the MyNewClass object with the keyword class followed by the identifier MyNewClass. Together the class MyNewClass{} declared to your entire project that there’s an object called MyNewClass. This declaration also means that MyNewClass as an identifier is special, and if you were to reuse the name for another object you’ll create an error.

```
class MyNewClass
{
}
```

Classes are objects that could contain more objects called members, or class members. Often words like attributes, fields, properties, and components can also be used to describe a member of a class. In all cases each member of the class is given identifiers as well. When you add a contact to your phone, you add a name, number, and email address into empty boxes; programmers often refer to these to these fields. They are open spaces in your computer’s memory into which you put data. The sections of a class that contain logic and code statements are called function members. These are also accessed by their identifiers. Depending on what a function does for the class, it can be categorized as a method, constructor, destructor, indexer, operator, property, or event. How these functions differ from one another will be discussed in Sections 4.7.1.1, 5.4.3, 7.5, 7.13, and 7.15. Classes need to talk to one another for any number of reasons. Zombies need to know where humans are, and bullets need to take chunks out of zombies. Suppose a zombie has several chunks left before slain, and the human has a position in the world where the zombie needs to chase him; this information needs to be shared. The availability of the information is called accessibility. Data and function members can be made accessible to each other using the public keyword. We’ll observe how this works in a moment. In a class that inherits from MonoBehaviour, making a variable public makes an identifier visible to the Inspector panel in the Editor. Inheritance is something coming in Section 5.3, so there’s a bit to cover until then. However, it’s important to know that accessibility has various effects with how classes interact with one another.

# 4.4.1.1 A Basic Example

Consider the class declaration shown for MyNewClass(). This is a nested class inside of the ClassConstruction class. A nested class encapsulates the purpose of the declaration for a specific purpose within its parent class. A Zombie and a Player class may have independent nested inventory classes. This would allow the inventory in each to behave differently.