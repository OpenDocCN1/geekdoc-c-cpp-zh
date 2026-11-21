These examples are superficially different, but they have one important thing in common: the caller must perform an explicit check after a call (or after a series of calls) to see whether an error occurred. Something similar can be implemented for a stack of integers by adding a private error field to the IntStack class. A new version of pop sets the flag if an attempt is made to pop an empty stack. It also needs a method to test the flag and (to support error recovery) a method to reset it.

```
/**
 * Pop the top int from this stack and return it. This
 * should be called only if the stack is not empty. If
 * called when the stack is empty, we set the error flag
 * and return an undefined value.
 * @return the popped int if stack not empty
 */
public int pop() {
    Node n = top;
    if (n == null) {
        error = true;
        return 0;
    }
    top = n.getLink();
    return n.getData();
}
```

```
/**
 * Return the error flag for this stack. The error
 * flag is set true if an empty stack is ever popped.
 * It can be reset to false by calling resetError().
 * @return the error flag
 */
public boolean getError() {
    return error;
}
```

```
/**
 * Reset the error flag. We set it to false.
 */
public void resetError() {
    error = false;
}
```

The main drawback of this style of error handling is that the caller must explicitly check for an error. To see how this looks, let's look at an example of a client.

A stack machine is a computational engine that gets its operands from a stack and returns its results to the stack. Using a stack machine s, the computation c = a+b looks like this: