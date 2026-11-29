```
class Receiver
: public Component { /* ... */ };
class Transmitter
: public Component { /* ... */ };
class Radio
: public Receiver, public Transmitter { /* ... */ };
or graphically:
Storable
Component
Component
Receiver
Transmitter
Radio
```

Here, a Radio object has two subobjects of class Component. Consequently, a dynamic_cast from Storable to Component within a Radio will be ambiguous and return a 0. There is simply no way of knowing which Component the programmer wanted:

```
void h1(Radio& r)
{
Storable* ps = &r; // a Radio has a unique Storable
// ...
```