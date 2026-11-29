**Note**
With each release of iOS, Apple has continually added more Core Animation functionality to UIKit directly. iOS 7 introduced key frame animation to UIView—a feature that previously required Core Animation.

Core Animation transitions expand your `UIView` animation vocabulary with just a few small differences in implementation. `CATransitions` work on layers rather than on views. Layers are the Core Animation rendering surfaces associated with `UIViews`. When working with Core Animation, you apply `CATransitions` to a view's default layer (`myView.layer`) rather than to the view itself.

With these transitions, you don't set your parameters through `UIView` the way you do with `UIView` animation. Create a Core Animation object, set its parameters, and then add the parameterized transition to the layer:

```
CATransition *animation = [CATransition animation];
animation.delegate = self;
animation.duration = 1.0f;
animation.type = kCATransitionMoveIn;
animation.subtype = kCATransitionFromTop;

// Perform some kind of view exchange or removal here

[myView.layer addAnimation:animation forKey:@"move in"];
```

An animation uses both a type and a subtype. The type specifies the kind of transition used. The subtype sets its direction. Together the type and subtype tell how the views should act when you apply the animation to them.

Core Animation transitions are distinct from the `UIViewAnimationTransitions` discussed in previous recipes. Cocoa Touch offers four types of Core Animation transitions, which are highlighted in Recipe 4.9. The available types are cross-fades, pushes (one view pushes another offscreen), reveals (one view slides off another), and covers (one view slides onto another). The last three types enable you to specify the direction of motion for the transition by using subtypes. For obvious reasons, cross-fades do not have a direction, and they do not use subtypes.

Because Core Animation is part of the Quartz Core framework, you must use `@import QuartzCore` in your code when using these features.

**Note**
Apple's Core Animation features 2D and 3D routines built around Objective-C classes. These classes provide graphics rendering and animation for your iOS and Mac applications. Core Animation avoids many low-level development details associated with, for example, direct Open GL, while retaining the simplicity of working with hierarchical view layers.