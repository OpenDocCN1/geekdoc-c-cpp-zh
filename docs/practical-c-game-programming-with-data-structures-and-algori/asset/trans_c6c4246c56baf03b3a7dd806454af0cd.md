

![](img/175d555d71dc6eb73bedfa229b3f8dfe_296_0.png)

## 图 8.7 – 使用两个通道从待机过渡到行走动画

图 8.7 演示了将角色从待机动画过渡到行走动画的示例。过渡对待机动画使用通道一上的缓出方法，对行走动画使用通道二上的缓入方法。如图所示，代表待机动画权重的绿色曲线从 1 减少到 0，而代表行走动画权重的蓝色曲线从 0 增加到 1。Demo8b 对实际实现进行了深入介绍。

## Demo8b – 使用两个通道过渡动画

Demo8b 演示了将角色从待机动画过渡到行走动画的三种不同模式：立即、线性插值和缓入/缓出插值。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_297_0.png)

## 图 8.8 - Demo8b 角色动画

在 Demo8b 中，你可以按 A 键启动待机和行走动画之间的过渡。使用左右箭头键进行旋转。按 +/- 键增加或减少时间缩放。按 T 键在不同的过渡模式之间切换：立即、线性和缓入/缓出。仅对线性和指数插值模式应用使用两个通道的平滑动画过渡。以下步骤概述了双通道过渡机制的实现：

- 1. 在 ModelComponent.h 头文件中，每个通道的状态使用两个元素的数组表示。第一个元素包含当前动画状态，第二个元素保存下一个动画状态：

```
int _CurrentFrame[2]; //Current frame indices for the current and
next animations
int _PrevFrame[2]; //Previous frame indices for the current and
next animations
float _InterpolationTime[2]; //Interpolation times for the current
and next animations
```

在 ModelComponent.h 头文件中，定义枚举类型 eAnimTransitionMode 和变量 _AnimTransitionMode 以指示当前活动的过渡模式：

```
enum eAnimTransitionMode {
    Immediate = 0,
    Linear,
    EaseInEaseOut
};
eAnimTransitionMode _AnimTransitionMode;
```

- 2. 在 ModelComponent.h 头文件中为 ModelComponent 类声明成员函数 SetTransitionMode 和 TransitionAnimation，并在 ModelComponent.cpp 源文件中实现它们：

- SetTransitionMode 函数设置当前活动的动画过渡模式
- TransitionAnimation 函数使用当前过渡模式开始将当前动画过渡到新动画：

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

- 3. 修改 InterpolateAnimation 函数以支持双通道动画过渡。更改主要涉及以下任务：

- 1. 在动画过渡期间，对两个通道进行动画插值。
- 2. 计算归一化的过渡时间 t。
- 3. 混合两个通道的动画。使用线性或缓入/缓出公式计算每个通道的权重，然后合并它们的动画。

该过程分为两部分：动画通道插值和两个通道之间的动画混合。以下代码片段说明了在使用第一个和第二个通道时的动画插值：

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

代码的第二部分在只有一个通道处于活动状态时使用插值动画。否则，它使用线性或缓入/缓出策略计算的权重来混合两个通道的动画：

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

为了确保 Demo8b 正常运行，我们对 ModelComponent 类中的其他函数实现进行了一些小调整。有关实现的更多详细信息，请参阅项目源代码（请参阅技术要求部分）。

恭喜！你已经掌握了关键帧动画如何实现和过渡的概念。现在，让我们将注意力转移到一个新主题：反向运动学。这种技术允许我们根据环境动态调整动画，确保动作既真实又灵敏。通过探索反向运动学，我们可以进一步增强动画，使角色能够更自然地与环境交互。

## 使用反向运动学

角色骨骼可以可视化为树结构，其中每个骨骼代表与其父骨骼和子骨骼相连的节点。要计算骨骼变换，过程从根开始，遍历所有子骨骼，根据父骨骼的变换确定它们的变换。这种层次方法称为正向运动学（FK），它通过考虑当前关节角度和链接长度来计算末端执行器的位置。通过应用 FK，我们可以有效地构建动画的骨骼姿态。

在现实生活中，存在角色肢体应达到的明确端点的情况，例如当动画角色伸出手臂去抓桌子上的盒子时。在这种情况下，抓取动画必须精确地将角色的手与盒子的位置对齐，而不是依赖固定偏移量。这种适应性增强了玩家体验的真实感，使交互感觉更直观、更可信。在各种动画中也可以观察到类似情况，例如确保角色的脚步与楼梯轮廓对齐，或将格斗者的拳头准确地定位在对手身体上。这些动态调整突出了使用 IK 的重要性，IK 是一种用于机器人技术和动画的技术，用于计算实现连接对象特定位置或方向所需的关节角度，并提高整体沉浸感。

