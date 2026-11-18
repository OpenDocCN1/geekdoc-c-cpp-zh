![](bbox=[0.32, 0.11, 0.88, 0.23])

to generate this animation by noting that if each wheel has a radius r, then a 360-degree rotation of the wheel must correspond to the car moving forward (or backward) a distance of 2πr. The program could then contain one function to generate each wheel and another to generate the chassis. All these functions could use the same input, such as the desired speed and direction of the automobile. In pseudocode, our program might look like this:

```
{
 float s; /* speed */
 float d[3]; /* direction */
 float t; /* time */
 /* determine speed and direction at time t*/
 draw_right_front_wheel(s,d);
 draw_left_front_wheel(s,d);
 draw_left_rear_wheel(s,d);
 draw_left_rear_wheel(s,d);
 draw_chassis(s,d);
 }
```

This program is just the kind that we do not want to write. It is linear and shows none of the relationships among the components of the automobile. There are two types of relationships that we would like to exploit. First, we cannot separate the movement of the car from the movement of the wheels. If the car moves forward, the wheels must turn.1 Second, we would like to use the fact that all the wheels of the automobile are identical; they are merely located in different parts, with different orientations.

We can represent the relationships among parts of the models, both abstractly and visually, with graphs. Mathematically, a graph consists of a set of nodes (or vertices) and a set of edges. Edges connect pairs of nodes or possibly connect a node to itself. Edges can have a direction associated with them; the graphs we use here are all directed graphs, which are graphs that have their edges leaving one node and entering another.

1. It is not clear whether we should say the wheels move the chassis or the chassis moves the wheels. From a graphics perspective, the latter view is probably more useful.