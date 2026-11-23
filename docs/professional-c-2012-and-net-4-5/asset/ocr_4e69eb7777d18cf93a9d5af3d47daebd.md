```
var driver = new CodeDriver();
bool isError;
textOutput.Text = driver.CompileAndRun(textCode.Text, out isError);
if (!isError)
{
    textOutput.Background = Brushes.Red;
}
```

Now you can start the application; enter C# code in the TextBox as shown in Figure 19-8, and compile and run the code.

![](bbox=[0.51, 0.17, 0.93, 0.34])

The program as written so far has the disadvantage that every time you click the Compile and Run button, a new assembly is created and loaded, so the program always needs more and more memory. You cannot unload an assembly from the application. To unload assemblies, application domains are needed.

# APPLICATION DOMAINS

Before .NET, processes were used as isolation boundaries, with each process having its private virtual memory, an application running in one process could not write to the memory of another application and thereby crash the other application. The process was used as an isolation and security boundary between applications. With the .NET architecture, you have a new boundary for architectures: application domains. With managed IL code, the runtime can ensure that access to the memory of another application inside a single process can’t happen. Managed applications can run in a single process with multiple application domains (see Figure 19-9).

![](bbox=[0.51, 0.47, 0.93, 0.7])

An assembly is loaded into an application domain. In Figure 19-9, you can see process 4711 with two application domains. In application domain A, objects one and two are instantiated, object in assembly one, and object two in assembly two. The second application domain in process 4711 has an instance of object one. To minimize memory consumption, the code of assemblies is loaded only once into an application domain. Instance and static members are not shared among application domains. It’s not possible to directly access objects within another application domain; a proxy is needed instead. Therefore, in Figure 19-9, the object one in application domain B cannot directly access the objects one or two in application domain A without a proxy.

The AppDomain class is used to create and terminate application domains, load and unload assemblies and types, and enumerate assemblies and threads in a domain. In this section, you program a small example to see application domains in action.

First, create a C# console application called Assembly1. In the Main() method, add a Console.WriteLine() so that you can see when this method is called. In addition, add the class Demo with a constructor with two int values as arguments, which will be used to create instances with the AppDomain