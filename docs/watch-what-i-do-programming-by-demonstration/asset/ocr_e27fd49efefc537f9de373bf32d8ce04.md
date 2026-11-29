touch or heading constraints override Basil's inferences, even if they contradict previous examples.

# Record actions

The system records every action done by the user or Basil, plus observable postconditions. It forgets actions the user rejects or undoes. Postconditions are: absolute position, distance moved, heading, and points where the currently selected object touches others. For instance, when the user drags the sweepline to a box top in the sorting task (Figure 2c), Basil records:

```
operator: drag
grasping: line-01.midpoint • the thing dragged, i.e. the Sweepline
postconditions:
position (145, 93) • (x,y) location of grasp point, i.e. Basil's snout
distance (145, 11) • change in x and y coordinates
heading (0x, +y) • approx. relative motion in x and y directions
touch (line-01.? : box-17.left.midpt) • leftmost box in Figure 2c
touch (line-01.? : box-17.right.midpt)
touch (line-01.? : box-42.top.left) • the box the user wants
touch (line-01.? : box-42.top.right)
touch (line-01.? : box-11.left.?) • third from left in Figure 2c
touch (line-01.? : box-11.right.?)
touch (line-01.? : box-91.left.?) • rightmost in Figure 2c
touch (line-01.? : box-91.right.?)
```

Touch relations specify parts of objects in contact. A question mark “?” indicates that the contact may occur anywhere along an edge (Metamouse also records the specific location, not shown); a part like “top.left” indicates a vertex. Line-01 (the Sweepline) touches the top of box-42 and the sides of the other three boxes.

```
find line L, box A, box B s.t.
touch (L,pt1 : A.mid.right)
touch (L,pt2 : B.mid.left)
```

![](bbox=[0.07, 0.75, 0.32, 0.82])

a. Step 1: grasp line L, touching A and B

```
find line M, box C s.t.
touch (M,pt1 : B.mid.right)
touch (M,pt2 : C.mid.left)
```

![](bbox=[0.38, 0.75, 0.63, 0.82])

b. Step 2: grasp line M, touching B and C

Figure 3. Teaching Basil to find a chain of boxes, in two steps. The user selects different parts of it so that Basil observes all the touches that link the boxes.