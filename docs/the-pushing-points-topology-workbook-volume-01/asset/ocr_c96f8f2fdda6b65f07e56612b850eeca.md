# # SECTION 01 | ANATOMY OF 3D MESHES

# ## SUBDIVISION SURFACES (SUBD)

When working with SubD meshes, there are many important aspects to keep in mind. Over the course of this guide we'll be exploring most if not all of them. Two key items that will be important for you to be aware of are poles and edge loops. With an understanding of how to place and manipulate poles and edge loops, you can construct lighter, cleaner meshes.

# ## POLES (STARS/SPIDERS)

A pole, also referred to as a star or spider topology, is a vert that connects less than or more than four edges. I practice the hardened rule that you should avoid any pole that contains more than five edges connected to a single vert. While pole topology can be an important aspect to creating good topology, improper placement of a pole can result in pinching when smoothed. They can also create dents, dings and dimples in the surface.

I often hear that poles/stars should be avoided at all costs. While I don't agree with this ideology, I do believe you should be mindful of where poles are placed within the topology of your mesh to avoid issues.

# ## EDGE LOOPS

An edge loop is a set of connecting edges on the surface of a mesh. The last edge meets again with the first edge and creates a loop. A model with good topology has strategically placed edge loops. These loops play an important role in 3D meshes that will deform when animated. When used properly, edge loops can mimic the muscles in a character, producing more realistic deformations.

Although most examples of edge loops show their use in character models, they can be beneficial in any mesh. Edge loops can make selecting and manipulating a mesh easier and meshes that take advantage of edge loops are easier to read.

![](bbox=[0.518, 0.118, 0.941, 0.909])