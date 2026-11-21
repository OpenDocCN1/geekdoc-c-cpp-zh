+   4. Set the project as the startup project.
+   5. Build and run the program (press Ctrl+F5) and then review the output in the console window.

The output of this program displays a message indicating whether the logged on user is a member of the built-in administrator role.

There are times when the focus of authorization is more about requiring membership in a particular role before a task can be allowed. To help with these cases, there is an alternative way to manage authorization by performing security checking with the PrincipalPermission class. The PrincipalPermission.Demand method checks at runtime if the current security principal matches the one specified by current permission. If the current principal does not pass the security check, a SecurityException is raised. If no SecurityException is thrown, the demand for the security permission succeeds.

The following exercise shows you how to use the PrincipalPermission class to implement authorization.

# USE THE PRINCIPALPERMISSION CLASS TO IMPLEMENT AUTHORIZATION

GET READY. To use the PrincipalPermission class to implement authorization, perform the following steps:

+   1. Create a new project based on the Console Application template. Name the project as UsingPrincipalPermission.

+   2. In the Program.cs file, add the code for the following using directive:
+   using System.Security.Principal;
+   using System.Security.Permissions;

+   3. Modify the code inside the Program class as follows:
+   static void Main(string[] args)
+   {
+       AppDomain.CurrentDomain.SetPrincipalPolicy(
+           PrincipalPolicy.WindowsPrincipal);
+   
+       string roleName = "BUILTIN\\Administrators";
+   
+       PrincipalPermission pp = new
+           PrincipalPermission(null, roleName);
+       try
+       {
+           pp.Demand();
+           Console.WriteLine(
+               "You are in the {0} role",
+               roleName);
+       }
+       catch (Exception ex)
+       {
+           Console.WriteLine("Exception: {0}",
+               ex.Message);
+       }
+   }

+   4. Set the project as the startup project.
+   5. Build and run the program (press Ctrl+F5) and then review the output in the console window.