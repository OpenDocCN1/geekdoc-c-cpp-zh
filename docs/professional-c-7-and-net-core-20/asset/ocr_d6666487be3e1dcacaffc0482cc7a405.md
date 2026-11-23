NOTE The x:Load attribute is new with build 15063. Previous to build 15063, you could use the x:DeferloadingStrategy attribute. x:Load has the advantage that the element can also be unloaded after it was loaded.

When you run the application, you can verify with the Live Visual Tree window that the tree containing the deferGrid element is not available (see Figure 33-44), but after the FindName method is invoked to find the deferGrid element, the deferGrid element is added to the tree (see Figure 33-45).

![](bbox=[0.103, 0.246, 0.426, 0.492])

FIGURE 33-44

![](bbox=[0.103, 0.546, 0.426, 0.892])

FIGURE 33-45