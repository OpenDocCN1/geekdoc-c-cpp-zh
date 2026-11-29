
four states: locked levels, unlocked-but-not-played, unlocked-and-partially-played, and unlocked-and-mastered.

Recipe 2-1 uses a simple Boolean toggle (the `isOn` instance variable) to store the on/off state and to select the art used (in the `toggleButton` method) based on that state. You can easily expand this example for a wider range of art and button states by storing the state as an integer and providing a switch statement for art selection.

### Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 2.

## Recipe: Animating Button Responses

There’s more to `UIControl` instances than frames and target-action. All controls inherit from the `UIView` class. This means you can use `UIView` animation blocks when working with controls just as you would with standard views. Recipe 2-2 builds a toggle switch that zooms itself whenever a user touches it and returns to its original size when the touch leaves the control.

This recipe creates a livelier interaction element that helps focus greater attention on the control in question.

### Note

To add a little flare to your instances, note that buttons support delicious `NSAttributedString` values via `setAttributedTitleForState:`. Recipe 2-4, which follows later in this chapter, updates a segmented control’s text color using this method.

### Recipe 2-2 Adding UIView Animation Blocks to Controls

```
-(void)zoomButton:(id)sender
{
    // Slightly enlarge the button
    [UIView animateWithDuration:0.2f animations:^
    {
        button.transform =
        CGAffineTransformMakeScale(1.0f, 1.0f);
    }
}
```

```
-(void)relaxButton:(id)sender
{
    // Return the button to its normal size
    [UIView animateWithDuration:0.2f animations:^
    {
        button.transform = CGAffineTransformIdentity;
    }
}
```

```
-(void)toggleButton:(UIButton *)button
{
    self.isOn = self.isOn;
    if (self.isOn == self.isOn)
    {
        [button setTitle:@"On" forState:UIControlStateNormal];
        [button setTitle:@"On" forState:UIControlStateHighlighted];
        [button setBackgroundImage:BASEGREEN
        forState:UIControlStateNormal];
        [button setBackgroundImage:PUSHGREEN
        forState:UIControlStateHighlighted];
    }
    else
    {
        [button setTitle:@"Off" forState:UIControlStateNormal];
        [button setTitle:@"Off" forState:UIControlStateHighlighted];
        [button setBackgroundImage:BASERED
        forState:UIControlStateNormal];
        [button setBackgroundImage:PUSHRED
        forState:UIControlStateHighlighted];
    }
    [self relaxButton:button];
}
+ (instancetype)button
{
    PushButton *button =
    [PushButton buttonWithType:UIButtonTypeCustom];
// Add actions
[button addTarget:button action:@selector(toggleButton:)
forControlEvents:UIControlEventTouchUpInside];
[button addTarget:button action:@selector(zoomButton:)
forControlEvents:UIControlEventTouchDown |
UIControlEventTouchDragInside |
UIControlEventTouchDragEnter];
[button addTarget:button action:@selector(relaxButton:)
forControlEvents:UIControlEventTouchDragExit |
UIControlEventTouchCancel |
UIControlEventTouchDragOutside];
return button;
}
```

### Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 2.

## Recipe: Adding a Slider with a Custom Thumb

UISlider instances provide a control that allows users to choose a value by sliding a knob (called its thumb) between its left and right extents. You’ve seen sliders in the Music application, where the UISlider class is used to control volume.

Slider values default to 0.0 for the minimum and 1.0 for the maximum, although you can easily customize these in the IB Attributes inspector or by setting the minimumValue and maximumValue properties. To style the ends of the control, add a related pair of images (minimumValueImage and maximumValueImage) that reinforce those settings. For example, you might show a snowman on one end and a steaming cup of tea on the other for a slider that controls temperature settings.

You can also set the color of the track before and after the thumb as well as the thumb itself—by adjusting the minimumTrackTintColor, maximumTrackTintColor, and thumbTintColor properties. In iOS 7, setting the minimumTrackTintColor to nil defaults the area before the thumb to the tint color of the parent view. The other properties revert to their default color when set to nil.

The slider’s continuous property controls whether a slider continually sends value updates as a user drags the thumb. When set to NO (the default is YES), the slider sends an action event only when the user releases the thumb.

### Customizing UISlider

In addition to setting minimum and maximum images, the UISlider class lets you directly update its thumb component. You can set a thumb to whatever image you like by calling setThumbImage:forState:. Recipe 2-3 takes advantage of this option to dynamically build thumb images on-the-fly, as shown in Figure 2-4. The indicator bubble appears above the user’s finger as part of the custom-built thumb. This bubble provides instant feedback both textually (the number inside the bubble) and graphically (the shade of the bubble reflects the slider value, moving from black to white as the user drags).

### Note

When composing a UIView, iOS creates a bitmap for the view’s layer. The performance is approximately the same between using a custom view and using a custom-generated bitmap.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_90_0.png)

Figure 2-4 Core Graphics/Quartz calls enable this slider's thumb image to dim or brighten based on the current slider value. The text inside the thumb bubble mirrors that value. (As the user slides, the stretched icon adjusts its size to provide additional feedback as a sample of a target-action client in the recipe sample code.)

This kind of dynamically built feedback could be based on any kind of data. You might grab values from onboard sensors or make calls out to the Internet just as easily as you use the user's finger movement with a slider. No matter what live update scheme you use, dynamic updates are certainly graphics intensive—but it's not as expensive as you might fear. The Core Graphics calls are fast, and the memory requirements for the thumb-sized images are minimal.

This particular recipe assigns two thumb images to the slider. The bubble appears only when the slider is in use, for its UIControlStateHighlighted. In its normal state, namely UIControlStateNormal, only the smaller rectangular thumb appears. Users can tap on the thumb to review the current setting. The context-specific feedback bubble mimics the letter highlights on the standard iOS keyboard.

To accommodate these changes in art, the slider updates its frame at the start and end of each gesture. On being touched (UIControlEventTouchDown), the frame expands by 60 pixels in height. This extra space provides enough room to show the expanded thumb during interaction.

When the finger is removed from the screen (UIControlEventTouchUpInside or UIControlEventTouchUpOutside), the slider returns to its previous dimensions. This restores space to other objects, ensuring that the slider will not activate unless a user directly touches it.

### Adding Efficiency

Recipe 2-3 stores a previous value for the slider to minimize the overall computational burden on iOS. It updates the thumb with a new custom image when the slider has changed by at least 0.1, or 10% in value. You can omit this check, if you want, and run the recipe with full live updating. This provided reasonably fast updates even on a first-generation iPod touch unit. On recent iPhones and iPads, it has no performance issues at all.

This recipe also avoids any issues at the ends of the slider—namely when the thumb gets caught at 0.9 and won’t update properly to 1.0. In this recipe, a hard-coded workaround for values above 0.98 handles that particular situation by forcing updates.

## Recipe 2-3 Building Dynamic Slider Thumbs

```
/* Thumb.m */
// Create a thumb image using a grayscale/numeric level
UIImage *thumbWithLevel(float alevel)
{
    float INSET_AMT = 1.5f;
    CGRect baseRect = CGRectMake(0.0f, 0.0f, 40.0f, 100.0f);
    CGRect thumbRect = CGRectMake(0.0f, 40.0f, 40.0f, 20.0f);

    UIGraphicsBeginImageContext(baseRect.size);
    CGContextRef context = UIGraphicsGetCurrentContext();

    // Create a filled rect for the thumb
    [[UIColor darkGrayColor] setFill];
    CGContextAddRect(context, thumbRect);
    CGContextFillPath(context);

    // Outline the thumb
    [[UIColor whiteColor] setStroke];
    CGContextSetLineWidth(context, 2.0f);
    CGContextAddRect(context, thumbRect);
    CGContextSetRGBStrokeColor(context, 2.0f * INSET_AMT, 2.0f * INSET_AMT);
    CGContextStrokePath(context);
}
