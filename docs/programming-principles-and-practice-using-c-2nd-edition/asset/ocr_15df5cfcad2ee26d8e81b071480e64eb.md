```
greek_gods = insert(greek_gods,new Link("Mars"));
greek_gods = insert(greek_gods,new Link("Poseidon")));
```

"Unfortunately," we made a couple of mistakes: Zeus is a Greek god, rather than a Norse god, and the Greek god of war is Ares, not Mars (Mars is his Latin/Roman name). We can fix that:

```
Link* p = find(greek_gods, "Mars");
if (p) p->value = "Ares";
```

Note how we were cautious about find() returning a nullptr. We think that we know that it wasn't happening in this case (after all, we just inserted Mars into greek_gods), but in a real example someone might change that code. Similarly, we can move Zeus into his correct Pantheon:

```
Link* p = find(norse_gods,"Zeus");
if (p) {
 erase(p);
 insert(greek_gods,p);
 }
```

Did you notice the bug? It's quite subtle (unless you are used to working directly with links). What if the Link we erase() is the one pointed to by norse_gods? Again, that doesn't actually happen here, but to write good, maintainable code, we have to take that possibility into account:

```
Link* p = find(norse_gods, "Zeus");
if (p) {
 if (p==norse_gods) norse_gods = p->succ;
 erase(p);
 greek_gods = insert(greek_gods,p);
 }
```

While we were at it, we also corrected the second bug: when we insert Zeus before the first Greek god, we need to make greek_gods point to Zeus's Link. Pointers are extremely useful and flexible, but subtle. Finally, let's print out those lists:

```
void print_all(Link* p)
{
 cout << "<" << ";
 while (p) {
```