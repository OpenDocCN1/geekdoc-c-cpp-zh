
## 5.2 Smart Pointers

```
if (ftruncate(shmfd, num*sizeof(int)) == -1) {
    throw std::string(strerror(errno));
}
mem = mmap(nullptr, num*sizeof(int), PROT_READ | PROT_WRITE,
    MAP_SHARED, shmfd, 0);
if (mem == MAP_FAILED) {
    throw std::string(strerror(errno));
}
return std::shared_ptr<int>(static_cast<int*>(mem),
    SharedMemoryDeleter());
}
```

```
int main()
{
    // get and attach shared memory for 100 ints:
    std::shared_ptr<int> smp(getSharedIntMemory(100));

    // init the shared memory
    for (int i=0; i<100; ++i) {
        smp.get()[i] = i*42;
    }

    // deal with shared memory somewhere else:
    ...
    std::cout << "return>" << std::endl;
    std::cin.get();

    // release shared memory here:
    smp.reset();
    ...
}
```

First, a deleter SharedMemoryDeleter is defined to detach shared memory. The deleter releases the shared memory, which getSharedIntMemory() gets and attaches. To ensure that the deleter is called when the last use of the shared memory is over, it is passed when getSharedIntMemory() creates a shared_ptr for the attached memory:

```
return std::shared_ptr<int>(static_cast<int*>(mem),
    SharedMemoryDeleter()); // calls shmdt()
```

Alternatively, you could use a lambda here (skipping prefix std::):

```
return shared_ptr<int>(static_cast<int*>(mem),
    [](int* p) {
        cout << "unlink /tmp1234" << endl;
```

```
if (shm_unlink("/tmp1234") != 0) {
    cerr << "OOPS: shm_unlink() failed"
    << endl;
}
});
```

Note that the passed deleter is not allowed to throw exceptions. Therefore, we only write an error message to std::cerr here.

Because the signature of shm_unlink() already fits, you could even use shm_unlink() directly as deleter if you don't want to check its return value:

```
return std::shared_ptr<int>(static_cast<int*>(mem),
shm_unlink);
```

Note that shared_ptrs provide only operators * and ->. Pointer arithmetic and operator [] are not provided. Thus, to access the memory, you have to use get(), which yields the internal pointer wrapped by shared_ptr to provide the full pointer semantics:

```
smp.get()[i] = i*42;
```

Thus, get() provides an alternative of calling:

```
(&smp)[i] = i*42;
```

For both examples, another possible implementation technique is probably cleaner than this: Just create a new class, where the constructor does the initial stuff and the destructor does the cleanup. You can then just use shared_ptrs to manage objects of this class created with new. The benefit is that you can define a more intuitive interface, such as an operator [] for an object representing shared memory. However, you should then carefully think about copy and assignment operations; if in doubt, disable them.

## 5.2.2 Class weak_ptr

The major reason to use shared_ptrs is to avoid taking care of the resources a pointer refers to. As written, shared_ptrs are provided to automatically release resources associated with objects no longer needed.

However, under certain circumstances, this behavior doesn't work or is not what is intended:

- One example is cyclic references. If two objects refer to each other using shared_ptrs, and you want to release the objects and their associated resource if no other references to these objects exist, shared_ptr won't release the data, because the use_count() of each object is still 1. You might want to use ordinary pointers in this situation, but doing so requires explicitly caring for and managing the release of associated resources.

- Another example occurs when you explicitly want to share but not own an object. Thus, you have the semantics that the lifetime of a reference to an object outlives the object it refers to. Here, shared_ptrs would never release the object, and ordinary pointers might not notice that the object they refer to is not valid anymore, which introduces the risk of accessing released data.

For both cases, class weak_ptr is provided, which allows sharing but not owning an object. This class requires a shared pointer to get created. Whenever the last shared pointer owning the object loses its ownership, any weak pointer automatically becomes empty. Thus, besides default and copy constructors, class weak_ptr provides only a constructor taking a shared_ptr.

You can't use operators * and -> to access a referenced object of a weak_ptr directly. Instead, you have to create a shared pointer out of it. This makes sense for two reasons:

- Creating a shared pointer out of a weak pointer checks whether there is (still) an associated object. If not, this operation will throw an exception or create an empty shared pointer (what exactly happens depends on the operation used).

- While dealing with the referenced object, the shared pointer can't get released.

As a consequence, class weak_ptr provides only a small number of operations: Just enough to create, copy, and assign a weak pointer and convert it into a shared pointer or check whether it refers to an object.

## Using Class weak_ptr

Consider the following example:

```
// util/weakptr1.cpp

#include <iostream>
#include <string>
#include <vector>
#include <memory>
using namespace std;

class Person {
public:
    string name;
    shared_ptr<Person> mother;
    shared_ptr<Person> father;
    vector<shared_ptr<Person>> kids;

    Person (const string& n,
            shared_ptr<Person> m = nullptr,
            shared_ptr<Person> f = nullptr)
            : name(n), mother(m), father(f) {
    }

    ~Person() {
        cout << "delete " << name << endl;
    }
};
```

```
shared_ptr<Person> initFamily (const string& name)
{
    shared_ptr<Person> mom(new Person(name+"’s mom"));
    shared_ptr<Person> dad(new Person(name+"’s dad"));
    shared_ptr<Person> kid(new Person(name,mom,dad));
    mom->kids.push_back(kid);
    dad->kids.push_back(kid);
    return kid;
}
```

```
int main()
{
    shared_ptr<Person> p = initFamily("nico");
    cout << "nico’s family exists" << endl;
    cout << "- nico is shared " << p.use_count() << " times" << endl;
    cout << "- name of 1st kid of nico’s mom: "
         << p->mother->kids[0]->name << endl;
    p = initFamily("jim");
    cout << "jim’s family exists" << endl;
}
```

Here, a class Person has a name and optional references to other Persons, namely, the parents (mother and father) and the kids (a vector, see Section 7.3, page 270).

First, initFamily() creates three Persons: mom, dad, and kid, initialized with corresponding names based on the passed argument. In addition, kid is initialized with the parents, and for both parents, kid is inserted in the list of kids. Finally, initFamily() returns kid. Figure 5.2 shows the resulting situation at the end of initFamily() and after calling and assigning the result to p.

As you can see, p is our last handle into the family created. Internally, however, each object has references from the kid to each parent and backwards. So, for example, nico was shared three times before p gets a new value. Now, if we release our last handle to the family — either by assigning a new person or nullptr to p or by leaving the scope of p at the end of main() — none of the Persons gets released, because each still has at least one shared pointer referring to it. As a result, the destructor of each Person, which would print "delete name," never gets called:

- nico's family exists
- nico shared 3 times
- name of 1st kid of nico's mom: nico
- jim's family exists

Using weak_ptrs instead helps here. For example, we can declare kids to be a vector of weak_ptrs:

![](img/8a9501e41ef5a1a81950dd243b7e272b_115_0.png)

Figure 5.2. A Family Using shared_ptrs Only

```
// util/weakptr2.cpp
...
class Person {
public:
    string name;
    shared_ptr<Person> mother;
    shared_ptr<Person> father;
    vector<weak_ptr<Person>> kids; // weak pointer !!!
    Person (const string& n,
            shared_ptr<Person> m = nullptr,
            shared_ptr<Person> f = nullptr)
        : name(n), mother(m), father(f) {
    }
    ~Person() {
    cout << "delete " << name << endl;
    }
};
...

```

By doing so, we can break the cycle of shared pointers so that in one direction (from kid to parent) a shared pointer is used, whereas from a parent to the kids, weak pointers are used (the dashed line in Figure 5.3).
