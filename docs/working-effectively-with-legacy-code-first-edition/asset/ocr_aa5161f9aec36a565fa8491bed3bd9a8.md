+   4. Examine all imports or file inclusions in the interface file, and see if they are necessary. Often you can remove many of them. You can Lean on the Compiler (315) to detect these. Just delete each in turn, and recompile to see if it is needed.

+   5. Make your production class implement the new interface.

+   6. Compile the production class to make sure that all method signatures in the interface are implemented.

+   7. Compile the rest of the system to find all of the places where instances of the source class were created. Replace these with creations of the new production class.

+   8. Recompile and test.

# A More Complex Example

Extract Implementer is relatively simple when the source class doesn't have any parent or child classes in its inheritance hierarchy. When it does, we have to be a little cleverer. Figure 25.2 shows ModelNode again, but in Java with a superclass and a subclass:

![](bbox=[0.25, 0.5, 0.6, 0.75])

Figure 25.2 ModelNode with superclass and subclass.

In this design, Node, ModelNode, and LinkageNode are all concrete classes. ModelNode uses protected methods from Node. It also supplies methods that are used by its subclass, LinkageNode. Extract Implementer requires a concrete class