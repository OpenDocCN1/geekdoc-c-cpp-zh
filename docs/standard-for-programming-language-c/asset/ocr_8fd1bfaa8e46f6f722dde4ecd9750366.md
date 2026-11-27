```
~X();
};
void f(X* p);

void g() { // rare, specialized use:
   char* buf = new char[sizeof(X)];
   X* p = new(buf) X(222); // use buf[] and initialize
   f(p);
   p->X::~X(); // cleanup
}
— end note ]
```

Once a destructor is invoked for an object, the object no longer exists; the behavior is undefined if the destructor is invoked for an object whose lifetime has ended (3.8). [ Example: If the destructor for an automatic object is explicitly invoked, and the block is subsequently left in a manner that would ordinarily invoke implicit destruction of the object, the behavior is undefined. — end example ]

[ Note: The notation for explicit call of a destructor can be used for any scalar type name (5.2.4). Allowing this makes it possible to write code without having to know if a destructor exists for a given type. For example:

typedef int I;
I* p;
p->~I();
— end note ]

# 12.5 Free store [class.free]

Any allocation function for a class T is a static member (even if not explicitly declared static).

```
[ Example:
class Arena;
struct B {
  void* operator new(std::size_t, Arena*);
};
struct D1 : B {
};

Arena* ap;
void foo(int i) {
  new (ap) D1;   // calls B::operator new(std::size_t, Arena*)
  new D1[1];     // calls ::operator new[](std::size_t)
  new D1;        // ill-formed: ::operator new(std::size_t) hidden
}
— end example ]
```

When an object is deleted with a delete-expression (5.3.5), a deallocation function (operator delete() for non-array objects or operator delete[]() for arrays) is (implicitly) called to reclaim the storage occupied by the object (3.7.4.2).

Class-specific deallocation function lookup is a part of general deallocation function lookup (5.3.5) and occurs as follows. If the delete-expression is used to deallocate a class object whose static type has a virtual destructor, the deallocation function is the one selected at the point of definition of the dynamic type's virtual destructor (12.4).118) Otherwise, if the delete-expression is used to deallocate an object of class T or array thereof, the static and dynamic types of the object shall be identical and the deallocation function's

118) A similar provision is not needed for the array version of operator delete because 5.3.5 requires that in this situation, the