```
using System;
using System.Collections; // ArrayList is defined in here
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2; Single b = 59.77F; string c = "Hello";
            ArrayList everything = new ArrayList();
            everything.Add(a); everything.Add(b); everything.Add(c);

            List<int> intlist = new List<int>();
            List<float> floatlist = new List<float>();
            List<string> stringlist = new List<string>();

            foreach (object x in everything)
            {
                string objectClass = x.GetType().Name;
                if (objectClass == "String") stringlist.Add((string)x);
                if (objectClass == "Int32") intlist.Add((int)x);
                if (objectClass == "Single") floatlist.Add((float)x);
            }
            Console.ReadKey();
        }
    }
}
```