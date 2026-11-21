```
top = new Node(data, top);
}
/**
 * Test whether this stack has more elements.
 * @return true if this stack is not empty
 */
public boolean hasMore() {
return (top != null);
}
/**
 * Pop the top String from this stack and return it.
 * This should be called only if the stack is not empty.
 * @return the popped String
 */
public String remove() {
Node n = top;
top = n.getLink();
return n.getData();
}
}
```

Now an object of the class Stack can be used wherever an object of the type Worklist is needed. For example:

```
Worklist w;
w = new Stack();
w.add("The plow.");
w.add("forgives ");
w.add("The cut worm ");
System.out.print(w.remove());
System.out.print(w.remove());
System.out.println(w.remove());
```

The Worklist interface makes no guarantees about the order in which items that were added are removed. But since this Worklist was implemented as a stack, this code would print "The cut worm forgives the plow." Other implementations of the Worklist interface are also possible, as you will see if you do Exercise 1.

# 15.3 Extending Classes

There is another, more complex, source of polymorphism in Java. Suppose that you want to implement a fancy version of Stack that lets you peek at the top element on the stack without popping it off. Since this is a clean addition to the functionality already provided by Stack objects, it would be a shame to have to