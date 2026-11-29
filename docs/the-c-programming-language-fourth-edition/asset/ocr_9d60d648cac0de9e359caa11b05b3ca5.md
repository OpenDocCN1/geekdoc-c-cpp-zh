```
public:
bool intersect(const Shape&) const override;
virtual bool intersect(const Circle&) const override;
virtual bool intersect(const Triangle&) const override;
};
```

Now each class can handle all possible classes in the Shape hierarchy, so we just have to decide what should be done for each combination:

```
bool Circle::intersect(const Shape& s) const { return s.intersect(*this); }
}
bool Circle::intersect(const Circle&) const { cout
<<"intersect(circle,circle)\n"; return true; }
bool Circle::intersect(const Triangle&) const { cout
<<"intersect(circle,triangle)\n"; return true; }
bool Triangle::intersect(const Shape& s) const { return
s.intersect(*this); }
bool Triangle::intersect(const Circle&) const { cout
<<"intersect(triangle ,circle)\n"; return true; }
bool Triangle::intersect(const Triangle&) const { cout
<<"intersect(triangle ,triangle)\n"; return true; }
```

The interesting functions here are Circle::intersect(const Shape&) and Triangle::intersect(const Shape&). These need to handle a Shape& argument because that argument must refer to a derived class. The trick/technique is to simply do a virtual call with the arguments in the reverse order.

That done, we are in one of the four functions that can actually do an intersection calculation.