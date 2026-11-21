![](bbox=[0.28, 0.07, 0.72, 0.25])

# Figure 1.20 : Different Display depending on version numbers

> Note : Source code is provided in "versioning" folder. But as you compile the DLL's different publicToken numbers are created so you need to run the sn.exe in your machine and change the token number accordingly in the “App.config” file.

# (A) What is CodeDom?

“CodeDom” is an object model which represents actually a source code. It is designed to be language independent - once you create a “CodeDom” hierarchy for a program we can then generate the source code in any .NET compliant language. So let’s try to do something real practical and simple to just get a feel of how powerful “CodeDom” is.

> Note : You can get the source code in CD in “CodeDom” folder.

We will try to generate the following code below. The below code which will be generated does not do anything special buy just displays a hello message and waits for the key to be pressed.

```
namespace InterviewQuestions
{
    using System;
    public class EntryPoint
    {
        public static void Main()
        {
            System.Console.WriteLine("Hello from Interview Question series") ;
            System.Console.ReadLine() ;
        }
    }
}
```

The “Codedom” folder in the CD has one “GenerateCode” method which returns “CodeCompleUnit” object. “CodeDom” is nothing but a full DOM model where every object in the structure represents a code unit. I have put comments the code so that the code is self understandable. I have commented