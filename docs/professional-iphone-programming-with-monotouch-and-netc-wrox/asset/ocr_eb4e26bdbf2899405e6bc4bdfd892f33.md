The first few times you look at the Objective-C syntax, you might feel like your head is going to explode. It's certainly different from C#, but concerns about head explosions will be allayed over time as you grow more familiar with Objective-C.

Something that will take a little more getting used to is the way arguments are passed in Objective-C. Consider the following code from the Listing 14-1 example:

```
// 'Send a message', accompanied by an argument, to 'aLabel'
//[aLabel setTextAlignment:UITextAlignmentLeft];
```

Once again, you're looking at the square brackets that indicate you're sending a message to a receiver (from here on out, to familiarize you with it, Objective-C terms are used when discussing Objective-C, provided the terms have already been explained).

What's different is that you're passing an argument along with the message you're sending.

You've established that messages can be thought of as C# methods. In this code snippet, the message you're sending to the receiver (aLabel) is setTextAlignment:. Note the colon at the end of the message. The colon indicates that what follows is an argument. In C#, you would call the equivalent method and then, rather than appending a colon followed by your argument, you'd place the argument inside parentheses.

In this example, the argument you're passing is a value that tells your label you want all text to be left-justified.

The following is the equivalent code in C# (although the MonoTouch binding wraps the setTextAlignment message in a property, for the sake of this example, you're going to pretend it was bound instead as a method):

```
// Call the SetTextAlignment method on the 'aLabel' object with an argument
//aLabel.SetTextAlignment(UITextAlignment.Left);
```

An important distinction is that, in Objective-C, the colon that precedes the argument is part of the message name. If an Objective-C message can take an argument, when typing out the message name, the colon must be included. Some of the dynamic functionality of Objective-C allows you to choose messages at runtime to send to a receiver. If the means by which you're taking advantage of this dynamic feature requires that you first notify the runtime of the message name (usually as a string value), if the message takes an argument, you must append the colon. The colon, then, is part of the signature.

> The Objective-C runtime wouldn't know that the message you're calling takes an argument without the colon, and the result would usually be an error that's difficult to track down. It's easy to forget this rule, so do your best to burn it into your mind.

Moving on, the syntax for assigning and retrieving values to/from properties in Objective-C is similar enough to C# that it doesn't require explanation. It's the one place in Objective-C where dot-notation is used, so it's easy to spot. The only thing to watch out for is whether the operation in