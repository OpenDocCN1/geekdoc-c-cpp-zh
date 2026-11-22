
![](img/175d555d71dc6eb73bedfa229b3f8dfe_296_0.png)

## Figure 8.7 – Transitioning from Idle to Walking animations with two channels

Figure 8.7 demonstrates an example of transitioning the character from the Idle animation to the Walking animation. The transition employs the ease-out method on channel one for the Idle animation and the ease-in method on channel two for the Walking animation. As shown, the green curve representing the weight of the Idle animation decreases from 1 to 0, while the blue curve representing the weight of the Walking animation increases from 0 to 1. Demo8b provides an in-depth view of the actual implementation.

## Demo8b – transitioning animations with two channels

Demo8b demonstrates three different modes for transitioning the character from the Idle animation to the Walking animation: immediate, linear interpolation, and ease-in/ease-out interpolation.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_297_0.png)

## Figure 8.8 - Demo8b character animation

In Demo8b, you can press the A key to initiate the transition between the Idle and walking animations. Use left and right arrow keys to rotate. Pressing +/- increases or decreases the time scale. Use the T key to toggle between the different transition modes: immediate, linear, and ease-in/ease-out. The smooth animation transition using two channels is only applied for the Linear and Exponential interpolation modes. The following steps outline the implementation of the two-channel transition mechanism:

- 1. In the ModelComponent.h header file, the states of each channel are represented using two-element arrays. The first element contains the current animation state, and the second element holds the next animation state:

```
int _CurrentFrame[2]; //Current frame indices for the current and
next animations
int _PrevFrame[2]; //Previous frame indices for the current and
next animations
float _InterpolationTime[2]; //Interpolation times for the current
and next animations
```

In the ModelComponent.h header file, define the enum type eAnimTransitionMode and the variable _AnimTransitionMode to indicate the currently active transition mode:

```
enum eAnimTransitionMode {
    Immediate = 0,
    Linear,
    EaseInEaseOut
};
eAnimTransitionMode _AnimTransitionMode;
```

- 2. Declare the member functions, SetTransitionMode and TransitionAnimation, in the ModelComponent.h header file for the ModelComponent class, and implement them in the ModelComponent.cpp source file:

- The SetTransitionMode function sets the current active animation transition mode
- The TransitionAnimation function starts transitioning the current animation to a new animation with the current transition mode:

```
//ModelComponent.h
void SetTransitionMode(eAnimTransitionMode TransitionMode);
bool TransitAnimation(int AnimationIndex, float
TransitionSeconds = 0.1f);
//ModelComponent.cpp
void ModelComponent::SetTransitionMode(eAnimTransitionMode
TransitionMode) {
    _AnimTransitionMode = TransitionMode;
}
bool ModelComponent::TransitionAnimation(int AnimationIndex,
float TransitionSeconds) {
    if (_AnimTransitionMode == Immediate) {
        SetAnimation(AnimationIndex); //Transition immediately
        return true;
    }
    if (AnimationIndex >= 0 && AnimationIndex < _AnimationsCount() {
    //Initialize transition variables
    _TransiteToAnimationIndex = AnimationIndex;
```

```
_TransitionDuration = TransitionSeconds;
_TransitionTime = 0.0f;

//Start playing the next animation on channel 1
_PrevFrame[1] = 0;
_CurrentFrame[1] = _Animations[_TransiteToAnimationIndex].FrameCount > 1 ? 1 : 0;
_InterpolationTime[1] = 0.0f;
return true;
}
return false;
}
```

- 3. Modify the InterpolateAnimation function to support two-channel animation transitions. The changes primarily involve the following tasks:

- 1. During the animation transition, interpolate animations for both channels.
- 2. Calculate the normalized transition time t.
- 3. Blend the animations of the two channels. Use either the linear or ease-in/ease-out formula to calculate the weights for each channel, and then combine their animations.

The process is divided into two parts: animation channel interpolation and animation blending between two channels. The code snippet below illustrates animation interpolation for the first and second channels when they are in use:

```
//Interpolate animations for the effective channels
for(int channel = 0; channel < ChannelCount; ++channel) {
anim = channel == 0 ? Animations[_AnimationIndex] : _Animations[_TransiteToAnimationIndex];
t = (Float)_InterpolationTime[channel] / _FrameDuration;
if (_AnimationMode == Exponential_interpolation) {
t *= t; //Square of t for exponential interpolation
}
Transform* preFrameTransform = &(anim.framePoses[_PrevFrame[channel]][boneId]);
Transform* currentFrameTransform = &(anim.framePoses[_CurrentFrame[channel]][boneId]);
```

```
channelOutTranslation[channel] = Vector3Lerp(preFrameTransform->translation, currentFrameTransform->translation, t);
channelOutRotation[channel] = QuaternionLerp(preFrameTransform->rotation, currentFrameTransform->rotation, t);
channelOutScale[channel] = Vector3Lerp(preFrameTransform->scale, currentFrameTransform->scale, t);
}
```

The second part of the code utilizes the interpolated animation when only one channel is active. Otherwise, it blends the animations from both channels using a weight calculated with either the linear or ease-in/ease-out strategy:

```
if (ChannelCount == 1) { //No animation transition
outTranslation = channelOutTranslation[0];
outRotation = channelOutRotation[0];
outScale = channelOutScale[0];
}
else {//ChannelCount == 2. Process the animation transition
//Calculate the normalized transitioning time
t = Clamp_(TransitionTime / TransitionDuration, 0.0f, 1.0f);
//Blend the two channels' animations with t
if (_AnimTransitionMode == Linear) { //Linear transition
animation blending
outTranslation = Vector3Lerp(channelOutTranslation[0],
channelOutTranslation[1], t);
outRotation = QuaternionLerp(channelOutRotation[0],
channelOutRotation[1], t);
outScale = Vector3Lerp(channelOutScale[0], channelOutScale[1],
t);
}
else {//Ease-in/Ease-out transition animation blending
float n = 2.0f;
float easeInOut = t < 0.5 ? (float)(pow(2.0 * t, n) / 2.0) :
(float)(1.0 - pow(-2.0 * t + 2.0, n) / 2.0);
outTranslation = Vector3Add(channelOutTranslation[0],
Vector3Scale(Vector3Subtract(channelOutTranslation[1],
channelOutTranslation[0]),easeInOut));
outRotation = QuaternionAdd(channelOutRotation[0],
QuaternionScale(QuaternionSubtract(channelOutRotation[1],
```

```
channelOutRotation[0]), easeInOut));

outScale = Vector3Add(channelOutScale[0],
Vector3Scale(Vector3Subtract(channelOutScale[1],
channelOutScale[0]), easeInOut));

}
```

To ensure Demo8b functions properly, we made some minor adjustments to other function implementations within the ModelComponent class. Please refer to the project source code (see the Technical requirements section) for further details on the implementation.

Congratulations! You've grasped the concept of how keyframe animations are implemented and transitioned. Now, let's shift our focus to a new topic: inverse kinematics. This technique allows us to adapt animations dynamically in response to the environment, ensuring that movements are realistic and responsive. By exploring inverse kinematics, we can enhance our animations further, enabling characters to interact more naturally with their surroundings.

## Using inverse kinematics

A character skeleton can be visualized as a tree structure, where each bone represents a node connected to its parent and child bones. To calculate bone transformations, the process begins at the root and traverses through all child bones, determining their transformations based on the parent bone's transform. This hierarchical approach is known as Forward Kinematics (FK), which computes the position of the end effector by considering the current joint angles and the lengths of the links. By applying FK, we can effectively build the skeleton's poses for animations.

In real life, there are instances where we have a clear endpoint that a character's limb should reach, such as when an animated character stretches out its arm to grab a box on a table. In this scenario, it's essential that the grab animation precisely aligns the character's hand with the position of the box, rather than relying on a fixed offset. This level of adaptability enhances the realism of the player's experience, making interactions feel more intuitive and believable. Similar cases can be observed in various animations, like ensuring a character's footsteps align with the contours of stairs or positioning a fighter's punches accurately against an opponent's body. These dynamic adjustments highlight the significance of using IK, a technique that is used in robotics and animation to calculate the necessary joint angles to achieve a specific position or orientation of a connected object and improve overall immersion.
