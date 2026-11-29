
## LISTING 10-4: Program.cs File of DynamicObjectDemo

```
using System;

namespace DynamicObjectDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            dynamic env = new DynamicEnvironment(ignoreMissingProperty: true);
            Console.WriteLine(env.Path);
            Console.WriteLine(env.Temp);
            Console.WriteLine(env.NonExisting ?? "<null>");
        }
    }
}
```

Code file [Program.cs] available for download at Wrox.com

This program runs as expected. Because there is no environment variable with name NonExisting, the third output line will be “<null>”. Set the ignoreMissingProperty value to false to ask DynamicEnvironment to raise an exception when an unknown property is used. Running the program now will raise a RuntimeBinderException (shown in Figure 10-6) telling you that NonExisting property could not be resolved.

![](img/82380937858cf194794c233587bd3c1e_452_0.png)

## FIGURE 10-6: RuntimeBinderException raised

> This example is very simple, and not really robust. For example, it cannot resolve USERNAME or MACHINENAME, because those are not available through the Environment.GetEnvironmentVariable method. Play with this example and try to make it more useful by extending it with the missing features!

## Type Equivalence

.NET 4 has greatly improved COM interoperability. From the CLR’s point of view, the most important feature is type equivalence. It is required to deploy applications without deploying PIAs for the COM components with which the application cooperates. This feature is implemented at the CLR level and, in addition to the support for “No-PIA Deployment,” it also provides the capability for you to create applications with loose type-coupling and version resiliency.

To interoperate with a certain COM interface, you must use a .NET type wrapping the functionality of that interface. Building these wrapper types manually is very laborious, especially when you have hundreds of COM interfaces (for example, in the case of using the Microsoft Office automation model). PIAs are .NET assemblies generated from COM interfaces to facilitate strongly typed interoperability. For large object models, the related PIAs are large as well, so these assemblies can easily bloat the size of your application. They can also cause versioning issues when they are distributed independently of your application.

The No-PIA feature allows you to continue to use PIAs at design time without having them around at run-time. Instead, the C# compiler will append the small part of the PIA that a program actually uses directly to its assembly. At run-time, the PIA does not have to be loaded.

## No-PIA Example Featuring Type Equivalence

Let’s create a simple example to help understand the concept of type equivalence. This application will create a Word document and insert some text and a table into it.

Start Visual Studio 2010 and create a new C# Console Application project with the name TypeEquivalenceDemo. Add a new C# Class Library project with the name WordHelper to the solution, and a reference to this project from TypeEquivalenceDemo.

This example will use Word automation, so you must add a reference for the Microsoft.Office.Interop.Word interoperability assembly (PIA) for Word to both projects. When using the Add Reference dialog, you may see more instances of this assembly. Select one with the version number 12.0.0.0. When you select the referenced assembly in Solution Explorer, you can see its Embed Interop Types property set to true, as shown in Figure 10-7.

![](img/82380937858cf194794c233587bd3c1e_453_0.png)

## FIGURE 10-7: Embed Interop Types is set to True

This property value is the key to using the No-PIA feature. During build time, the compiler examines the Microsoft.Office.Interop.Word assembly, collects all types directly or indirectly touched by the callers, and bakes them into the application assemblies.

Rename the Class1.cs in WordHelper to TableHelper.cs and copy the code in Listing 10-5 into this file.

## LISTING 10-5: TableHelper.cs

```
using System;
using Word = Microsoft.Office.Interop.Word;

namespace WordHelper
{
    public static class TableHelper
    {
        public static void InsertTable(Word.Application wordApp, int rows, int columns)
        {
            wordApp.ActiveDocument.Tables.Add(
                Range: wordApp.Selection.Range,
                NumRows: rows,
                NumColumns: columns,
                DefaultTableBehavior: Word.WdDefaultTableBehavior.wdWord9TableBehavior,
                AutoFitBehavior: Word.WdAutoFitBehavior.wdAutoFitFixed);
        }

        public static Type WordType
        {
            get { return typeof(Word.Application); }
        }
    }
}
```

Code file [TableHelper.cs] available for download at Wrox.com

Change the content of the Program.cs file in the TypeEquivalenceDemo project to the one you see in Listing 10-6.

## LISTING 10-6: Program.cs

```
using System;
using WordHelper;
using Word = Microsoft.Office.Interop.Word;

namespace TypeEquivalenceDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            var word = new Word.Application();
            word.Visible = true;
            word.Documents.Add();
            word.Selection.TypeText(Text: "This is a table");
            TableHelper.InsertTable(word, 3, 2);
            Console.WriteLine("Equality: {0}",
                typeof(Word.Application) == TableHelper.WordType);
            Console.WriteLine("Equivalence: {0}",
                typeof(Word.Application).IsEquivalentTo(TableHelper.WordType));
        }
    }
}
```

Code file [Program.cs] available for download at Wrox.com

When you run this application, it does exactly what you assume according to the source code — it creates a Word document and inserts the “This is a table” text, followed by a table of three rows and two columns. The interesting thing is how this task is done. Because of the No-PIA mode, a few types are added to both the TypeEquivalenceDemo and WordHelper assemblies representing Word interoperability types in the Microsoft.Office.Interop.Word assembly. Such a type is Word.Application.

But, if there are two Word.Application type declarations (created by the compiler) in two separate assemblies, the .NET Framework Common Type System handles them as separate, unrelated types. In this case, how do you pass a Word.Application instance defined in the TypeEquivalenceDemo assembly when calling TableHelper.InsertTable that is defined in the WordHelper assembly and expecting a Word.Application type also defined there?

## Equivalence Instead of Equality

Accomplishing the aforementioned task would not be possible in any CLR prior to CLR 4.0. But, it’s available in CLR 4.0, because of the type equivalence feature. Behind the scenes, you can run the following line of code:

```
TableHelper.InsertTable(word, 3, 2);
```

This results in the following code compiling:

```
TableHelper.InsertTable((Word.Application)word, 3, 2);
```

In this code, the Word.Application cast uses the type generated in the WordHelper assembly. The type equivalence feature means that the CLR is able to successfully carry out the specified cast.

The last two statements of the Main method in Listing 10-6 compare the two Word.Application types for equality (using the “equals” operator) and for equivalence (using the Type.IsEquivalentTo method). The first comparison results in false, and the second results in true, as shown in Figure 10-8.

![](img/82380937858cf194794c233587bd3c1e_455_0.png)

## FIGURE 10-8: Results of equality comparisons

## Equivalence in the CLR

As discussed previously, CLR 4.0 supports embedding type information for COM types directly into managed assemblies, instead of obtaining that type information from interoperability assemblies. The compiler generates concise code, and the embedded type information includes only the types and members that are actually used by the managed assembly. Because of this behavior, two assemblies might have very different views of the same COM type. Each assembly has a different System.Type object to represent its view of what COM type.

From the CLR's perspective, type equivalence means a COM object that is passed from one assembly to another can be cast to the appropriate managed type in the receiving assembly.

The CLR supports equivalence only for COM types, and, as a limitation, only for interfaces, structures, enumerations, and delegates. So, classes are not subject to this behavior. Two COM types are taken into account as equivalent ones, where the following criteria are met:

- The types are both interfaces or both structures or both enumerations or both delegates.
- Both types are COM import types.
- If they are interfaces, they should be decorated with the ComImportAttribute and GuidAttribute attributes.
- The assemblies in which they are defined (that are generally two separate ones) have either the ImportedFromTypeLibAttribute or the PrimaryInteropAssemblyAttribute attribute.
- The GuidAttribute values of these types are equal.

During the build process, the compiler detects if a type is used in a context where type equivalence is assumed. In this case, it checks if the criteria are met. In cases when there are issues, the compiler raises appropriate error messages.

The compiler decorates the compiled type declarations with the TypeIdentifierAttribute and the CompilerGeneratedAttribute attributes.

> As of this writing, the Beta 2 version of the .NET Framework and Visual Studio 2010 are available. There are some contradictions between the MSDN documentation and the real operation of type equivalence, mainly about the role of the TypeIdentifierAttribute. The criteria described previously is subject to change. Check the current MSDN documentation for “Type Equivalence and Embedded Interop Types.”

## PARALLEL COMPUTING

In the last 15 years, computer CPUs evolved quite fast, and, according to Moore's law, their computing capacity was doubled every 18 months. This was especially eye-catching for graphics cards and GPUs, where the performance improvements exceeded even Moore's law. For a long time,
