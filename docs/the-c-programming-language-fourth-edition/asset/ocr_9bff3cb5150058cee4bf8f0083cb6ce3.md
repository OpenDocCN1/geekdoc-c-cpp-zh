Naturally, this interface is an abstract class: as far as representation is concerned, nothing (except the location of the pointer to the vtbl) is common for every Shape. Giv en this definition, we can write general functions manipulating vectors of pointers to shapes:

```
void rotate_all(vector<Shape*>& v, int angle) // rotate v's elements by
angle degrees
{
for (auto p : v)
p->rotate(angle);
}
```

To define a particular shape, we must say that it is a Shape and specify its particular properties (including its virtual functions):

```
class Circle : public Shape {
public:
Circle(Point p, int rr);
// constructor
Point center() const { return x; }
void move(Point to) { x=to; }
void draw() const;
ptg10564057
void rotate(int) {}
// nice simple algorithm
```