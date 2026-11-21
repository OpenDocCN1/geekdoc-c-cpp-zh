# # USE AUTHENTICATION

GET READY. To use authentication, perform the following steps:

+   1. Create a new project based on the Console Application template. Name the project as GetWindowsIdentity. Name the project's solution as Lesson06.

+   2. In the Program class, add the following using directive:
+   using System.Security.Principal;

3. Modify the code inside the Main method as follows:

```
static void Main(string[] args)
{
    AppDomain.CurrentDomain.SetPrincipalPolicy(
        PrincipalPolicy.WindowsPrincipal);
    // Once the Principal Policy is set to
    // WindowsPrincipal the WindowsIdentity is available
    WindowsIdentity identity =
        WindowsIdentity.GetCurrent();
    Console.WriteLine("Windows Principal: {0}",
        identity.Name);
    Console.WriteLine("Authentication Type: {0}",
        identity.AuthenticationType);
    Console.WriteLine("Is Authenticated? {0}",
        identity.IsAuthenticated);
    Console.WriteLine("Is Anonymous? {0}",
        identity.IsAnonymous);
    Console.WriteLine("Is Guest? {0}",
        identity.IsGuest);
    Console.WriteLine("Is System? {0}",
        identity.IsSystem);
}
```

+   4. Click Project > Set as StartUp Project to set the project as the startup project.

+   5. Build and run the program (press Ctrl+F5) and review the messages in the console window (see Figure 6-1).

Figure 6-1
Using authentication

![](bbox=[0.262, 0.642, 0.942, 0.842])

The code in this exercise first uses the SetPrincipalPolicy method to tell the CLR that the WindowsPrincipal principal policy is in use. Next, the program gets the current windows identity and accesses several properties associated with it, including whether the user is authenticated or not.