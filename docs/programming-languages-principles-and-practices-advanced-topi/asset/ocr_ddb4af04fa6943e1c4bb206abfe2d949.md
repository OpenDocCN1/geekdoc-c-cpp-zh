any other type in Smalltalk. This code also shows that the Magnitude class defines no instance variables, class variables, or pool dictionaries, thus leaving it to subclasses to include them if they are needed. Instance variables correspond to storage for properties that belong to each individual object when it is created. Class variables and pool dictionaries correspond to storage for properties that all objects of a class share in common.

Figure 5.3 shows the same browser window after the max: message has been selected in the message list.

![](bbox=[0.2, 0.25, 0.8, 0.71])

Figure 5.3 The definition of the max: method in the Magnitude class

When the programmer selects the max: message, the method definition corresponding to the message appears in the bottom pane. According to the method header and comment, this method expects another magnitude object as its one argument. The method compares the value of self, which refers to the receiver object, to the argument object, and returns the larger of the two objects. (The return operator in Smalltalk is ^, which has the lowest precedence of any operator.) When referenced in documentation, the methods of a particular class are often prefixed with the class name, to distinguish them from methods with the same name defined in another class. Thus, the method just examined is identified as Magnitude>>>max:.