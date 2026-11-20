```
Object.getPrototypeOf(Object.getPrototypeOf(Object.getProto
-> peOf(raph))) << null
```

This is the end of the prototype chain for our Turtle instance, and shows that all prototype chains end at the Object() constructor function. This can be seen in the diagram below:

![](bbox=[0.4, 0.26, 0.56, 0.63])

12-1. The prototype chain

# The Object Constructor

As we saw in the last example, all objects ultimately inherit from the prototype of the Object() constructor function.

When an object calls a method, the JavaScript engine will check to see if the object has that method. If it doesn't, it will check if the object's prototype has the method. If not, it will check whether the prototype's prototype has it. This continues all the way up the prototype chain, until it reaches the prototype of the Object() constructor function, from which all objects in JavaScript inherit. If the