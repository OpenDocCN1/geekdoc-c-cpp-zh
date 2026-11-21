The RefreshTime method, which formats the hours, minutes, and seconds passed as parameters into a string and then displays this string in the TextBox referenced by the display field.

+   3. The purpose of this exercise is to remove the responsibility for displaying the time from the LocalClock class, so comment out the definition of the display field:
+   
+   ```
+   class LocalClock
+   {
+       ...
+       // private TextBox display = null;
+   }
+   ```

+   4. Remove the parameter from the LocalClock constructor, and comment out the statement that sets the display field with this parameter. The amended constructor should look like this:
+   
+   ```
+   public LocalClock()
+   {
+       this.timeZoneForThisClock = TimeZoneInfo.Local;
+       // this.display = displayBox;
+   }
+   ```

+   5. Add a public delegate called DisplayTime to the LocalClock class, before the constructor. This delegate should specify a method that takes a string parameter and that returns a void. The WPF form will provide a method that matches this delegate. This method will update the time displayed on the form with the string passed in as the parameter.
+   
+   ```
+   class LocalClock
+   {
+       ...
+       public delegate void DisplayTime(string time);
+       ...
+   }
+   ```

+   6. Add a public event called LocalClockTick to the LocalClock class after the DisplayTime delegate. This event should be based on the DisplayTime delegate.
+   
+   ```
+   class LocalClock
+   {
+       ...
+       public delegate void DisplayTime(string time);
+       public event DisplayTime LocalClockTick;
+       ...
+   }
+   ```

+   7. Locate the RefreshTime method at the end of the LocalClock class. This method currently sets the Text property of the display field with a formatted string containing the current time. Change this method so that it raises the LocalClockTick event instead, and passes the formatted string as the parameter to any methods that subscribe to this event.