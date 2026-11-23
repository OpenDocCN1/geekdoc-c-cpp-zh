![](bbox=[0.146, 0.103, 0.773, 0.303])

# FIGURE 28-2

The other approach is to write a Movable mixin class. The elegant hierarchy from Figure 28-1 could be preserved, but certain classes in the hierarchy would derive from Movable in addition to their parent. Figure 28-3 shows this design.

![](bbox=[0.146, 0.433, 0.773, 0.623])

# FIGURE 28-3

# Implementing a Mixin Class

Writing a mixin class is no different from writing a normal class. In fact, it's usually much simpler. Using the earlier war simulation, the Movable mixin class might look as follows:

```
```cpp
class Movable
{
    public:
    virtual void move() { /* Implementation to move an item... */ }
};
```
```

This Movable mixin class implements the actual code to move an item on the grid. It also provides a type for Items that can be moved. This allows you to create, for example, an array of all movable items without knowing or caring what actual derived class of Item they belong to.