there are no blocking methods that wait until adding values succeeds. Instead, TryXXX methods can be used where it's necessary to verify if adding or updating the value succeeded. If another thread were updating a value at the same time, updates can fail. The implementation makes use of TryGetValue to check if an item is already in the dictionary, TryUpdate to update a value, and TryAdd to add a value (code file PipelineSample/ConcurrentDictionaryExtensions.cs):

```
using System.Collections.Concurrent;

namespace Wrox.ProCSharp.Collections
{
   public static class ConcurrentDictionaryExtension
   {
      public static void AddOrIncrementValue(
         this ConcurrentDictionary<string, int> dict, string key)
      {
         bool success = false;
         while (!success)
         {
            int value;
            if (dict.TryGetValue(key, out value))
            {
               if (dict.TryUpdate(key, value + 1, value))
               {
                  success = true;
               }
            }
            else
            {
               if (dict.TryAdd(key, 1))
               {
                  success = true;
               }
            }
         }
      }
   }
}
```

> NOTE Extension methods are explained in Chapter 3, “Objects and Types.”

Running the application with the first three stages, you’ll see output like the following, with one where the stages operate interleaved:

+   stage 3: added get
+   stage 3: added set
+   stage 3: added public
+   stage 3: added int
+   stage 3: added Wins
+   stage 2: added public static class Pipeline
+   stage 2: added {
+   stage 2: added public static Task ReadFil
+   stage 2: added {
+   stage 2: added return Task.Run(() =>