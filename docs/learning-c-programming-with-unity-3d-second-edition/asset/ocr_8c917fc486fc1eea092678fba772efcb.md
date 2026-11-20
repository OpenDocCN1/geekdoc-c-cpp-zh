The flexibility of C# really begins to show when we start to use lambdas mixed in with other function types with Linq.

```
/* This picks out monsters with HP above 9
 * then lists them out.
 */
var strongMonsters = monsters.Where
(
    monster =>
    monster.HP > 9
);
string log = "Strong Monsters: \n";
int n = 1;
foreach (Monster m in strongMonsters)
{
    log += n++ + ") " + m.Name + " " + m.HP + "\n";
}
Debug.Log(log);
```

We can continue to explore many different variations of the same thing with the Monsters Linq experiment.

```
/* This picks out monsters with HP above 9
 * then lists them out. This and the above
 * statements are equivalent. The only difference
 * is the syntax and use of keywords in place
 * of anonymous lambda like syntax.
 */
var strongMonsters = from monster in monsters
    where monster.HP > 9
    select monster;

string log = "Strong Monsters: \n";
int n = 1;
foreach (Monster m in strongMonsters)
{
    log += n++ + ") " + m.Name + " " + m.HP + "\n";
}
Debug.Log(log);
```

One of the most important lessons here is the use of a local lambda and LINQ allow for capturing local variables.