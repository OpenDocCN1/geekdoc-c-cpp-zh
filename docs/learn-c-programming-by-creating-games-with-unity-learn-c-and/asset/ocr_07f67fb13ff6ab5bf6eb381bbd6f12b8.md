You can now stop the scene (e.g., CTRL + P).
Using the Project window, please create a new circular sprite | 2D | Sprites |
Once this is done, please drag and drop this asset from the Project window to the Scene (or window, this will create a new object: rename that object Using the rescale this object to (0.1, 0.1, The position of this object does not matter for now.

![](bbox=[0.12, 0.28, 0.58, 0.45])

Figure 6-4: Scaling-down the bullet

Add a Rigidbody2D component to this object (i.e., select Components | Physics2D | Rigidbody2D from the top menu) and set the Gravity Scale attribute of this component (i.e., to 0, as illustrated in the next figure.

![](bbox=[0.12, 0.66, 0.56, 0.8])

Figure 6-5: Setting the gravity scale

By adding a Rigidbody2D component to this object, we ensure that we can apply forces to it, or modify its velocity; this being said, because we have a top-down view, we do not want this object to be influenced by