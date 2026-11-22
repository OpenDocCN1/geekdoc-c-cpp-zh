_InterpolationTime is initialized to 0 at the start of transitioning from one keyframe to the next. Meanwhile, it accumulates the elapsed time from frame updates. When its value reaches the frame's duration, it resets to 0, and the current keyframe index is updated to the next keyframe index.

In this case, we make a slight modification to the Update function of the ModelComponent class to call UpdateModelAnimation when the current animation playback mode is set to Default (frame-by-frame) and to call UpdateModelAnimationWithInterpolation when the current animation mode is either linear or exponential:

```
void ModelComponent::Update(float ElapsedSeconds) {
    __super::Update(ElapsedSeconds);
    ...
    if (...) {
        _CurrentFrame[0] = GetNextFrame();
        UpdateModelAnimation(_Model,
            _Animations[_AnimationIndex], _CurrentFrame[0]);
    }
    else { //Linear interpolation or Exponential interpolation
        UpdateModelAnimationWithInterpolation(ElapsedSeconds);
        _InterpolationTime += ElapsedTime;
        if (_InterpolationTime > _FrameDuration) {
            _CurrentFrame = GetNextFrame();
            _InterpolationTime = 0.0f;
        }
    }
}
}
```

> **Important note**
> 
> The code block above differs slightly from the actual source code, as the full implementation includes additional logic to support multi-channel interpolation. For clarity, this example highlights only the initial stage, where the system transitions to the next frame once the transition timeout is reached.