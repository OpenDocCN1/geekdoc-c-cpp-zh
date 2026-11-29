```
// for application
virtual void prompt() { }
virtual bool was_changed() const { return changed; }
virtual ~Ival_box() {};
};
```

# Section 21.2.1

# Implementation Inheritance

The default implementation of the functions is pretty sloppy and is provided here primarily to illustrate the intended semantics. A realistic class would, for example, provide some range checking.

A programmer might use these “ival classes” like this:

```
void interact(Ival_box* pb)
{
pb->prompt(); // alter user
// ...
int i = pb->get_value();
if (pb->was_changed()) {
// ... new value; do something ...
}
else {
```