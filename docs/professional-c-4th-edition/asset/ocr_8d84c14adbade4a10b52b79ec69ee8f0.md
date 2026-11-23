# Hierarchies

Just as a class A can be a base class of B, B can also be a base class of c. Object-oriented hierarchies can model multilevel relationships like this. A zoo simulation with more animals might be designed with every animal as a derived class of a common Animal class, as shown in Figure 5-9.

![](bbox=[0.5, 0.1, 0.9, 0.22])

FIGURE 5-9

As you code each of these derived classes, you might find that a lot of them are similar. When this occurs, you should consider putting them in a common parent. Realizing that Lion and Panther both move the same way and have the same diet might indicate a need for a possible BigCat class. You could further subdivide the Animal class to include WaterAnimal and Marsupial. A more hierarchical design that leverages this commonality is shown in Figure 5-10.

![](bbox=[0.08, 0.38, 0.65, 0.58])

FIGURE 5-10

A biologist looking at this hierarchy may be disappointed—a penguin isn't really in the same family as a dolphin. However, it underlines a good point—in code, you need to balance real-world relationships with shared-functionality relationships. Even though two things might be very closely related in the real world, they might have a not-a relationship in code because they really closely share functionality. You could just as easily divide animals into mammals and fish, but that wouldn't factor any commonality to the base class.

Another important point is that there could be other ways of organizing the hierarchy. The preceding design is organized mostly by how the animals move. If it were instead organized by the animals' diet or height, the hierarchy could be very different. In the end, what matters is how the classes will be used. The needs will dictate the design of the object hierarchy.

A good object-oriented hierarchy accomplishes the following:

+   - Organizes classes into meaningful functional relationships
+   - Supports code reuse by factoring common functionality to base classes
+   - Avoids having derived classes that override much of the parent's functionality, unless the parent is an abstract class.