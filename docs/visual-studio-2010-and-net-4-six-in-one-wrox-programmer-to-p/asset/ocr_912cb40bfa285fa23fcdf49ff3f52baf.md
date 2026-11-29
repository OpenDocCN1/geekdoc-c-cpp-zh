Now that you have properly created the proxy class, it is time to create the client that will use the proxy to consume the service.

# Creating the Service Client — The Service Consumer

Let's create a WCF service client that will use the WCF service proxy class created earlier to connect to the WCF service and invoke its exposed operations. The WCF service client simply must instantiate the WCF service proxy, and then use this instance to call the GetEmployeeList() method. The returned employee names are stored in a string list and displayed on the console.

```
using System;
namespace MyDataServiceClient
{
    class Program
    {
        static void Main()
        {
            EmployeeDataServiceClient client = new EmployeeDataServiceClient();
            string[] lstEmployee = client.GetEmployeeList();
            Console.WriteLine("Displaying the Employee Names:\n");
            for (int index = 0; index < lstEmployee.Length; index++)
                Console.WriteLine(lstEmployee[index].ToString());
            Console.ReadLine();
            client.Close();
        }
    }
}
```

You must be sure that you also add all configuration items to the application configuration as output from the svcutil application. It is important to note here that, when working with the auto-generated proxy classes, specifics of the WCF implementation are not needed, and coding can be done just as in any other application.

When you execute the application, the output is similar to what is shown in Figure 9-5.

![](bbox=[0.15, 0.66, 0.68, 0.9])

FIGURE 9-5: Displaying the Employee Names