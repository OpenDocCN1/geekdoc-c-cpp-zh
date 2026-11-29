```
[UIView animateWithDuration:0.3f
animations:restoreToOriginal completion:reenable}];
Completion bounceLarge = ^(BOOL finished){
[NSTThread sleepForTimeInterval:0.5f]; // wee pause
[UIView animateWithDuration:0.1f
animations:makeLarge completion:shrinkBack});
// Start the animation
[UIView animateWithDuration: 0.1f
animations:makeSmall completion:bounceLarge];
}
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 4.

# Recipe: Key Frame Animations

While nested animation blocks and completion blocks can be used to create fairly advanced animations, the complexity can become overwhelming quickly. In iOS 7, Apple introduced key frame animations to UIKit, powerful animations that are suited for advanced needs. These animations vastly simplify creating complex effects such as the bounce in Recipe 4-10. Key frame animations previously required diving into Core Animation, but now, this powerful animation tool is available directly from UIView.

In traditional key frame animation, you provide the important frames of the animation sequence and their expected timestamps within the animation, and the system is responsible for rendering all the in-between frames to provide for a smooth animation. The simplest form of key frame animation is simply providing the start and end frames and letting the animation system handle the rest.

To use key frame animation with UIKit, begin a key frame animation block with animateKeyframesWithDuration:delay:options:animations:completion:. Within the animation block, set each important reference frame—or, in this case, each animatable UIView property—along with the start time and duration of that specific frame with addKeyframeWithRelativeStartTime:relativeDuration:animations:. The key frame animation blocks will animate in sequence at the appropriate times and durations.

One critical difference from between key frame and other animation methods: With key frame animation, start times and durations range between 0.0 and 1.0, indicating the percentage of progress through the animation. 0.0 represents the beginning of the overall animation, and 1.0 represents the end of the complete animation. For a 2-second animation, a start time of 0.5 corresponds to 1 full second into the animation.