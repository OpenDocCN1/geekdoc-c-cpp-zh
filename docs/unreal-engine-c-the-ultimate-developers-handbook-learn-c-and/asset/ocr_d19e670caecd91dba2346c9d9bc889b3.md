not we should be blending the running and attacking animations.
Drag off of the `Layered blend per bone` output pin and create a `Blend Poses
by bool` node. For the Boolean input `Active Value`, get `IsAccelerating`, and
connect it. Make sure the output from `Layered blend per bone` is
connected to the `True Pose` input. Create a new `Use cached pose 'Upper
Body'` node and connect it to the `False Pose` input. Leave `True Blend Time`
and `False Blend Time` to their default values. These are for changing the
blend time for the true and false cases, respectively:

![](bbox=[0.12, 0.27, 0.88, 0.48])

# Figure 9.15: Layered Blend Per Bone and Blend Poses by Bool Nodes

The result of the above figure is that when `IsAccelerating` is true, `Blend
Poses by bool` will choose the pose connected to the `True Pose` input, and
when `IsAccelerating` is false, it will choose the pose connected to the
`False Pose` input. We chose the blended pose returned by `Layered blend
per bone`, since we know we will be running when `IsAccelerating` is true,
therefore we will want the blended animation. We chose the `Upper
Body` cached pose for `False Pose`, which will simply play the Animation
Montage for attacking, and we don't care that it plays for the entire
body, since the Character will be standing still.

Finally, we will cache the output of `Blend poses by bool` and call this
cached pose `Full Body`. Also, we will need to use `Full Body` for the final
`Output Pose` node, so that all our work will actually be used for the final
pose of the Character. The results are as follows: