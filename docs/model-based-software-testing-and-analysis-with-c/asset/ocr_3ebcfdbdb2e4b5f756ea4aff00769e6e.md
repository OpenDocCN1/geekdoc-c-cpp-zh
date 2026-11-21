```
using System.Collections.Generic;
namespace BagImpl
{
    public class BagImpl
    {
        Dictionary<string, int> table = new Dictionary<string, int>();
        int count = 0;

        public int Lookup(string element)
        {
            int c = 0;
            table.TryGetValue(element, out c);
            return c;
        }

        public void Add(string element)
        {
            if (table.ContainsKey(element))
                table[element] += 1;
            else
                table[element] = 1;
            count += 1;
        }

        public void Delete(string element)
        {
            if (table.ContainsKey(element))
            {
                table[element] -= 1;
                count -= 1;
            }
        }

        public int Count
        {
            get
            {
                return count;
            }
        }
    }
}
```

Figure 12.1. Bag implementation.