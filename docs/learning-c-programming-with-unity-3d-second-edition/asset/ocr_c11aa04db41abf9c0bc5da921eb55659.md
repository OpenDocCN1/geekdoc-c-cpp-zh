```
MonsterNameComparer compareNames = new MonsterNameComparer();
MonsterNameEqualityComparer nameEqualer = new MonsterNameEqualityComparer();
var distinctOrdered = monsters.OrderBy(m => m, compareNames).Distinct(nameEqualer);
string log = "using classes to compare and filter: \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);
```

To get here we had to write two classes, one to compare name equality and another to compare name ordering. We can avoid extra code by using a lambda function instead.

```
/* this uses lambdas to sort the names
 * then we filter out repeated names but ignores
 * alignments.
 */
var distinctOrdered = monsters.OrderBy(m => m.Name)
    .GroupBy(m => m.Name)
    .Select(group => group.First());
```

```
string log = "using lambda to compare and filter: \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);
```

With the function OrderBy we can arrange an array of monsters alphabetically. Follow this with GroupBy unique names are selected. The last statement .Select() uses group which is a keyword for the values inside of the Linq statement. This might seem to appear out of nowhere, and to be honest, it kind of does. But this behavior is similar to how value appears in a get set property. The .First() function on the group selects the isolated group we just created using the GroupBy() function.

```
/* this does the same name sorting and
 * also filters out repeats, but ignores
 * alignment.
 */
var distinctOrdered = from monster in monsters
    orderby monster.Name ascending
    group monster by monster.Name into uniqueNames
    select uniqueNames.First();
```

```
string log = "using linq to compare and filter \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);
```