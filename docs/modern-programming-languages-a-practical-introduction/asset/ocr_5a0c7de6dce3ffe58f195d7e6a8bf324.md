Since Java does not allow multiple inheritance, you could instead have each MultiFunction object contain a reference to four other objects, a Printer, a Copier, a Scanner, and a Fax. Since there would be no inheritance, you would have to write methods for MultiFunction that pass along method calls to whichever of the member objects knows how to handle them. For example:

```
public class MultiFunction {
    private Printer myPrinter;
    private Copier myCopier;
    private Scanner myScanner;
    private Fax myFax;

    public void copy() {
        myCopier.copy();
    }
    public void transmitScanned() {
        myScanner.transmit();
    }
    public void sendFax() {
        myFax.transmit();
    }
    ...
}
```

This technique is called forwarding. The forwarding methods do not actually implement the functionality, they just forward the call and parameters to another object.

# 15.6 A Peek at Generics

This is a good place to mention an advanced feature of Java: generics. Generic classes, interfaces, methods, and constructors help java programmers solve a kind of problem that often arises in practical implementations of data structures like the stack.

The Node class used in the Stack example earlier in this chapter had a lot in common with the ConsCell class from Chapter 13. In fact, they are nearly identical classes for linked-list elements. They both store an item and a link to the next element. There is just one critical difference: the type of the item. ConsCell stored an int item, while Node stored a String. Do you feel that an object-oriented programming language should offer some convenient way to have one class serve both purposes? Many people do. Recall that we saw how ML uses type variables to solve this problem. In ML, you can write: