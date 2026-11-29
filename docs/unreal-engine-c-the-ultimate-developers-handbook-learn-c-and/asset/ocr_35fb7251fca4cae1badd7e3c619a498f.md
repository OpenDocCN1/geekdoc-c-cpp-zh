Click on the **Blueprint** icon above the **Details** panel to get back in the **Anim Graph** . With the _Layered blend per bone_ node selected, look in the **Details** panel and expand the _Layer Setup_ dropdown. Expand the _0_ dropdown and notice the **Branch Filters** array.

![](bbox=[0.28, 0.185, 0.72, 0.31])

# Figure 9.13: The Branch Filters Array

_Branch Filters_ should say _0 Array Elements_ . We will add one with the + icon. This will add an array element with an index of 0 which says _2 members_ . Click the dropdown next to the 0 and you will see the following:

![](bbox=[0.28, 0.44, 0.72, 0.63])

# Figure 9.14: Adding an Element to Branch Filters

Notice each element in _Branch Filters_ has two members: _Bone Name_ and _Bone Depth_ . For _Bone Name_ , we will enter “pelvis”. Be careful. This is case sensitive and the name of the bone is lowercase. _Blend Depth_ is a measure of how much the blending will occur. We will try 1 and see how it works. Enter 1 for _Blend Depth_ .

Now we will need to cache our pose after the _Layered blend per bone_ node. Before we do this, we will be adding a node that will determine whether we should blend our poses or not. Luckily, we have a Boolean that we created called _isAccelerating_ . This will be true when we are running, so it is the perfect variable to use to check whether or