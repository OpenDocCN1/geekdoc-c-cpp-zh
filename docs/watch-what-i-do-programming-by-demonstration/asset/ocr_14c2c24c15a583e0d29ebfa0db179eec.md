Metamouse does not record spatial relations like alignment or distance between objects, nor touch relations between objects other than the currently selected one. Headings are approximated: 0x means > 45° off the x axis, +y means ≤ 45° off the positive y. Recording only part of the state constitutes implicit generalization, which biases what Metamouse can learn and the way it must be taught. For instance, if the user wants Metamouse to learn a structure made of several objects, she must walk Basil across it, as illustrated in Figure 3.

# Induce variables

Metamouse can apply the same procedure to different objects, as when iterating over a set, because it uses variables for objects in touch constraints. A variable has a stack of its values over history and a list of actions in which it occurs. Each occurrence has a selector function which either assigns it a new value by creating or finding an object, or leaves it at its present value.

Metamouse checks each object referred to by the current action, to see whether it occurred in a previous step. If so, Metamouse copies the variable from that step into the current one and sets the selector to leave the value unchanged. Otherwise, Metamouse makes a new variable, whose selector is find or create, depending on whether the action selected an existing object or drew a new one. With variables, the action in Figure 2c now reads (changes highlighted in bold):

```
operator: drag
grasping: Sweepline.midpoint
postconditions:
    position (145, 93)
    distance (145, 11)
    heading (0x, +y)
    touch (Sweepline.? : Box1.left.midpt)
    touch (Sweepline.? : Box1.right.midpt)
    touch (Sweepline.? : Box2.top.left)
    touch (Sweepline.? : Box2.top.right)
    touch (Sweepline.? : Box3.left)
    touch (Sweepline.? : Box3.right.?)
    touch (Sweepline.? : Box4.left.?)
    touch (Sweepline.? : Box4.right.?)
    where
    Sweepline := current value [line-01] • value unchanged
    • history of values is [line-01]
Box1 := find box [box-17] • selector 'find box' returns box-17
Box2 := find box [box-42] • and pushes it onto the history stack
Box3 := find box [box-11]
Box4 := find box [box-91]
```