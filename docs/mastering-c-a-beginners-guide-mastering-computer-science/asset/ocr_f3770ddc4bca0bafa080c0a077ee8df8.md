At the same time, with an interface, the derived type still can inherit from another type, and interfaces are more straightforward than abstract classes. Take a look at the following example:12

```
using System;
namespace oops
{
    // interface
    public interface xyz
    {
        void methodA();
        void methodB();
    }

    // interface method implementation
    class test : xyz
    {
        public void methodA()
        {
            Console.WriteLine("methodA");
        }
        public void methodB()
        {
            Console.WriteLine("methodB");
        }
    }
    class interfaceDemo
    {
```

12 https://www.c-sharpcorner.com/UploadFile/84c85b/object-oriented-programming-using-C-Sharp-net/, C-sharpcorner