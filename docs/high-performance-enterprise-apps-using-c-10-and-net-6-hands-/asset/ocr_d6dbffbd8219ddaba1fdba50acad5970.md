+   5. In the dialog box that appears, select Assemblies.

+   6. Scroll down to find System.Runtime.Caching.

+   7. Select the checkbox next to it to select it.

![](bbox=[0.182, 0.178, 0.882, 0.548])

# Figure 9.2: System.Runtime.Caching

+   8. Click ok.

+   9. Edit the code to look like the next code segment:

```
using System;
using System.Runtime.Caching;
namespace InMemoryCache_Ex
{
    class Program
    {
        static void Main(string[] args)
        {
            ObjectCache oCache = MemoryCache.Default;
            oCache.Add("FirstCache", " FirstValue", null);
            oCache.Add("SecondCache", 2, null);
            var cipPolicy = new CacheItemPolicy
```