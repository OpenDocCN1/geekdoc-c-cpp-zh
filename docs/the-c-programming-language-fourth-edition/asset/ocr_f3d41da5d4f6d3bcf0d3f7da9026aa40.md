```
Handle<int> h {new int(99)};
// ...
}
```

Handle declares a constructor that takes an argument: this suppresses the generation of the default constructor. That's good because a default constructor could leave Handle<T>::p uninitialized: void f2()

```
{
```

```
Handle<int> h; // error : no default constructor
```

```
// ...
}
```

The absence of a default constructor saves us from the possibility of a delete with a random memory address.

Also, Handle declares a destructor: this suppresses the generation of copy and move operations.

Again, that saves us from a nasty problem. Consider:

# 522
Construction, Cleanup, Copy, and Move
Chapter 17

```
void f3()
{
Handle<int> h1 {new int{7}};
Handle<int> h2 {h1};
```