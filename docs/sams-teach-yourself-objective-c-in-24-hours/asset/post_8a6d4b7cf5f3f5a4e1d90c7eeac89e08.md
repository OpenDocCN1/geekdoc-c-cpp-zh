
## Sending a Message to the Text Field

Now that the property myTextField is linked to the interface element, you can send a message to it. This might seem like a lot of setup but, in fact, after you have been through the sequence of adding an interface element, connecting it to your code, and automatically generating the property, you will be able to do it in a matter of seconds. After you have the connection made, you can use the property to communicate with the object.

Remember that in Objective-C you are not calling methods of objects; rather you are sending messages to the objects. The structure of the message is basically the following:

```
[receiverName message];
```

You have the first part of the code: receiverName is myTextField. It is a property of the class in which it is declared, and you need to reference it as self.myTextField.

GO TO Hour 9, “Declaring Properties in an Interface File,” p. 127, for more information on working with properties of a class.

The brackets are essential for a message, so the code starts to look like this:

```
[self.myTextField message];
```

Where do you find the messages that can be sent to a text field? Highlight UITextField in the property declaration that was created for you. If necessary, show the utility area and choose Quick Help at the top to see the documentation (see Figure 6.17).

From there, you can click on the class reference and see what messages are available to you (see Figure 6.18).

### NOTE

As the messages are part of the frameworks, you should explore them on your own because you will need them as you write your code. This is outside the scope of this book, which focuses on the Objective-C language and not the frameworks.

To set the color, you need an NSColor (OS X) or UIColor (iOS). You can use the class method blueColor: (or yellowColor: or blackColor: and so forth) to get a color. The basic code is as follows:

```
[NSColor blueColor];
```

Remember, that for a class method, the recipient is the class and not an instance of the class. Putting it all together, you can add the line of code shown in Listing 6.1 to ViewController.m for iOS.

![](img/9da407f2ae297f36af759d609f6f9e9f_114_0.png)

FIGURE 6.17 Show Quick Help for UITextField.

![](img/9da407f2ae297f36af759d609f6f9e9f_114_1.png)

FIGURE 6.18 Browse the available messages.

### LISTING 6.1 Set a Color Using a Color from a Class Method in iOS

```
-(void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
    [self.myTextField setTextColor: [UIColor blueColor]];
}
```

On OS X, add the code to AppDelegate.m, as shown in Listing 6.2.

### LISTING 6.2 Set a Color Using a Color from a Class Method

```
-(void) applicationDidFinishLaunching:
(NSNotification *)aNotification
{
    // Insert code here to initialize your application
    [self.myTextField setTextColor: [NSColor blueColor]];
}
```

Build and test the app, and you see that the text is blue or whatever other color you have chosen.

## Reviewing the Message Syntax

Messaging is at the heart of Objective-C, so it is worthwhile to review the syntax involved—the Objective-C syntax as well as the English-language syntax used to discuss it. Here is a quick review of the syntax and what happens:

- Messages are enclosed in square brackets. At a minimum, they specify a recipient and a message. The message specifies the method the recipient should perform.

- The recipient can be a class or an instance of a class. Methods are declared differently if they are class or instance methods.

- Methods can return values. Thus, you can use a class method to return a specific color:
  myColor = [UIColor textColor];

- An instance method may return a value; often it is a property:
  myColor = [self.myTextField textColor];

- A message may take arguments that are preceded by a colon and identifier:
  [self.myTextField textColor = myColor];

A message can have multiple arguments. Each is preceded by a colon and an identifier:

`[self.myTextField insertSubview:myView aboveSubview:baseView];`

Note that this is actually a method on UIView; because UITextField is a subclass, it inherits this method.

Instead of returning a value, a message can simply perform an action and return nothing:

`[myTextField myMessage];`

The selection of a specific method to execute occurs at runtime. It is based on the recipient as well as on the method specified in the message. This enables you to write code such as the following. Because id refers to any type, from the code there is no way of knowing what type of object will be asked to respond to the message:

`id myObject;
[myObject copy];`

Because you may not know what type of object will be responding, you should be very careful with syntax like this. At the least, use respondsToSelector: to find out if you will crash. (respondsToSelector: is discussed in Hour 12, “Routing Messages with Selectors.”)

## Summary

This hour extended the discussion of messaging from Hour 3, “Using Object-Oriented Features in Objective-C.” You have built a testbed to use for experiments and testing, and you have built up a very simple message to manipulate an interface element.

## Q&A

Q. What is the point of a testbed project?

A. You can create the shell of a project and then do your testing in separate branches, which can be isolated from the rest of the testbed. In other words, you minimize the chances that one of your experiments breaks the whole testbed.

Q. How do you call a method?

A. You send a message to an instance of the class or, in the case of class methods, to the class itself.

## Workshop

### Quiz

- 1. When do you use the Assistant Editor?
- 2. How do you add an interface element to your interface with Interface Builder?

### Quiz Answers

- 1. Use the Assistant Editor when you need to view two files at once. For example, if you need to control-drag from an interface object to a header file, you need both files open at the same time.
- 2. Find the object you want to add in the object library and drag it onto the Interface Builder canvas.

### Activities

If you have not done so already, modify the code in Listing 6.1 to change the text color in the text field. Use Quick Help in the Organizer to review the UITextField class reference and modify the code to change other attributes of the text field.

## HOUR 7 Declaring a Class in an Interface File

### What You'll Learn in This Hour

- Developing classes
- Introducing protocols
- Looking at class declarations

### Letting Xcode Do the Work

In Hour 6, “Exploring Messaging and a Testbed App,” you saw how you use messages to tell the object that receives the message what to do. The message itself consists of the name of a method along with zero or more arguments. At runtime, information about the receiver is used to determine what method to invoke to implement the message.

That is the how of Objective-C. This hour begins an in-depth look at the what of Objective-C—the classes that are instantiated at runtime into instances or into class objects themselves. Within classes, you find the methods that are performed as a result of messages.

### Designing Classes

In Hour 6, you saw the use of a simple method that is part of the Cocoa (and Cocoa Touch) framework: It sets the color of text in an NSTextField or UITextField, which is the class that handles text fields in the interface. In many ways, a class such as NSTextField or UITextField can be misleading because you can see the representation of the class (the text field itself), and you can work with it. Many classes are not based on physical objects—they represent abstractions or concepts. As such, those classes might help you understand the basics of working with classes in Objective-C because you are not distracted by the physical object.

For that reason, this hour works with a class that is an abstraction; it is a class that manages currency conversion. You can use it as a model for any computational class—not just for other types of conversions such as length or weight, but also for classes that might, for example, find the factors of a non-prime number.
