

### 注意
随着 iOS 的每个版本发布，苹果持续向 UIKit 直接添加了更多 Core Animation 功能。iOS 7 为 UIView 引入了关键帧动画——这一功能此前需要 Core Animation 才能实现。

Core Animation 过渡效果通过实现上的些许差异扩展了 `UIView` 动画词汇。`CATransitions` 作用于图层而非视图。图层是与 `UIViews` 关联的 Core Animation 渲染表面。在使用 Core Animation 时，你将 `CATransitions` 应用于视图的默认图层（`myView.layer`），而不是视图本身。

使用这些过渡效果时，你不再像使用 `UIView` 动画那样通过 `UIView` 设置参数。创建一个 Core Animation 对象，设置其参数，然后将带有参数的过渡效果添加到图层：

```
CATransition *animation = [CATransition animation];
animation.delegate = self;
animation.duration = 1.0f;
animation.type = kCATransitionMoveIn;
animation.subtype = kCATransitionFromTop;

// 在此处执行某种视图交换或移除操作

[myView.layer addAnimation:animation forKey:@"move in"];
```

动画同时使用类型和子类型。类型指定使用的过渡种类。子类型设置其方向。类型和子类型共同决定当你对视图应用动画时，视图应如何表现。

Core Animation 过渡效果与前面配方中讨论的 `UIViewAnimationTransitions` 不同。Cocoa Touch 提供四种类型的 Core Animation 过渡效果，这在配方 4.9 中有重点介绍。可用类型包括交叉淡化、推入（一个视图将另一个视图推离屏幕）、显现（一个视图从另一个视图上滑开）和覆盖（一个视图滑到另一个视图上）。后三种类型允许你通过使用子类型指定过渡的运动方向。显然，交叉淡化没有方向，因此不使用子类型。

由于 Core Animation 是 Quartz Core 框架的一部分，在使用这些功能时，必须在代码中使用 `@import QuartzCore`。

### 注意
苹果的 Core Animation 功能包含围绕 Objective-C 类构建的 2D 和 3D 例程。这些类为你的 iOS 和 Mac 应用程序提供图形渲染和动画。Core Animation 避免了许多与例如直接 OpenGL 相关的低级开发细节，同时保留了处理分层视图图层的简洁性。

```
[UIView animateWithDuration:0.3f
animations:restoreToOriginal completion:reenable]);
CompletionBounceLarge = ^(BOOL finished){
[NSThread sleepForTimeInterval:0.5f]; // 短暂暂停
[UIView animateWithDuration:0.3f
animations:makeLarge completion:shrinkBack]);
};
// 开始动画
[UIView animateWithDuration: 0.1f
animations:makeSmall completion:bounceLarge];
}
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 配方：关键帧动画

虽然嵌套动画块和完成块可用于创建相当高级的动画，但复杂性可能会迅速变得难以驾驭。在 iOS 7 中，苹果向 UIKit 引入了关键帧动画，这是一种适用于高级需求的强大动画。这些动画极大地简化了创建复杂效果（如配方 4-10 中的弹跳）的过程。关键帧动画此前需要深入 Core Animation，但现在，这个强大的动画工具可以直接从 UIKit 获取。

在传统的关键帧动画中，你提供动画序列的重要帧及其在动画中的预期时间戳，系统负责渲染所有中间帧以提供平滑的动画。关键帧动画的最简单形式是只提供起始帧和结束帧，让动画系统处理其余部分。

要在 UIKit 中使用关键帧动画，使用 animateKeyframesWithDuration:delay:options:animations:completion: 开始一个关键帧动画块。在动画块内，使用 addKeyframeWithRelativeStartTime:relativeDuration:animations: 设置每个重要参考帧——或者在此情况下，每个可动画的 UIView 属性——以及该特定帧的开始时间和持续时间。关键帧动画块将在适当的时间和持续时间按顺序动画。

关键帧与其他动画方法之间的一个关键区别：在关键帧动画中，开始时间和持续时间在 0.0 和 1.0 之间变化，表示动画进度的百分比。0.0 表示整体动画的开始，1.0 表示完整动画的结束。对于一个 2 秒的动画，开始时间为 0.5 对应动画中的 1 整秒。

配方 4-11 复制了配方 4-10 的功能，这次使用关键帧动画。不需要辅助类，代码也更容易编写、理解和管理。

## 配方 4-11 关键帧动画

```
- (void)bounce
{
    // 准备动画
    self.navigationItem.rightBarButtonItem.enabled = NO;
    bounceView.transform = CGAffineTransformMakeScale(0.0001f, 0.0001f);
    bounceView.center = RECTCENTER(self.view.bounds);

    // 开始关键帧动画
    [UIView animateKeyframesWithDuration:0.6
        delay:0.0
        options:UIViewKeyframeAnimationOptionCalculationModeCubic
        animations:^{
        // 隐含的第一个关键帧 – 当前视图（微小）
        // 第二个关键帧 – 使视图变大
        [UIView addKeyframeWithRelativeStartTime:0.0
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformMakeScale(1.15f, 1.15f);
        }];

        // 第三个关键帧 – 缩小到正常
        [UIView addKeyframeWithRelativeStartTime:0.5
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformIdentity;
        }];
        completion:^(BOOL finished) {
        [self enable:YES];
        }];
    }
}
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

```
[UIView animateWithDuration:0.3f
animations:restoreToOriginal completion:reenable}];
Completion bounceLarge = ^(BOOL finished){
[NSThread sleepForTimeInterval:0.5f]; // 短暂暂停
[UIView animateWithDuration:0.1f
animations:makeLarge completion:shrinkBack});
// 开始动画
[UIView animateWithDuration: 0.1f
animations:makeSmall completion:bounceLarge];
}
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 配方：关键帧动画

虽然嵌套动画块和完成块可用于创建相当高级的动画，但复杂性可能会迅速变得难以驾驭。在 iOS 7 中，苹果向 UIKit 引入了关键帧动画，这是一种适用于高级需求的强大动画。这些动画极大地简化了创建复杂效果（如配方 4-10 中的弹跳）的过程。关键帧动画此前需要深入 Core Animation，但现在，这个强大的动画工具可以直接从 UIKit 获取。

在传统的关键帧动画中，你提供动画序列的重要帧及其在动画中的预期时间戳，系统负责渲染所有中间帧以提供平滑的动画。关键帧动画的最简单形式是只提供起始帧和结束帧，让动画系统处理其余部分。

要在 UIKit 中使用关键帧动画，使用 animateKeyframesWithDuration:delay:options:animations:completion: 开始一个关键帧动画块。在动画块内，使用 addKeyframeWithRelativeStartTime:relativeDuration:animations: 设置每个重要参考帧——或者在此情况下，每个可动画的 UIView 属性——以及该特定帧的开始时间和持续时间。关键帧动画块将在适当的时间和持续时间按顺序动画。

关键帧与其他动画方法之间的一个关键区别：在关键帧动画中，开始时间和持续时间在 0.0 和 1.0 之间变化，表示动画进度的百分比。0.0 表示整体动画的开始，1.0 表示完整动画的结束。对于一个 2 秒的动画，开始时间为 0.5 对应动画中的 1 整秒。

