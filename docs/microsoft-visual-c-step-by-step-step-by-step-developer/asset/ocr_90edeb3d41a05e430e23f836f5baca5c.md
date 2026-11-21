![](bbox=[0.185, 0.055, 0.895, 0.445])

+   9. In the Preview Changes dialog, select **OK** to confirm the package installation. In the License Acceptance dialog, select **I Accept**.
+   
+   10. Return to the Browse tab in the NuGet Package Manager, select the **Microsoft.EntityFrameworkCore.SqlServer** package, and then select **Install** to add the package to the project.
+   
+   11. In the Preview Changes dialog, select **OK** to confirm the package installation. In the License Acceptance dialog, select **I Accept**.
+   
+   12. In Solution Explorer, right-click the **Models** folder, point to **Add**, and then select **Class**. Name the class CustomerContext.cs.
+   
+   13. In the Code and Text Editor window, replace the using directives at the top of the CustomerContext.cs file with the directive shown here:
+   using Microsoft.EntityFrameworkCore;
+   
+   14. Modify the definition of the CustomerContext class to inherit from the DbContext class.
+   public class CustomerContext : DbContext
+   {
+   }

The DbContext class is part of the Entity Framework. This class provides the necessary plumbing and other bits of code to map from a C# class to a table in a database.