![](bbox=[0.406, 0.095, 0.594, 0.342])

Figure 8.25: Solution Explorer Showing Generated Proxy Files

The one class that we do not want to delete should be easy to find. It inherits from SoapHttpClientProtocol, should be the first class in the code file, and should have a name that ends with SyncService. So, open Reference.cs and look for the following line of code:

```
public partial class CustCacheSyncService
```

We delete all other classes and add the following using statement at the top of the file:

```
using Microsoft.Synchronization.Data;
```

We do not need to add references to the Microsoft.Synchronization libraries, for the Configure Data Synchronization Wizard has already done that for us. When it comes to dealing directly with Visual Studio, its templates, and its wizards, we are done. What is left for us to do is write the functionality of our application.

We'll add just enough functionality so that we can walk through the following scenario.

+   1. Synchronize data with the server.
+   2. Make some nonconflicting changes at the device and on the server.
+   3. Synchronize data with the server.
+   4. Make some conflicting changes at the device and on the server.
+   5. Synchronize data with the server.
+   6. After each synchronization, examine results, data, and errors.