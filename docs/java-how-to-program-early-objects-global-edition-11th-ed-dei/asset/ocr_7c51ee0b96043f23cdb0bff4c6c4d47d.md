```
22 this.minute = minute; // set "this" object's minute
23 this.second = second; // set "this" object's second
24 }
25 
26 // use explicit and implicit "this" to call toUniversalString
27 public String buildString() {
28 return String.format("%2$s: %3$s:%4$s: %5$s",
29 "this.toUniversalString(): ", this.toUniversalString(),
30 "toUniversalString(): ", toUniversalString());
31 }
32 
33 // convert to String in universal-time format (HH:MM:SS)
34 public String toUniversalString() {
35 // "this" is not required here to access instance variables,
36 // because method does not have local variables with same
37 // names as instance variables
38 return String.format("%02d:%02d:%02d:",
39 this.hour, this.minute, this.second);
40 }
41 }
```

this.toUniversalString(): 15:30:19
toUniversalString(): 15:30:19

Fig. 8.4 | this used implicitly and explicitly to refer to members of an object. (Part 2 of 2)

Class SimpleTime (lines 12–41) declares three private instance variables—hour, minute and second (lines 13–15). The class's constructor (lines 20–24) receives three int arguments to initialize a SimpleTime object. Once again, we use parameter names for the constructor that are identical to the class's instance-variable names (lines 13–15), so we use the this reference to refer to the instance variables in lines 21–23.

> **Error-Prevention Tip 8.1**
> Most IDEs will issue a warning if you say x = x; instead of this.x = x;. The statement x = x; is often called a no-op (no operation).

Method buildString (lines 27–31) returns a String created by a statement that uses the this reference explicitly and implicitly. Line 29 uses it explicitly to call method toUniversalString. Line 30 uses it implicitly to call the same method. Both lines perform the same task. You typically will not use this explicitly to reference other methods within the current object. Also, line 39 in method toUniversalString explicitly uses the this reference to access each instance variable. This is not necessary here, because the method does not have any local variables that shadow the instance variables of the class.

> **Performance Tip 8.1**
> There's only one copy of each method per class—every object of the class shares the method's code. Each object, on the other hand, has its own copy of the class's instance variables. The class's non-static methods implicitly use this to determine the specific object of the class to manipulate.