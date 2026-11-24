
## 17.9 POINTERS AND REFERENCES

```cpp
Link* add(Link* p, Link* n) // insert n after p; return n
{
    // much like insert (see exercise 11)
}
```

```cpp
Link* erase(Link* p) // remove *p from list; return p's successor
{
    if (p==0) return 0;
    if (p->succ) p->succ->prev = p->prev;
    if (p->prev) p->prev->succ = p->succ;
    return p->succ;
}
```

```cpp
Link* find(Link* p, const string& s) // find s in list;
    // return 0 for "not found"
{
    while(p) {
        if (p->value == s) return p;
        p = p->succ;
    }
    return 0;
}
```

```cpp
Link* advance(Link* p, int n) // move n positions in list
    // return 0 for "not found"
    // positive n moves forward, negative backward
{
    if (p==0) return 0;
    if (0<n) {
        while (n--) {
            if (p->succ == 0) return 0;
            p = p->succ;
        }
    }
    if (n<0) {
        while (n++) {
            if (p->prev == 0) return 0;
            p = p->prev;
        }
    }
    return p;
}
```

Note the use of the postfix n++. This form of increment (“post-increment”) yields the value before the increment as its value.

### 17.9.5 List use

As a little exercise, let’s build two lists:

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = insert(norse_gods,new Link("Odin"));
norse_gods = insert(norse_gods,new Link("Zeus"));
norse_gods = insert(norse_gods,new Link("Freia"));

Link* greek_gods = new Link("Hera");
greek_gods = insert(greek_gods,new Link("Athena"));
greek_gods = insert(greek_gods,new Link("Mars"));
greek_gods = insert(greek_gods,new Link("Poseidon"));
```

“Unfortunately,” we made a couple of mistakes: Zeus is a Greek god, rather than a Norse god, and the Greek god of war is Ares, not Mars (Mars is his Latin/Roman name). We can fix that:

```cpp
Link* p = find(greek_gods, "Mars");
if (p) p->value = "Ares";
```

Note how we were cautious about find() returning a 0. We think that we know that it can’t happen in this case (after all, we just inserted Mars into greek_gods), but in a real example someone might change that code.

Similarly, we can move Zeus into his correct Pantheon:

```cpp
Link* p = find(norse_gods,"Zeus");
if (p) {
    if (p==norse_gods) norse_gods = p->succ;
    erase(p);
    greek_gods = insert(greek_gods,p);
}
```

While we were at it, we also corrected the second bug: when we insert Zeus before the first Greek god, we need to make greek_gods point to Zeus's link. Pointers are extremely useful and flexible, but subtle.

Finally, let's print out those lists:

```cpp
void print_all(Link* p)
{
    cout << "{ ";
    while (p) {
        cout << p->value;
        if (p=p->succ) cout << ", ";
    }
    cout << " }";
}

print_all(norse_gods);
cout << "\n";

print_all(greek_gods);
cout << "\n";
```

This should give

```
{ Freia, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }
```

## 17.10 The this pointer

Note that each of our list functions takes a Link* as its first argument and accesses data in that object. That's the kind of function that we often make member functions. Could we simplify Link (or link use) by making the operations members? Could we maybe make the pointers private so that only the member functions have access to them? We could:

```cpp
class Link {
public:
    string value;

Link(const string& v, Link* p = 0, Link* s = 0)
: value(v), prev(p), succ(s) { }

Link* insert(Link* n); // insert n before this object
Link* add(Link* n); // insert n after this object
Link* erase(); // remove this object from list
Link* find(const string& s); // find s in list
const Link* find(const string& s) const; // find s in list

Link* advance(int n) const; // move n positions in list

Link* next() const { return succ; }
Link* previous() const { return prev; }

private:
Link* prev;
Link* succ;
};
```

This looks promising. We defined the operations that don't change the state of a Link into const member functions. We added (nonmodifying) next() and previous() functions so that users could iterate over lists (of Links) — those are needed now that direct access to succ and prev is prohibited. We left the value as a public member because (so far) we have no reason not to; it is “just data.”

Now let’s try to implement Link::insert() by copying our previous global insert() and modifying it suitably:

```cpp
Link* Link::insert(Link* n) // insert n before p; return n
{
Link* p = this; // pointer to this object
if (n==0) return p; // nothing to insert
if (p==0) return n; // nothing to insert into
n->succ = p; // p comes after n
if (p->prev) p->prev->succ = n;
n->prev = p->prev; // p’s predecessor becomes n’s predecessor
p->prev = n; // n becomes p’s predecessor
return n;
}
```

But how do we get a pointer to the object for which Link::insert() was called? Without help from the language we can’t. However, in every member function, the identifier this is a pointer that points to the object for which the member function was called. Alternatively, we could simply use this instead of p:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_633_0.png)

```cpp
Link* Link::insert(Link* n) // insert n before this object; return n
{
if (n==0) return this;
if (this==0) return n;
n->succ = this; // this object comes after n
if (this->prev) this->prev->succ = n;
n->prev = this->prev; // this object's predecessor
this->prev = n; // n becomes this object's predecessor
return n;
}
```

This is a bit verbose, but we don't need to mention this to access a member, so we can abbreviate:

```cpp
Link* Link::insert(Link* n) // insert n before this object; return n
{
if (n==0) return this;
if (this==0) return n;
n->succ = this; // this object comes after n
if (prev) prev->succ = n;
n->prev = prev; // this object's predecessor becomes n's predecessor
prev = n; // n becomes this object's predecessor
return n;
}
```

In other words, we have been using the this pointer – the pointer to the current object – implicitly every time we accessed a member. It is only when we need to refer to the whole object that we need to mention it explicitly.

Note that this has a specific meaning: it points to the object for which a member function is called. It does not point to any old object. The compiler ensures that we do not change the value of this in a member function. For example:

```cpp
struct S {
// ...
void mutate(S* p)
{
this = p; // error: "this" is immutable
// ...
}
};
```

### 17.10.1 More link use

Having dealt with the implementation issues, we can see how the use now looks:

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = norse_gods->insert(new Link("Odin"));
norse_gods = norse_gods->insert(new Link("Zeus"));
norse_gods = norse_gods->insert(new Link("Freia"));

Link* greek_gods = new Link("Hera");
greek_gods = greek_gods->insert(new Link("Athena"));
greek_gods = greek_gods->insert(new Link("Mars"));
greek_gods = greek_gods->insert(new Link("Poseidon"));
```

That's very much like before. As before, we correct our “mistakes.” Correct the name of the god of war:

```cpp
Link* p = greek_gods->find("Mars");
if (p) p->value = "Ares";
```

Move Zeus into his correct Pantheon:

```cpp
Link* p2 = norse_gods->find("Zeus");
if (p2) {
    if (p2==norse_gods) norse_gods = p2->next();
    p2->erase();
    greek_gods = greek_gods->insert(p2);
}
```

Finally, let's print out those lists:

```cpp
void print_all(Link* p)
{
    cout << "\n";
    while (p) {
        cout << p->value;
        if (p=p->next()) cout << ", ";
    }
    cout << "\n";
}
```

```cpp
print_all(norse_gods);
cout << "\n";
print_all(greek_gods);
cout << "\n";
```

This should again give

```
{ Freia, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }
```

So, which version do you like better: the one where insert(), etc. are member functions or the one where they are freestanding functions? In this case the differences don't matter much, but see §9.7.5.

One thing to observe here is that we still don't have a list class, only a link class. That forces us to keep worrying about which pointer is the pointer to the first element. We can do better than that – by defining a class List – but designs along the lines presented here are very common. The standard library list is presented in §20.4.

## Drill

This drill has two parts. The first exercises/builds your understanding of free-store-allocated arrays and contrasts arrays with vectors:

- 1. Allocate an array of ten ints on the free store using new.
- 2. Print the values of the ten ints to cout.
- 3. Deallocate the array (using delete[]).
- 4. Write a function print_array10(ostream& os, int* a) that prints out the values of a (assumed to have ten elements) to os.
- 5. Allocate an array of ten ints on the free store; initialize it with the values 100, 101, 102, etc.; and print out its values.
- 6. Allocate an array of 11 ints on the free store; initialize it with the values 100, 101, 102, etc.; and print out its values.
- 7. Write a function print_array(ostream& os, int* a, int n) that prints out the values of a (assumed to have n elements) to os.
- 8. Allocate an array of 20 ints on the free store; initialize it with the values 100, 101, 102, etc.; and print out its values.
- 9. Did you remember to delete the arrays? (If not, do it.)
- 10. Do 5, 6, and 8 using a vector instead of an array and a print_vector() instead of print_array().
