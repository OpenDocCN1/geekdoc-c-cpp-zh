# Run-Time Type Information

# Chapter 22

```
class My_slider: public Ival_slider {
// polymorph pich base (Ival_slider has virtual functions)
// ...
};
```

```
class My_date : public Date {
// base not polymorphic (Date has no virtual functions)
// ...
};
```

```
void g(Ival_box* pb, Date* pd)
{
    My_slider* pd1 = dynamic_cast<My_slider*>(pb); // OK
    My_date* pd2 = dynamic_cast<My_date*>(pd); // error : Date not polymorphic
}
```

Requiring the pointer's type to be polymorphic simplifies the implementation of dynamic_cast because it makes it easy to find a place to hold the necessary information about the object's type. A typical implementation will attach a “type information object” (§22.5) to an object by placing a pointer to the type information in the virtual function table for the object’s class (§3.2.3). For example:

My_slider: