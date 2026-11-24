be used more generally. For example, it should have observers that enable client code to retrieve any information from an object that we envision as potentially useful.

Not every class needs to be designed for general reuse. In some cases, we merely need a class that has specific properties for the problem at hand, and that won't be used elsewhere. If you are designing a class that may be used in other situations, however, then it is a good idea to make it more general.

Keep in mind that even though C++'s class construct provides a mechanism to support encapsulation, it is up to the programmer to use this capability in a way that results in actual encapsulation. There is no keyword or construct that distinguishes a class as encapsulated. Instead, the programmer must draw the boundaries around the class in a manner that keeps other code out.

There are two types of boundaries that we can draw: physical and visual. We can physically keep a user from accessing members in a class by declaring them to be private, and we can make the class implementation invisible to a user by the appropriate use of the header and implementation files.

# Mutability

An immutable object cannot be changed after it is instantiated; a mutable object has at least one function (method) that allows the client to change the value of a data member in the object. Although many objects can be immutable, others require the client's ability to change the internal contents of an object after instantiation. Mutability is a key distinguishing characteristic of the interface of an object. While immutable objects are naturally encapsulated, because they are immune to change, we must take special care to ensure that mutable objects remain encapsulated.

> Mutability The ability of a client to change the value(s) of an object's state (data members) after it is created

Our TimeOfDay class is immutable because we did not define a function that allowed the client to change any of its values. Had the Increment function actually changed the instance to which it was applied, the class would have been mutable instead.

Let's look at an example of a mutable object. Suppose we are creating a database of birth records for a hospital. A birth record is an object that contains the following information:

# Birth Record

+   - Date of birth
+   - Time of day of birth
+   - Mother's name
+   - Father's name
+   - Baby's name
+   - Baby's weight
+   - Baby's length
+   - Baby's gender

A nurse enters all of this information into the database shortly after the baby is born. In some cases, the parents may not have chosen a name for the baby yet. Rather than keep the nurse waiting for the parents to make up their minds, the database allows all of the other information to be entered and creates a Birth Record object with an empty string for the name of the baby. Later, when the name is chosen, the nurse changes the name in the database.