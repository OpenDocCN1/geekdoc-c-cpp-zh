(here, Shape) (§14.2). However, poor() doesn't just use that Shape* as a pointer; it uses it as an array, subscripting its way through that array:

```
for (int i = 0; i<sz; ++i) p[i].draw();
```

That is, it looks at the objects starting at memory locations &p[0], &p[1], &p(2), etc.:

![](bbox=[0.332, 0.222, 0.632, 0.292])

In terms of memory addresses, these pointers are sizeof(Shape) apart (§17.3.1). Unfortunately for poor()'s caller, sizeof(Circle) is larger than sizeof(Shape), so that the memory layout can be visualized like this:

![](bbox=[0.292, 0.402, 0.692, 0.492])

That is, poor() is calling draw() with a pointer into the middle of the Circles! This is likely to lead to immediate disaster (crash).

The call poor(p,10) is sneakier. It relies on a “magic constant” so it is immediately suspect as a maintenance hazard, but there is a deeper problem. The only reason the use of an array of Polygons doesn’t immediately suffer the problem we saw for Circles is that a Polygon didn’t add data members to its base class Shape (whereas Circle did: see §13.8 and §13.12); that is, sizeof(Shape)==sizeof(Polygon) and — more generally — a Polygon has the same memory layout as a Shape. In other words, we were “just lucky”; a slight change in the definition of Polygon will cause a crash. So poor()(p,10) works, but it is a bug waiting to happen. This is emphatically not quality code.

What we see here is the implementation reason for the general language rule that “a D is a B” does not imply “a Container<D> is a Container<B>” (§19.3.3). For example:

```
class Circle : public Shape {/* ... */};
void fv(vector<Shape>&);
void f(Shape &);
```