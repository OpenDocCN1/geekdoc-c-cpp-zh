```
p->m = 7;
// (p.operator->())->m = 7
}
```

The transformation of the object p into the pointer p.operator->() does not depend on the member m pointed to. That is the sense in which operator->() is a unary postfix operator. Howev er, there is no new syntax introduced, so a member name is still required after the -> . For example: void g(Ptr p)

```
{
X* q1 = p->;
// syntax error
X* q2 = p.operator->();
// OK
}
```

# Section 19.2.3
Dereferencing
553

Overloading -> is primarily useful for creating “smart pointers,” that is, objects that act like pointers and in addition perform some action whenever an object is accessed through them. The standard-library “smart pointers” unique_ptr and shared_ptr (§5.2.1) provide operator -> .

As an example, we could define a class Disk_ptr for accessing objects stored on disk. Disk_ptr’s constructor takes a name that can be used to find the object on disk, Disk_ptr::operator->() brings the object into main memory when accessed through its Disk_ptr, and Disk_ptr’s destructor eventually writes the updated object back out to disk: