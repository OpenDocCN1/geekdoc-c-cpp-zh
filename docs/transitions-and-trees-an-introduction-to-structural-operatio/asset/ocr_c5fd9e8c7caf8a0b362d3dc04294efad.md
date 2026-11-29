```
var x:= 3;
var y:= 2;
var w:= 45;

class tiny is
  var z is x+3;
  method increase is
    y:= x+y;
    z:= z*y

end;

object increaser:= new tiny;

v:= (new tiny).z
call tiny.increase;
w:= w + increaser.z
```

Figure 9.2 A Coat program example

The body of the program first assigns a new value to the global variable w. This is done by dynamically creating a new instance of the class tiny and then using the value of the z, found in this dynamically created object. In the second line of the program body, the method increase is called for the object tiny. Finally, w is again assigned a new value, this time by adding the value of the instance z in the increaser object.

# **Problem 9.4** What is the final value of w? And of y?

# **9.3.2 Environments and stores**

In the semantics that follows, we extend the environment-store model so that object names are bound to locations. A location will then contain information about the bindings found within the object.

In the extended model, we follow the standard practice of keeping track of the bindings of variables, objects and methods by means of environments. Variables are bound to locations, just as before, so therefore the set of variable environments is again given by

```
EnvV = Var -> Loc.
```

As before, we assume a special next-pointer and a function new : Loc -> Loc that returns a successor location. However, we cannot associate the next-pointer with a variable environment, since object declarations can also