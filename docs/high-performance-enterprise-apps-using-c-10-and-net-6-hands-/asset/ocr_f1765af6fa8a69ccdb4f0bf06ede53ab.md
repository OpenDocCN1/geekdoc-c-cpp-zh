```
}
if (LRUIndexes.ContainsKey(Pages[i]))
LRUIndexes[Pages[i]] = i;
else
LRUIndexes.Add(Pages[i], i);
}
Else //Remove least recently used page
{
if (!CurrentPages.Contains(Pages[i]))
{
int PagesInSet = int.MaxValue, CurrIndex = int.MinValue;
foreach (int j in CurrentPages)
{
int temp = j;
if (LRUIndexes [temp] < PagesInSet)
{
PagesInSet = LRUIndexes[temp];
CurrIndex = temp;
}
}
CurrentPages.Remove(CurrIndex);
LRUIndexes.Remove(CurrIndex);
CurrentPages.Add(Pages[i]);
NoofPageFaults++;
}
if (LRUIndexes.ContainsKey(Pages[i])) //Update page index
LRUIndexes[Pages[i]] = i;
else
LRUIndexes.Add(Pages[i], i);
}
}
return NoofPageFaults;
}
public static void Main(String []args)
{
int []Pages = (8, 1, 2, 3, 1, 4, 1, 5, 3, 4, 1, 4, 3);
int PageCapacity = 4;
Console.WriteLine(ObtainPageFaults(Pages,
Pages.Length, PageCapacity));
```