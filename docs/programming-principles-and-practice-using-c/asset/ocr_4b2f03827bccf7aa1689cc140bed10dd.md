![](bbox=[0.14, 0.1, 0.83, 0.44])

The arrows point from a derived class to its base. Such diagrams help visualize class relationships and often decorate the blackboards of programmers. Compared to commercial frameworks this is a tiny “class hierarchy” with only 16 classes, and only in the case of Open_polyline’s many descendants is the hierarchy more than one deep. Clearly the common base (Shape) is the most important class here, even though it represents an abstract concept so that we never directly make a shape.

# 14.3.1 Object layout

How are objects laid out in memory? As we saw in §9.4.1, members of a class define the layout of objects; data members are stored one after another in memory. When inheritance is used, the data members of a derived class are simply added after those of a base. For example:

| Shape | Circle |
| :--- | :--- |
| points | points |
| line_color | line_color |
| Is | Is |
| | r |

A Circle has the data members of a Shape (after all, it is a kind of Shape) and can be used as a Shape. In addition, Circle has “its own” data member r placed after the inherited data members.