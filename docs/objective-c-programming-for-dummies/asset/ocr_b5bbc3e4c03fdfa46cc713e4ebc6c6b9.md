To make sure that this worked, click the Run button on the Project Window toolbar to build and run the application.

You should see the following in the Debugger Console. This output should be identical to the output in the previous example:

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget: 900.00
Sending a 100.00 cash transaction
Remaining budget: 1900.00
Sending a 100.00 credit card transaction
Remaining budget: 775.00
Sending a 100.00 credit card transaction
Remaining budget: 1750.00
Sending a 200.00 credit card transaction
Remaining budget: 525.00
Sending a 200.00 credit card transaction
Remaining budget: 1450.00
Sending a 300.00 credit card transaction
Remaining budget: 150.00
Sending a 300.00 credit card transaction
Remaining budget: 1000.00
```

# # The Designated Initializer

You can have more than one initializer per class. After you have more than one initializer in a class, according to Cocoa convention, you are expected to designate one as the designated initializer. This designated initializer is usually the one that does the most initialization, and it is the one responsible for invoking the superclass’s initializer. Because this initializer is the one that does the most work, again by convention, the other initializers are expected to invoke it with appropriate default values as needed.

While at some point you will need to explore this topic further, it is really a framework and therefore beyond the scope of this book.