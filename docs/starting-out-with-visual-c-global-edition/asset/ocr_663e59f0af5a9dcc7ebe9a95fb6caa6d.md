Line 3: This statement creates a Pet object, calls the Pet class constructor, and assigns a reference to the object to the myCat variable. After this statement executes, the myCat variable references a Pet object.

Line 6: This statement sets the myDog object's Name property to "Fido". When this statement executes, the Name property's set accessor is executed, and the string "Fido" is passed into the value parameter. The value parameter is then assigned to the myDog object's _name field. This process is illustrated in Figure 9-13.

# Figure 9-13 Setting the myDog object's Name property to "Fido"

![](bbox=[0.26, 0.25, 0.88, 0.4])

Line 7: This statement sets the myCat object's Name property to "Sylvester". When this statement executes, the Name property's set accessor is executed, and the string "Sylvester" is passed into the value parameter. The value parameter is then assigned to the myCat object's _name field.

Line 10: This statement displays the message "My dog's name is Fido" in a message box. When the myDog object's Name property is retrieved, the get accessor returns the value of the object's _name field.

Line 11: This statement displays the message "My cat's name is Sylvester" in a message box. When the myCat object's Name property is retrieved, the get accessor returns the value of the object's _name field.

When an accessor contains only a single statement, many programmers prefer to write the entire accessor in one line of code. For example, the Name property in the Pet class could have been written like this:

```
```
// Name property
public string Name
{
    get { return _name; }
    set { _name = value; }
}
```
```

This concise style of writing accessors reduces the number of lines code in a class declaration without sacrificing the code's readability. From this point forward in the book, we will use this style when an accessor has only one statement.

# Properties versus Public Fields

At this point, you might be wondering why you should go to the trouble of creating a property when it would be easier to simply create a public field. For example, in the Pet class, couldn't we have just declared a public string field named Name? If the field is public, it can be directly accessed by code outside the class without the need for accessors.