```
int* p = new int;
shared_ptr<int> sp1(p);
shared_ptr<int> sp2(p); // ERROR: two shared pointers manage allocated int
```

The problem is that both sp1 and sp2 would release the associated resource (call delete) when they lose their ownership of p. In general, having two owning groups means that the release of the associated resource is performed twice whenever the last owner of each group loses the ownership or gets destroyed. For this reason, you should always directly initialize a smart pointer the moment you create the object with its associated resource:

```
shared_ptr<int> sp1(new int);
shared_ptr<int> sp2(sp1); // OK
```

This problem might also occur indirectly. In the example just introduced, suppose that we want to introduce a member function for a Person that creates both the reference from a kid to the parent and a corresponding reference back:

```
shared_ptr<Person> mom(new Person(name+"'s mom"));
shared_ptr<Person> dad(new Person(name+"'s dad"));
shared_ptr<Person> kid(new Person(name));
kid->setParentsAndTheirKids(mom, dad);
```

Here is a naive implementation of setParentsAndTheirKids():

```
class Person {
public:
...
void setParentsAndTheirKids (shared_ptr<Person> m = nullptr,
shared_ptr<Person> f = nullptr) {
mother = m;
father = f;
if (m != nullptr) {
m->kids.push_back(shared_ptr<Person>(this)); // ERROR
}
if (f != nullptr) {
f->kids.push_back(shared_ptr<Person>(this)); // ERROR
}
}
...
```

The problem is the creation of a shared pointer out of this. We do that because we want to set the kids of members mother and father. But to do that, we need a shared pointer to the kid, which we don't have at hand. However, creating a new shared pointer out of this doesn't solve the issue, because we then open a new group of owners.

One way to deal with this problem is to pass the shared pointer to the kid as a third argument.

But the C++ standard library provides another option: class std::enable_shared_from_this<...>. You can use class std::enable_shared_from_this<> to derive your class, representing objects managed by shared pointers, with your class name passed as template argument. Doing so