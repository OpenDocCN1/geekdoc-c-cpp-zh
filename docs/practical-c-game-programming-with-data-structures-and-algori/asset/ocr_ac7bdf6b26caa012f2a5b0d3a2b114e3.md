Now, let's explore the core of the interpolation technique in the above code snippet. First, we need to calculate the value of t. Then, it checks whether the animation mode is set to use exponential interpolation. If so, t is squared to facilitate an ease-in interpolation process. Finally, the function utilizes the t value along with the Vector3Lerp and QuaternionLerp functions to compute and output the translation, rotation, and scale data components for the in-between frame:

```
t = (float)_InterpolationTime / _FrameDuration;
if (_AnimationMode == eAnimMode:: Exponential_interpolation)
{
    t *= t; //Square of t for exponential interpolation
}
Transform* preFrameTransform =
    &anim.framePoses[_PreFrame][boneId]);
Transform* currentFrameTransform =
    &anim.framePoses[_CurrentFrame][boneId]);
outTranslation = Vector3Lerp(
    preFrameTransform->translation,
    currentFrameTransform->translation, t);
outRotation = QuaternionLerp(
    preFrameTransform->rotation,
    currentFrameTransform->rotation, t);
outScale = Vector3Lerp(
    preFrameTransform->scale,
    currentFrameTransform->scale, t);
```

This code snippet ultimately stores the interpolated translation, rotation, and scale data in outTranslation, outRotation, and outScale, which will be used to transform the mesh vertices for rendering.

Having discussed the techniques for interpolating between two animation keyframes to create smoother and consistent speed animations, we will now explore how to apply interpolation techniques to transition from one animation state to another.

# Transiting between animations

An animated character is typically controlled by a Finite State Machine (FSM), a computational model that controls the character's behavior by transitioning between predefined states, such as idle, walking, attacking, or jumping. FSM will be introduced in detail in the next chapter.