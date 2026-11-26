A message can have multiple arguments. Each is preceded by a colon and an identifier:

`[self.myTextField insertSubview:myView aboveSubView:baseview];`

Note that this is actually a method on UIView; because UITextField is a subclass, it inherits this method.

Instead of returning a value, a message can simply perform an action and return nothing:

`[myTextField myMessage];`

The selection of a specific method to execute occurs at runtime. It is based on the recipient as well as on the method specified in the message. This enables you to write code such as the following. Because id refers to any type, from the code there is no way of knowing what type of object will be asked to respond to the message:

`id myObject;
[myObject copy];`

Because you may not know what type of object will be responding, you should be very careful with syntax like this. At the least, use respondsToSelector: to find out if you will crash. (respondsToSelector: is discussed in Hour 12, “Routing Messages with Selectors.”)

# Summary

This hour extended the discussion of messaging from Hour 3, “Using Object-Oriented Features in Objective-C.” You have built a testbed to use for experiments and testing, and you have built up a very simple message to manipulate an interface element.

# Q&A

Q. What is the point of a testbed project?

A. You can create the shell of a project and then do your testing in separate branches, which can be isolated from the rest of the testbed. In other words, you minimize the chances that one of your experiments breaks the whole testbed.

Q. How do you call a method?

A. You send a message to an instance of the class or, in the case of class methods, to the class itself.