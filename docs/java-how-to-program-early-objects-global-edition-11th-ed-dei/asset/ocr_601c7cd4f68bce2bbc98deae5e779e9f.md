Java development, rather than building your own date and time classes, you'll typically re-use the ones provided by the Java API. Though Java has always had classes for manipulating dates and times, Java SE 8 introduced a new Date/Time API—defined by the classes in the package java.time. Applications built with Java SE 8 should use the Date/Time API's capabilities, rather than those in earlier Java versions. The new API fixes various issues with the older classes and provides more robust, easier-to-use capabilities for manipulating dates, times, time zones, calendars and more. We use some Date/Time API features in Chapter 23. You can learn more about the Date/Time API's classes at:

http://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html

# 8.3 Controlling Access to Members

The access modifiers public and private control access to a class's variables and methods. In Chapter 9, we'll introduce the additional access modifier protected. The primary purpose of public methods is to present to the class's clients a view of the services the class provides (i.e., the class's public interface). Clients need not be concerned with how the class accomplishes its tasks. For this reason, the class's private variables and private methods (i.e., its implementation details) are not accessible to its clients.

Figure 8.3 demonstrates that private class members are not accessible outside the class. Lines 7–9 attempt to access the private instance variables hour, minute and second of the Time1 object time. When this program is compiled, the compiler generates error messages that these private members are not accessible. This program assumes that the Time1 class from Fig. 8.1 is used.

```
// Fig. 8.3: MemberAccessTest.java
// Private members of class Time1 are not accessible.
public class MemberAccessTest {
   public static void main(String[] args) {
      Time1 time = new Time1(); // create and initialize Time1 object

      time.hour = 7; // error: hour has private access in Time1
      time.minute = 15; // error: minute has private access in Time1
      time.second = 30; // error: second has private access in Time1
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