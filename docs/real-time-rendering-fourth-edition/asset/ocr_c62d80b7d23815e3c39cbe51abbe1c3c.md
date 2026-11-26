```
OcclusionCullingAlgorithm(G)
OR = empty
P = empty
for each object g in G
    if(!IsOccluded(g, OR))
        disp(g)
    else
        Render(g)
        Add(g, P)
        if(LargeEnough(P))
            Update(OR, P)
            P = empty
        end
    end
end
```

Figure 19.21. Pseudocode for a general occlusion culling algorithm. G contains all the objects in the scene, and OR is the occlusion representation. P is a set of potential occluders, that are merged into OR when it contains sufficiently many objects. (After Zhang [1996].)

of cell-based visibility is that once it is computed for a cell, it can usually be used for a few frames, as long as the viewer is inside the cell. However, it is usually more time consuming to compute than point-based visibility. Therefore, it is often done as a preprocessing step. Point-based and cell-based visibility are similar in nature to point and area light sources, where the light can be thought of as viewing the scene. For an object to be invisible, this is equivalent to it being in the umbra region, i.e., fully in shadow.

One can also categorize occlusion culling algorithms into those that operate in image space, object space, or ray space. Image-space algorithms do visibility testing in two dimensions after some projection, while object-space algorithms use the original three-dimensional objects. Ray-space methods [150, 151, 923] perform their tests in a dual space. Each point of interest, often two-dimensional, is converted to a ray in this dual space. For real-time graphics, of the three, image-space occlusion culling algorithms are the most widely used.

Pseudocode for one type of occlusion culling algorithm is shown in Figure 19.21, where the function IsOccluded, often called the visibility test, checks whether an object is occluded. G is the set of geometrical objects to be rendered, OR is the occlusion representation, and P is a set of potential occluders that can be merged with OR. Depending on the particular algorithm, OR represents some kind of occlusion information. OR is set to be empty at the beginning. After that, all objects (that pass the view frustum culling test) are processed.

Consider a particular object. First, we test whether the object is occluded with respect to the occlusion representation OR. If it is occluded, then it is not processed