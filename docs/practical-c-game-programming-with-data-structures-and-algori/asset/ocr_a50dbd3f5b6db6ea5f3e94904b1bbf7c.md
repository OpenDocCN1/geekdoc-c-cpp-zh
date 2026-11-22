In the ModelComponent.h header file, define the enum type eAnimTransitionMode and the variable _AnimTransitionMode to indicate the currently active transition mode:

```
enum eAnimTransitionMode {
    Immediate = 0,
    Linear,
    EaseInEaseOut
};
eAnimTransitionMode _AnimTransitionMode;
```

+   2. Declare the member functions, SetTransitionMode and TransitionAnimation, in the ModelComponent.h header file for the ModelComponent class, and implement them in the ModelComponent.cpp source file:

+   The SetTransitionMode function sets the current active animation transition mode

+   The TransitionAnimation function starts transitioning the current animation to a new animation with the current transition mode:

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
    if (AnimationIndex >= 0 && AnimationIndex < _
AnimationsCount() {
    //Initialize transition variables
    _TransiteToAnimationIndex = AnimationIndex;
```