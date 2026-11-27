# Figure 7-1

![](bbox=[0.15, 0.13, 0.61, 0.32])

The member variable and the member functions are all members of the Circle object. They are bound together in a single unit. When an object needs to access one of its members, it passes the address of the object, a message is passed to the object telling it to perform the getArea function. Because getArea is a member of the Circle object, it automatically has access to the object's member variables. Therefore, there is no need to pass radius to the getArea function.

Not only do objects encapsulate associated data and functions, they also permit data hiding. Data hiding refers to an object's ability to hide its data from code outside the object. Only the object's member functions may directly access the object's data and make changes to the object's data. An object typically hides its data, but allows outside code to access it through some of its member functions. As Figure 7-2 illustrates, the object's member functions provide programming statements outside the object with a way to indirectly access the object's data.

# Figure 7-2