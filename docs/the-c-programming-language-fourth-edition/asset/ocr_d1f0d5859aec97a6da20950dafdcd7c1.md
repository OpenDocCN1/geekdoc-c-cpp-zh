```
void f(Linked_buffer* p)
{
a[0] = 0;
// OK: access to Circular_buffer's own protected member
p->a[0] = 0;
// error : access to protected member of different type
}
};
```

This prevents subtle errors that would otherwise occur when one derived class corrupts data belonging to other derived classes.

ptg10564057

# 20.5.1.1 Use of protected Members

The simple private/public model of data hiding serves the notion of concrete types (§16.3) well.

However, when derived classes are used, there are two kinds of users of a class: derived classes and

“the general public.” The members and friends that implement the operations on the class operate on the class objects on behalf of these users. The private/public model allows the programmer to distinguish clearly between the implementers and the general public, but it does not provide a way of catering specifically to derived classes.

Members declared protected are far more open to abuse than members declared private. In particular, declaring data members protected is usually a design error. Placing significant amounts of data in a common class for all derived classes to use leaves that data open to corruption. Worse, protected