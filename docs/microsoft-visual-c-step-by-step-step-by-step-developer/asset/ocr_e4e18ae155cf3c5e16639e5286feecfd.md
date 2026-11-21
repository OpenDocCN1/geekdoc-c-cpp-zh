+   9. Start the solution without debugging. Verify that the results look like this:
+   
+   Enrollment ( StudentID = 1, CourseName = Physics, DateEnrolled = 20/07/2021 }
+   Enrollment ( StudentID = 1, CourseName = Chemistry, DateEnrolled = 20/07/2021 }
+   Enrollment ( StudentID = 1, CourseName = Physics, DateEnrolled = 20/07/2021 }
+   Enrollment ( StudentID = 2, CourseName = Physics, DateEnrolled = 20/07/2021 }
+   False
+   True
+   False
+   
+   The comparisons show that Enrollments [0] matches Enrollments [2], but not Enrollments [1] or Enrollments [3]. Remember that records are value types, so the comparison is based on the contents of the records. They are not the same physical record.

+   10. Return to Visual Studio.

+   11. To test the immutability of these records, add the following statement to the dowork method:
+   
+   static void doWork()
+   {
+       ...
+       Enrollments[0].DateEnrolled = new DateOnly(2021, 08, 15);
+   }

+   12. On the Build menu, select Rebuild Solution. The build should fail with the message:
+   
+   Init-only property or indexer 'Enrollment.DateEnrolled' can only be assigned in an object initializer, or on 'this' or 'base' in an instance constructor or an 'init' accessor.

+   13. Delete the statement and rebuild the project. It should build successfully again.

# Summary

In this chapter, you saw how to create and use properties to provide controlled access to data in an object. You also saw how to create automatic properties and how to use properties when initializing objects. Finally, you learned how to use init-only properties with records to create immutable value types.

+   If you want to continue to the next chapter, keep Visual Studio 2022 running and turn to Chapter 16, “Handling binary data and using indexers.”

+   If you want to exit Visual Studio 2022 now, on the File menu, select Exit. If you see a Save dialog, select Yes and save the project.