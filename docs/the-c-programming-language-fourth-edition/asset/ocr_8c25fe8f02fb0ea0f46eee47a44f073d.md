# Satellite

# Displayed

# Comm_sat

In addition to whatever operations are defined specifically for a Comm_sat, the union of operations on Satellite and Displayed can be applied. For example:

```
void f(Comm_sat& s)
{
s.draw(); // Displayed::draw()
Pos p = s.center(); // Satellite::center()
s.transmit(); // Comm_sat::transmit()
ptg10564057
}
```

Similarly, a Comm_sat can be passed to a function that expects a Satellite and to a function that expects Displayed. For example:

```
void highlight(Displayed*);
Pos center_of_gravity(const Satellite*);
void g(Comm_sat* p)
{
highlight(p); // pass a pointer to the Displayed par t of the Comm_sat Pos x = center_of_gravity(p); // pass a pointer to the Satellite part of the Comm_sat
}
```