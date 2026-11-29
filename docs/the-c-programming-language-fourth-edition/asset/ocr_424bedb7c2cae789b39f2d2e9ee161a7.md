"unwrap" the concrete type later. For example:

```
class Io_obj {
// base class for object I/O system
virtual Io_obj* clone() = 0;
};
```

# Section 22.2.1

# dynamic_cast

645

```
class Io_date : public Date, public Io_obj {};
void f(Io_obj* pio)
{
Date* pd = dynamic_cast<Date*>(pio);
// ...
}
```

A dynamic_cast to void* can be used to determine the address of the beginning of an object of polymorphic type. For example:

```
void g(Ival_box* pb, Date* pd)
{
void* pb2 = dynamic_cast<void*>(pb); // OK
void* pd2 = dynamic_cast<void*>(pd); // error : Date not polymorphic
```