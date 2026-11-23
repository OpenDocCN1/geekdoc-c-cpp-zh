```
writer.Close();
}
catch (SecurityException)
{
    accessAllowed = false;
}
return accessAllowed;
}
}
```

The hosting application where the Sandbox API is used in the project AppDomainHost, a simple C# console application. The Sandbox API is an overload of the AppDomain.CreateDomain method that creates a new app-domain in a sandbox. This method requires four parameters, including the name of a new app-domain, the evidence that is taken from the current app-domain, the AppDomainSetup information, and a permission set. The permission set that is created only contains SecurityPermission with the flag SecurityPermissionFlag.Execution so that the code is allowed to execute—nothing more. In the new sandboxed app-domain, the object of type DemandPermissions in the assembly DemandPermission is instantiated.

Calling across app-domains requires .NET Remoting. That's why the class RequirePermissionsDemo needs to derive from the base class MarshalByRefObject. Unwrapping the returned ObjectHandle returns a transparent proxy to the object in the other app-domain to invoke the method RequireFilePermissions (code file AppDomainHost/Program.cs):

```
using System;
using System.Runtime.Remoting;
using System.Security;
using System.Security.Permissions;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            var permSet = new PermissionSet(PermissionState.None);
            permSet.AddPermission(new SecurityPermission(
                SecurityPermissionFlag.Execution));

            AppDomainSetup setup = AppDomain.CurrentDomain.SetupInformation;
            AppDomain newDomain = AppDomain.CreateDomain("Sandboxed domain",
                AppDomain.CurrentDomain.Evidence, setup, permSet);
            ObjectHandle oh = new Domain.CreateInstance(
                "RequireFilePermissionsDemo",
                "Wrox.ProCSharp.Security.RequirePermissionsDemo");
            object obj = oh.Unwrap();

            var io = as RequirePermissionsDemo;
            string path = @"c:\temp\file.txt";
            Console.WriteLine("has {0}permissions to write to {1}",
                io.RequireFilePermissions(path) ? null : "not ", path);
        }
    }
}
```

After running the application, you can see from the result that the called assembly doesn't have the necessary permissions to create the file. If you add the FileIOPermissionSet to the permission set of the created app-domain as shown in the following code change, writing the file succeeds