Add the file quotes.txt to the project items, and set the property Copy to Output Directory to Copy if newer.

Here is the code for the Client application:

```
using System;
namespace Wrox.ProCSharp.Assemblies
{
    class Program
    {
        static void Main()
        {
            var quotes = new SharedDemo("Quotes.txt");
            for (int i = 0; i < 3; i++)
            {
                Console.WriteLine(quotes.GetQuoteOfTheDay());
                Console.WriteLine();
            }
        }
    }
}
```

Looking at the manifest in the client assembly using ildasm (see Figure 18-13), you can see the reference to the shared assembly SharedDemo: assembly extern SharedDemo. Part of this reference information is the version number, discussed next, and the token of the public key.

The token of the public key can also be seen within the shared assembly using the strong name utility: sn -T shows the token of the public key in the assembly, and sn -Tp shows the token and the public key. Pay attention to the use of the uppercase T!

The result of your program with a sample quotes file is shown here:

> > "We don't like their sound. And guitar music is on the way out." – Decca Recording, Co., in rejecting the Beatles, 1962
> 
> > "The ordinary 'horseless carriage' is at present a luxury for the wealthy; and although its price will probably fall in the future, it will never come into as common use as the bicycle." – The Literary Digest, 1899
> 
> > "Landing and moving around the moon offers so many serious problems for human beings that it may take science another 200 years to lick them," Lord Kelvin (1824-1907)

![](bbox=[0.52, 0.4, 0.93, 0.62])

# Delayed Signing of Assemblies

The private key of a company should be safely stored. Most companies don't give all developers access to the private key; only a few security people have it. That's why the signature of an assembly can be added at a late date, such as before distribution. When the assembly attribute AssemblyDelaySign is set to true, no signature is stored in the assembly, but enough free space is reserved so that it can be added later. Without using a key, you cannot test the assembly and install it in the GAC; however, you can use a temporary key for testing purposes, and replace this key with the real company key later.