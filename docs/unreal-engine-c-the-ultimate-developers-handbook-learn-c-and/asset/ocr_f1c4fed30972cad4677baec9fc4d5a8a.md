There are two vector widgets called PointLinks[0].Left and PointLinks[0].Right . Position one of these on the ramp and one on the ground. Make sure the cylinders representing their influence penetrates the green Nav Mesh.

![](bbox=[0.26, 0.18, 0.73, 0.45])

Figure 12.48: Setting up the Left and Right Points of the Nav Link Proxy

With the Nav Link Proxy selected, in the Details panel, find Link Direction . This can be set to Left to Right , Right to Left , or Both Ways . This determines which way the AI can go on the Nav Link Proxy. Set this to Both Ways . Now press Play , make the AI Character chase you, and jump down off the ramp. The AI Character will jump down from the ramp to the ground at the point of the Nav Link Proxy!

# Nav Modifier Volume

There may be places in your level where you want the Nav Mesh to take on different properties. You can modify the Nav Mesh in specific areas with a Nav Modifier Volume. Search the Modes panel for Nav Modifier Volume and drag one in.