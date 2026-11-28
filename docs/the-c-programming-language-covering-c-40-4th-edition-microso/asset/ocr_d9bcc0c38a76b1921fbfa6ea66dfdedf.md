it is possible to invoke the Choose method without explicitly specifying a type argument:

```
int i = Chooser.Choose(5, 213); // Calls Choose<int>
string s = Chooser.Choose("foo", "bar"); // Calls Choose<string>
```

Through type inference, the type arguments int and string are determined from the arguments to the method.

> > **JON SKEET** On occasion, I have attempted to work through the type inference algorithm for specific cases that have not behaved as I expected. I've nearly always regretted it, coming out of the process more confused than before. It feels somewhat like entering a labyrinth, hoping to find the treasure (appropriate type arguments) in the center, but usually encountering a minotaur on the way. I am in awe of those who can not only navigate through the algorithm, but also implement it in a compiler.

> > **CHRIS SELLS** If understanding your code feels like navigating a labyrinth, you're doing something wrong.

Type inference occurs as part of the binding-time processing of a method invocation (§7.6.5.1) and takes place before the overload resolution step of the invocation. When a particular method group is specified in a method invocation, and no type arguments are specified as part of the method invocation, type inference is applied to each generic method in the method group. If type inference succeeds, then the inferred type arguments are used to determine the types of arguments for subsequent overload resolution. If overload resolution chooses a generic method as the one to invoke, then the inferred type arguments are used as the actual type arguments for the invocation. If type inference for a particular method fails, that method does not participate in overload resolution. The failure of type inference, in and of itself, does not cause a binding-time error. However, it often leads to a binding-time error when overload resolution then fails to find any applicable methods.

> > **ERIC LIPPERT** The type inference algorithm is not guaranteed to produce an applicable candidate. (Of course, overload resolution will weed out the nonapplicable candidates.) The type inference algorithm is designed to answer one question: Given only the arguments and the formal parameter types, what is the best possible type argument that can be inferred for each type parameter? If the best possible inference produces an inapplicable candidate, then we do not backtrack and try to guess what the user “really” meant so that inference can choose a different value.