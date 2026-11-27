```
Class lever(leverPosition;
  private senseLeverUp(),
  private senseLeverDown() )
Class dial(dialPosition:
  private senseDialUp(),
  private senseDialDown()
  getDialPosition() )
Class wiper(wiperSpeed:
  setWiperSpeed(newSpeed) )
```

A third choice might be to make the wiper the main program (as in the first choice), but use a Has relation to the lever and dial classes. With this choice, the wiper class uses the sense operations of the lever and dial classes to detect physical events. This forces the wiper class to be continuously active, in a polling sense, so that asynchronous events at the lever and dial can be observed.

Consider these three choices from the standpoint of composition and encapsulation. The first choice (cleverly named because it is the best) has very little coupling among the classes. This maximizes the potential of the classes to be reused (i.e., composed in unforeseen ways). For example, a cheaper windshield wiper might omit the dial altogether, and an expensive windshield wiper might replace the three-position dial with a “continuous” dial. Similar changes might be made to the lever. In the other two choices, the increased coupling among the classes reduces their ability to be composed. This is our conclusion: Doing a good job at encapsulation results in classes that can more easily be composed (and thus reused) and tested.

# 16.3 Implications of Inheritance

Although the choice of classes as units seems natural, the role of inheritance complicates this choice. If a given class inherits attributes and/or operations from super classes, the stand-alone compilation criterion of a unit is sacrificed. Binder suggests “flattened classes” as an answer (Binder, 1996). A flattened class is an original class expanded to include all the attributes and operations it inherits. Flattened classes are mildly analogous to the fully flattened data flow diagrams of structured analysis. (Notice that flattened classes are complicated by multiple inheritance, and really complicated by selective and multiple selective inheritance.) Unit testing on a flattened class solves the inheritance problem, but it raises another. A flattened class will not be part of a final system, so some uncertainty remains. Also, the methods in a flattened class might not be sufficient to test the class. The next work-around is to add special-purpose test methods. This facilitates class-as-unit testing but raises a final problem: a class with test methods is not (or should not be) part of the delivered system. This is perfectly analogous to the question of testing original or instrumented code in traditional software. Some ambiguity is also introduced: the test methods can also be faulty. What if a test method falsely reports a fault? This leads to an unending chain of methods testing other methods, very much like the attempt to provide external proofs of consistency of a formal system.