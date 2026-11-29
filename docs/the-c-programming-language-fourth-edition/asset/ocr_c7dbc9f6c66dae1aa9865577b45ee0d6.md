```
Debug_info di2 = Displayed::get_debug();
return merge_info(di1,di2);
}
// ...
};
```

A function declared in a derived class overrides *all* functions of the same name and type in its base classes. Typically, that is exactly the right thing to do because it is generally a bad idea to use the same name for operations with different semantics in a single class. The ideal for **virtual** is for a

# 628 Class Hierarchies

# Chapter 21

call to have the same effect independently of which interface was used to find the function (§20.3.2).

In the implementation of an overriding function, it is often necessary to explicitly qualify the name to get the right version from a base class. A qualified name, such as **Telstar::draw**, can refer to a **draw** declared either in **Telstar** or in one of its base classes. For example: **class Telstar : public Comm_sat** {

```
public:
void draw()
{
Comm_sat::draw(); // finds Displayed::draw
// ... own stuff ...
}
```