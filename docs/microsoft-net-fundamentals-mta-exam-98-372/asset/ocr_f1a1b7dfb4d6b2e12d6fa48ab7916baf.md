+   3. Modify the code inside the Program class as follows:

```
static void Main(string[] args)
{
    Assembly assembly =
        Assembly.GetExecutingAssembly();

    Console.WriteLine(
        "Assembly SecurityZone: {0}",
        assembly.Evidence
            .GetHostEvidence<Zone>().SecurityZone);
    Console.WriteLine(
        "Assembly SecurityRuleSet: {0}",
        assembly.SecurityRuleSet);
    Console.WriteLine(
        "Assembly IsFullyTrusted? {0}",
        assembly.IsFullyTrusted);

    Type type = typeof(Program);
    Console.WriteLine(
        "Class IsSecurityTransparent? {0}",
        type.IsSecurityTransparent);
    Console.WriteLine(
        "Class IsSecuritySafeCritical? {0}",
        type.IsSecuritySafeCritical);
    Console.WriteLine(
        "Class IsSecurityCritical? {0}",
        type.IsSecurityCritical);

    //Call a property with SecurityCriticalAttribute
    try
    {
        var permissionSet = assembly.PermissionSet;
        Console.WriteLine("Calling code with " +
            "SecurityCriticalAttribute succeeded");
    }
    catch (Exception ex)
    {
        Console.WriteLine(
            "Calling code with " +
            "SecurityCriticalAttribute failed: {0}",
            ex.Message);
    }

    Console.WriteLine(
        "Press any key to continue...");
    Console.ReadKey();
}
}
```

+   4. Set the project as the startup project.

+   5. Build and run the program (press Ctrl+F5). The program displays output similar to Figure 6-2.