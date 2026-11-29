# Chapter 21

```
void user(Ival_maker& im)
{
unique_ptr<Ival_box> pb {im.dial(0.99)};
// create appropriate dial
// ...
}
```

```
BB_maker BB_impl;
// for BB users
LS_maker LS_impl;
// for LS users
void driver()
{
user(BB_impl); // use BB
user(LS_impl); // use LS
}
```

Passing arguments to such “virtual constructors” is a bit tricky. In particular, we cannot override the base class functions that represent the interface with different arguments in different derived classes. This implies that a fair bit of foresight is required to design the factory class’s interface.