![](bbox=[0.215, 0.092, 0.785, 0.308])

Figure 12.46: Nav Mesh Fixed

Now that the Nav Mesh accommodates for the stairs, you can press **Play** and make the AI Character chase you up the stairs and it will follow. However, if you jump down to the ground, the AI Character is not smart enough to jump down after you. For this, we must add a Nav Link Proxy. We will do so now.

# Nav Link Proxy

In the **Modes** panel, search for **Nav Link Proxy**. This Actor allows for AI to cross through gaps in a Nav Mesh. Drag one into the world on the ramp. Make sure it is in the green Nav Mesh area.

![](bbox=[0.255, 0.605, 0.745, 0.855])

Figure 12.47: Dragging in a Nav Link Proxy