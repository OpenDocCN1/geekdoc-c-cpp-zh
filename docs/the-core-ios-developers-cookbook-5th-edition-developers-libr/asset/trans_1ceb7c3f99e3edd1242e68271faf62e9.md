

- NSFontAttributeName——提供一个 UIFont 实例。
- NSForegroundColorAttributeName——提供一个 UIColor 实例。
- NSShadowAttributeName——提供一个 NSShadow 实例，可用于指定阴影偏移、模糊半径和阴影颜色。
- NSUnderlineStyleAttributeName——提供一个 NSNumber 实例，用于包装所需的下划线数量。

例如，Recipe 2-4 将分段控件在其选中状态下的文本颜色设置为白色。每当该控件连续两次被选中时，文本颜色就会从白色变为红色。

## Recipe 2.4 创建一个响应第二次点击的分段控件子类

```
@class SecondTapSegmentedControl;

@protocol SecondTapSegmentedControlDelegate <NSObject>
- (void) performSegmentAction: (SecondTapSegmentedControl *) aDTSC;
@end

@interface SecondTapSegmentedControl : UISegmentedControl
@property (nonatomic, weak)
    id <SecondTapSegmentedControlDelegate> tapDelegate;
@end

@implementation SecondTapSegmentedControl

- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesEnded:touches withEvent:event];

    if (self.tapDelegate)
        [self.tapDelegate performSegmentAction:self];
}
@end
```

> 获取本配方的代码
> 
> 要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章对应的文件夹。

## 使用开关和步进器

`UISwitch` 对象提供了一个简单的开/关切换，让用户可以选择一个布尔值。开关对象包含一个单一的（可设置的）值属性，名为 `on`。该属性根据控件的当前状态返回 YES 或 NO。你可以通过直接更改属性值或调用 setOn:animated: 以编程方式更新开关的值，后者提供了一种为更改添加动画的方式：

```
- (void)didSwitch:(UISwitch *)theSwitch
{
    self.title = [NSString stringWithFormat:@"%@%@",
                  theSwitch.on ? @"On" : @"Off"];
}
```

```
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    // Create the switch
    UISwitch *theSwitch = [[UISwitch alloc] init];
    // Trigger on value changes
    [theSwitch addTarget:self action:@selector(didSwitch:)
        forControlEvents:UIControlEventValueChanged];
    [self.view addSubview:theSwitch];
    // Initialize to "off"
    theSwitch.on = NO;
    self.title = @"Off";
}
```

在此示例中，当开关更新时，它会更改视图控制器的标题。IB 提供的用于处理开关的选项相对较少。你可以启用它并设置其初始值，但除此之外没有太多可自定义的内容。当用户调整开关时，它会产生一个值更改事件。

### 注意

不要将 UISwitch 实例命名为 switch。请记住，switch 是 C 语言的保留字；它用于条件语句。这个简单的疏忽曾让许多 iOS 开发者栽了跟头。

UIStepper 类为滑块和开关提供了一种替代方案。滑块提供连续的值范围，开关提供简单的布尔开/关选择；步进器则介于两者之间。其实例呈现一对按钮，一个标记为 –，另一个标记为 +。它们会迭代地递增或递减 value 属性。

通常你会希望为控件指定一个范围，方法是将其 minimumValue 和 maximumValue 设置为一些合理的边界，这样控件就能与实际应用功能（如音量、速度和其他可测量的量）更紧密地关联起来。你不必这样做，但很少有使用场景会希望允许用户输入无界的变量。你可以通过将 wraps 属性设置为 YES 来让步进器“循环”。当值超过最大值或低于最小值时，值会根据按下的按钮从最小值循环到最大值，或从最大值循环到最小值。

默认情况下，步进器会自动重复。也就是说，只要用户按住其中一个按钮，它就会持续变化。你可以通过将 autorepeat 属性设置为 NO 来禁用此功能。每次点击时值变化的量由 stepValue 属性控制。绝不要将 stepValue 设置为 0 或负数，否则会引发运行时异常。

你可以使用着色颜色属性和自定义图像来配置开关和步进器的界面。对于开关，这包括用于自定义着色的 onTintColor、tintColor 和 thumbTintColor 属性，以及用于自定义图像的 onImage 和 offImage 属性。UIStepper 包括 tintColor，以及分隔符、递增和递减图像，你可以按状态配置这些图像。

## Recipe：子类化 UIControl

UIKit 提供了许多预构建控件，你可以直接在应用中使用它们。有按钮、开关、滑块等等。但为什么要止步于此呢？你不必局限于 Apple 提供的项目。为什么不创建自己的控件呢？

Recipe 2-5 演示了如何通过子类化 UIControl 从零开始构建新控件。此示例创建了一个简单的颜色选择器。它让用户通过在控件内触摸或拖动来选择颜色。当用户左右移动时，颜色会改变色相。上下移动则调整颜色的饱和度。颜色的亮度和 alpha 级别固定为 100%。

这是一个非常简单的控件，因为除了获取触摸的 x 和 y 坐标之外，几乎不涉及其他交互。它提供了一个基本示例，展示了子类化 UIControl 所涉及的大多数开发问题。

那么为什么要构建自定义控件呢？首先，你可以设置自己的设计风格。你放入界面的元素能够也应该与你的应用美学相匹配。如果 Apple 预构建的开关、滑块和其他 GUI 元素不能自然地融入你的界面，那么自定义构建的控件可以在不牺牲设计一致性的情况下满足应用的需求。

其次，你可以创建 Apple 未提供的控件。无论是通过滑动一系列星星来选择评分，还是从一组弹出式蜡笔中选择颜色，自定义控件都让你的应用能够与用户进行超越 SDK 中系统提供的按钮和开关的交互。通过子类化 UIControl，可以轻松构建独特而醒目的交互元素。

最后，自定义控件允许你添加无法直接或通过子类化访问的功能。只需相对较少的工作，你就可以从零开始构建自己的按钮和步进器，这意味着你可以完全按照自己的意愿调整它们的交互方式。

始终让你的自定义项目在视觉上区别于系统提供的项目。不要触犯 HIG 相关问题。当你确实使用了外观相似的项目时，你可能希望在向 App Store 提交应用时向 Apple 添加一条说明。要清楚地表明你创建了一个新类，而不是使用私有 API 或以不符合 App Store 安全要求的方式访问 Apple 的对象。即便如此，你也可能因为创建了可能“混淆”最终用户的项目而被拒绝。

### 创建控件

构建 `UIControl` 的过程通常涉及四个不同的步骤。正如 Recipe 2-5 所演示的，你首先通过子类化 `UIControl` 来创建一个新的自定义类。在该类中，你在初始化方法中布局控件的外观。接下来，你构建方法来跟踪和解释触摸，最后通过生成事件和视觉反馈来完成。

几乎所有控件都提供某种值。例如，开关有 `isOn`，滑块有浮点型的 `value`，文本字段提供 `text`。你在自定义控件中提供的值类型可以是任意的。它们可以是整数、浮点数、字符串，甚至是（如 Recipe 2-5 中那样）颜色。

在 Recipe 2-5 中，控件布局基本上是一个彩色矩形。更复杂的控件需要更复杂的布局，但即使是像这里所示的简单布局，也能提供连贯的最终用户体验所需的全部触摸交互空间和反馈。

### 跟踪触摸

`UIControl` 实例使用一组内置方法来处理触摸。这些方法使控件能够在触摸与控件对象交互的整个过程中跟踪触摸：

- `beginTrackingWithTouch:withEvent:`——当触摸进入控件边界时调用。
- `continueTrackingWithTouch:withEvent:`——当触摸保持在控件边界内时，通过重复调用跟踪触摸。
- `endTrackingWithTouch:withEvent:`——处理该事件的最后一次触摸。
- `cancelTrackingWithEvent:`——管理触摸取消。

通过在 `UIControl` 子类中实现这些方法中的任意或全部，来添加你的自定义控件逻辑。Recipe 2-5 使用 begin 和 continue 方法来定位用户触摸并跟踪它，直到触摸被抬起或以其他方式离开控件。

### 派发事件

控件使用 target-action 对来传达由事件触发的更改。当你构建新控件时，你必须决定你的对象将生成何种事件，并添加代码来触发这些事件。

通过调用 `sendActionsForControlEvents:` 为你的自定义控件添加派发功能。此方法让你可以向控件的 target 发送事件（例如 `UIControlEventValueChanged`）。控件通过向 `UIApplication` 单例发送消息来传递这些更新。正如 Apple 所指出的，应用程序充当所有消息的集中派发点。

