```
// Fig. 8.12: Employee.java
// Static variable used to maintain a count of the number of
// Employee objects in memory.
public class Employee
{
   private String firstName;
   private String lastName;
   private static int count = 0; // number of Employees created

   // initialize Employee, add 1 to static count and
   // output String indicating that constructor was called
   public Employee( String first, String last )
   {
      firstName = first; // assign first
      lastName = last; // assign last

      ++count; // increment static count of employees
      System.out.printf( "Employee constructor: %s %s; count = %d\n",
         firstName, lastName, count );
   } // end Employee constructor

   // get first name
   public String getFirstName()
   {
      return firstName;
   } // end method getFirstName

   // get last name
   public String getLastName()
   {
      return lastName;
   } // end method getLastName

   // static method to get static count value
   public static int getCount()
   {
      return count;
   } // end method getCount
} // end class Employee
```

Fig. 8.12 | static variable used to maintain a count of the number of Employee objects in memory.

static method getCount (lines 36–39) returns the number of Employee objects that have been created so far. When no objects of class Employee exist, client code can access variable count by calling method getCount via the class name, as in Employee.getCount(). When objects exist, method getCount can also be called via any reference to an Employee object.

**Good Programming Practice 8.1**
Invoke every static method by using a class name and a dot (.) to emphasize that the method being called is a static method.