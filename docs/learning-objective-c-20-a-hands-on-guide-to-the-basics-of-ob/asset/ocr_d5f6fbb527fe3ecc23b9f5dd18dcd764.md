+   4. Replace the line you added in the previous exercise with the line:
+   CFRetain( ralph );
+   Rebuild and run the program. What happens? Why?

+   5. Insert the line:
+   CFRelease( ralph );
+   directly after the line :
+   CFRetain( ralph );
+   Rebuild and run the program. What happens? Why?

+   6. Remove the lines:
+   CFRetain( ralph );
+   CFRelease( ralph );
+   ralph = nil;
+   from the program. Add the __weak keyword to the declaration of the norton instance variable in Listing 15.1. Rebuild and run the program. What happens? Why?