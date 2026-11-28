# **158 ■ Chapter 24  Interfaces**

Interfaces are structured in a way that looks very much like a class or struct, but instead of the **class** or **struct** keyword, you will use the *interface* keyword:

```
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace AwesomeProgram
{
    public interface IFileWriter
    {
        string Extension { get; }

        void Write(string filename);
    }
}
```
```

You can also see that all of the members of our interface have no actual implementation. They look like the abstract methods that we talked about in the last chapter. But also notice that we didn't use the **abstract** keyword here. Nor do we say that it is **public** (or **private** or **protected** for that matter). All members of an interface are public and abstract by default, and cannot be altered into anything else. You cannot add a method body, nor can you use a different accessibility level.

I also want to point out that I started the name of my interface with the capital letter I. It is incredibly common in the C# world to start names of interfaces with the letter I. People do this because it makes it easy to pick out what things are interfaces, and what things are classes. Not everyone does this, and you don't need to either if you don't want, but it is fairly widespread so expect to encounter it.

# # Using Interfaces

Now we can go ahead and create classes that use this interface. For example, we might create a **TextFileWriter** class, which knows how to write to a text file. Because we want it to do the things that any **IFileWriter** can do, we'll want to signify that this class implements the *IFileWriter* interface that we just defined. This can be done like this:

```
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace AwesomeProgram
{
    public class TextFileWriter : IFileWriter
    {
        public string Extension
        {
            get { return ".txt"; }
        }

        public void Write(string filename)
        {
            // Do your file writing here...
        }
    }
}
```
```

To make a class use or *implement* an interface, we use the same notation that we used for deriving from a base class. We use the colon (":") followed by the name of the interface that we're using.