
Java development, rather than building your own date and time classes, you'll typically re-use the ones provided by the Java API. Though Java has always had classes for manipulating dates and times, Java SE 8 introduced a new Date/Time API—defined by the classes in the package java.time. Applications built with Java SE 8 should use the Date/Time API's capabilities, rather than those in earlier Java versions. The new API fixes various issues with the older classes and provides more robust, easier-to-use capabilities for manipulating dates, times, time zones, calendars and more. We use some Date/Time API features in Chapter 23. You can learn more about the Date/Time API's classes at:

http://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html

## 8.3 Controlling Access to Members

The access modifiers public and private control access to a class's variables and methods. In Chapter 9, we'll introduce the additional access modifier protected. The primary purpose of public methods is to present to the class's clients a view of the services the class provides (i.e., the class's public interface). Clients need not be concerned with how the class accomplishes its tasks. For this reason, the class's private variables and private methods (i.e., its implementation details) are not accessible to its clients.

Figure 8.3 demonstrates that private class members are not accessible outside the class. Lines 7–9 attempt to access the private instance variables hour, minute and second of the Time1 object time. When this program is compiled, the compiler generates error messages that these private members are not accessible. This program assumes that the Time1 class from Fig. 8.1 is used.

```java
// Fig. 8.3: MemberAccessTest.java
// Private members of class Time1 are not accessible.
public class MemberAccessTest {
   public static void main(String[] args) {
      Time1 time = new Time1(); // create and initialize Time1 object

      time.hour = 7; // error: hour has private access in Time1
      time.minute = 15; // error: minute has private access in Time1
      time.second = 30; // error: second has private access in Time1
   }
}
```

```
MemberAccessTest.java:7: error: hour has private access in Time1
   time.hour = 7; // error: hour has private access in Time1
   ^
MemberAccessTest.java:8: error: minute has private access in Time1
   time.minute = 15; // error: minute has private access in Time1
   ^
MemberAccessTest.java:9: error: second has private access in Time1
   time.second = 30; // error: second has private access in Time1
   ^
3 errors
```

Fig. 8.3 | Private members of class Time1 are not accessible.

**Common Programming Error 8.1**
An attempt by a method that's not a member of a class to access a private member of that class generates a compilation error.

## 8.4 Referring to the Current Object's Members with the this Reference

Every object can access a reference to itself with keyword this (sometimes called the this reference). When an instance method is called for a particular object, the method's body implicitly uses keyword this to refer to the object's instance variables and other methods. This enables the class's code to know which object should be manipulated. As you'll see in Fig. 8.4, you can also use keyword this explicitly in an instance method's body. Section 8.5 shows another interesting use of keyword this. Section 8.11 explains why keyword this cannot be used in a static method.

Figure 8.4 demonstrates implicit and explicit use of the this reference. This example is the first in which we declare two classes in one file—class ThisTest is declared in lines 4–9, and class SimpleTime in lines 12–41. When you compile a .java file containing more than one class, the compiler produces a separate .class file for every class. In this case, two separate files are produced—SimpleTime.class and ThisTest.class. When one source-code (.java) file contains multiple class declarations, the compiler places the .class files in the same directory. Note also in Fig. 8.4 that only class ThisTest was declared public. A source-code file can contain only one public class—otherwise, a compilation error occurs. Non-public classes can be used only by other classes in the same package—recall from Section 2.3.5 that classes compiled into the same directory are in the same package. So, in this example, class SimpleTime can be used only by class ThisTest.

```java
1 // Fig. 8.4: ThisTest.java
2 // this used implicitly and explicitly to refer to members of an object.
3
4 public class ThisTest {
5    public static void main(String[] args) {
6       SimpleTime time = new SimpleTime(15, 30, 19);
7       System.out.println(time.buildString());
8    }
9 }
10
11 // class SimpleTime demonstrates the "this" reference
12 class SimpleTime {
13    private int hour; // 0-23
14    private int minute; // 0-59
15    private int second; // 0-59
16
17    // if the constructor uses parameter names
18    // identical to instance variable names, the "this" reference is
19    // required to distinguish between the names
20    public SimpleTime(int hour, int minute, int second) {
21       this.hour = hour; // set "this" object's hour
22       this.minute = minute; // set "this" object's minute
23       this.second = second; // set "this" object's second
24    }
25 
26    // use explicit and implicit "this" to call toUniversalString
27    public String buildString() {
28    return String.format("%2$s: %3$s:%4$s: %5$s",
29    "this.toUniversalString(): ", this.toUniversalString(),
30    "toUniversalString(): ", toUniversalString());
31    }
32 
33    // convert to String in universal-time format (HH:MM:SS)
34    public String toUniversalString() {
35    // "this" is not required here to access instance variables,
36    // because method does not have local variables with same
37    // names as instance variables
38    return String.format("%02d:%02d:%02d:",
39    this.hour, this.minute, this.second);
40    }
41 }
```

this.toUniversalString(): 15:30:19
toUniversalString(): 15:30:19

Fig. 8.4 | this used implicitly and explicitly to refer to members of an object.

Class SimpleTime (lines 12–41) declares three private instance variables—hour, minute and second (lines 13–15). The class's constructor (lines 20–24) receives three int arguments to initialize a SimpleTime object. Once again, we use parameter names for the constructor that are identical to the class's instance-variable names (lines 13–15), so we use the this reference to refer to the instance variables in lines 21–23.

> **Error-Prevention Tip 8.1**
> Most IDEs will issue a warning if you say x = x; instead of this.x = x;. The statement x = x; is often called a no-op (no operation).

Method buildString (lines 27–31) returns a String created by a statement that uses the this reference explicitly and implicitly. Line 29 uses it explicitly to call method toUniversalString. Line 30 uses it implicitly to call the same method. Both lines perform the same task. You typically will not use this explicitly to reference other methods within the current object. Also, line 39 in method toUniversalString explicitly uses the this reference to access each instance variable. This is not necessary here, because the method does not have any local variables that shadow the instance variables of the class.

> **Performance Tip 8.1**
> There's only one copy of each method per class—every object of the class shares the method's code. Each object, on the other hand, has its own copy of the class's instance variables. The class's non-static methods implicitly use this to determine the specific object of the class to manipulate.

## 8.5 Time Class Case Study: Overloaded Constructors

As you know, you can declare your own constructor to specify how objects of a class should be initialized. Next, we demonstrate a class with several overloaded constructors that enable objects of that class to be initialized in different ways. To overload constructors, simply provide multiple constructor declarations with different signatures.

**Class Time2 with Overloaded Constructors**

The Time1 class's default constructor in Fig. 8.1 initialized hour, minute and second to their default 0 values (i.e., midnight in universal time). The default constructor does not enable the class's clients to initialize the time with nonzero values. Class Time2 (Fig. 8.5) contains five overloaded constructors that provide convenient ways to initialize objects. In this program, four of the constructors invoke a fifth, which in turn ensures that the value supplied for hour is in the range 0 to 23, and the values for minute and second are each in the range 0 to 59. The compiler invokes the appropriate constructor by matching the number, types and order of the types of the arguments specified in the constructor call with the number, types and order of the types of the parameters specified in each constructor declaration. Class Time2 also provides set and get methods for each instance variable.

```java
// Fig. 8.5: Time2.java
// Time2 class declaration with overloaded constructors.

public class Time2 {
   private int hour; // 0 - 23
   private int minute; // 0 - 59
   private int second; // 0 - 59

   // Time2 no-argument constructor:
   // initializes each instance variable to zero
   public Time2() {
      this(0, 0, 0); // invoke constructor with three arguments
   }

   // Time2 constructor: hour supplied, minute and second defaulted to 0
   public Time2(int hour) {
      this(hour, 0, 0); // invoke constructor with three arguments
   }

   // Time2 constructor: hour and minute supplied, second defaulted to 0
   public Time2(int hour, int minute) {
      this(hour, minute, 0); // invoke constructor with three arguments
   }
}
