crocomputers. Despite Logo's initial success in teaching children techniques of learning and problem solving, we found that teachers experienced some difficulty introducing Logo to younger children.

The kids had little difficulty learning about the turtle, a graphics cursor they could use to draw pictures using commands like `Forward 100` and `Right 90`. Teachers would introduce Logo to students by having them type these commands to the computer and watch the responses of the turtle. Often, the biggest hurdle was that the children were very slow at typing on a keyboard.

The following sequence of turtle commands could draw a triangle.

```
Forward 100
Right 120
Forward 100
Right 120
Forward 100
Right 120
```

But trouble came when the teachers tried to introduce the notion of procedures.

The simplest notion of a procedure is introducing a name for a group of turtle commands, using the Logo command `To`. To make a procedure that draws a Triangle, the student must say

```
To Triangle
Repeat 3 (Forward 100 Right 120)
End
```

But when the student types `Forward 100` this time, the turtle doesn't move! Why not?! Was something wrong with the computer, the student wondered? The teacher then had to patiently explain that the computer was just remembering that it was supposed to do the `Forward 100` as part of the Triangle procedure, and you couldn't actually get it to do anything until you finished the procedure (with `End`) and called it by typing Triangle. But this explanation seemed very abstract to a beginner, who was just trying to learn the concept of a procedure.

Furthermore, it seemed to require that you type everything twice! Once you performed the turtle commands that drew a triangle on the screen, why did you have to type those commands all over again just to have the computer remember them to make a Triangle procedure?