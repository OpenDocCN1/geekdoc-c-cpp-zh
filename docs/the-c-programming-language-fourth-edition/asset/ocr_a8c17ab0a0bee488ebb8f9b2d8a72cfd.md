```
private:
Point x;
// center
int r;
// radius
};
```

So far, the Shape and Circle example provides nothing new compared to the Container and Vector_container example, but we can build further:

```
class Smiley : public Circle { // use the circle as the base for a face public:
Smiley(Point p, int r) : Circle{p,r}, mouth{nullptr} { }
~Smiley()
{
delete mouth;
for (auto p : eyes) delete p;
}
```

# A Tour of C++: Abstraction Mechanisms

# Chapter 3

```
void move(Point to);
void draw() const;
void rotate(int);
```