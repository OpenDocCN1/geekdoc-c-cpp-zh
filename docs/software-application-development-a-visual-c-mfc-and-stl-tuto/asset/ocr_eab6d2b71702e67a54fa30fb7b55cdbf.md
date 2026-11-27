![](bbox=[0.35, 0.08, 0.65, 0.31])

FIGURE 4.5 Block port graphic intersecting the block face and pointing to the right.

![](bbox=[0.18, 0.38, 0.82, 0.6])

FIGURE 4.6 Derived blocks with default port settings as specified in their constructors.

they may be drawn via the virtual overriding DrawBlock() method, which invokes the base CBlock class' DrawBlockPorts() method, which in turn iterates through the aforementioned vectors calling DrawPort() upon a pointer-to-CPort. On building and then running the DiagramEng application and adding all the blocks available on the Common Blocks toolbar on the palette, the output should appear as shown in Figure 4.6; here, the default block ports are shaded in gray where the direction of the port arrow indicates the direction of signal flow into and/or out of the block.

# 4.8 SUMMARY

The construction of block-based ports first involved a mathematical discussion of the mechanism to place ports, based on a port position angle, on the side face of an elliptical-, rectangular-, or triangular-shaped block. CPort-based member variables and methods were added in preparation for