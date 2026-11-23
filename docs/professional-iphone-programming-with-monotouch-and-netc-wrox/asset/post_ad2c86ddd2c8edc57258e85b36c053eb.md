
location to save the recorded audio to, an NSDictionary containing recording settings, and an NSError object.

First you construct two NSObject arrays. The first object array contains NSNumber objects representing the settings values, and the second represents the settings keys. Using the NSDictionary static method FromObjectsAndKeys, you pass in the two arrays, which populate the settings NSDictionary.

Now that the settings dictionary is set, you want to set up a location for the audio file to be recorded to. Because the Documents folder is saved when an iPhone backup happens, you save it in there for this example. You can use the Environment.GetFolderPath method to get the Documents folder, and then you simply use the Path.Combine method to concatenate the Documents folder with the name of the audio file you want to save.

Once you have the AVAudioRecorder set up, you can call Record to start recording and then Stop to stop recording, or you can use the RecordFor method and pass in the amount of seconds you want to record. You use the FinishedRecording event to tell you when recording has finished so you can clean up the AVAudioRecorder you created. You can also check whether the audio file you just recorded exists and create a button that allows you to play the recorded file. Listing 10-18 shows how to record audio for 5 seconds.

### LISTING 10-18: Recording audio in code

```
var values = new NSObject[]
{
    NSNumber.FromFloat(44100.0f),
    NSNumber.FromInt32((int)AudioFileType.WAVE),
    NSNumber.FromInt32(12),
    NSNumber.FromInt32((int)AVAudioQuality.Max)
};

var keys = new NSObject[]
{
    AVAudioSettings.AVSampleRateKey,
    AVAudioSettings.AVFormatKey,
    AVAudioSettings.AVNumberOfChannelsKey,
    AVAudioSettings.AVEncoderAudioQualityKey
};

var settings = NSDictionary.FromObjectsAndKeys(values, keys);

var documentsFolder =
    Environment.GetFolderPath(Environment.SpecialFolder.Personal);
var audioUrl =
    NSUrl.FromFilename(Path.Combine(documentsFolder, "audio.wav"));

var error = new NSError();
var recorder = AVAudioRecorder.ToUrl(audioUrl, settings, out error);
recorder.FinishedRecording += delegate
{
using (var alert = new UIAlertView("Success", "Finished recording!",
 null,"Ok", null))
{
 alert.Show();
}

if(File.Exists(audioUrl.Path))
{
 var button = UIButton.FromType(UIButtonType.RoundedRect);
 button.Frame = new RectangleF(0f, 30f, 320f, 32f);
 button.SetTitle("Play recorded audio", UIControlState.Normal);
 button.TouchUpInside += delegate(object s, EventArgs e) {
 var audioPlayer = AVAudioPlayer.FromUrl(audioUrl);
 audioPlayer.Play();
 audioPlayer.FinishedPlaying += delegate(object sender,
 AVStatusEventArgs e)
 {
 audioPlayer.Dispose();
 });
 this.View.AddSubview(button);
 }
 recorder.Dispose();
};
recorder.RecordFor(5f);
```

## ANIMATION

Animation with the iPhone is a big topic and could quite easily be a book on its own. This chapter touches on a few of the key points on animation to get you on your way. The following examples show how to animate individual controls as well as how to animate with views.

### Creating Basic Animation

As a simple animation example, you are going to create a new text label and animate it to move from the top of the screen to the bottom.

To perform a basic animation like this one you need to be familiar with some important concepts:

- Key path: A path mapping to a layers property on a control. You can think of this like accessing properties with a string path rather than strongly typed properties.
- CALayer: The layer contains generic properties on an object such as the position, frame and opacity. This allows you to change the properties (such as setting the opacity) on a view through the layer properties.
- CABasicAnimation: A class that you use to animate a property on an object, like a text label's opacity or its Y position.

To get started, you want to create a `CABasicAnimation` object from a specific key path. The key path is a string that represents a `CALayer` property (when creating the animation, you are actually animating the `Layer` property of your object). A few examples of key paths would be `position.y`, `transform.translation.x`, and `opacity`. The following is a list of the possible properties that you can animate from a `CALayer`.

- anchorPoint
- backgroundColor
- borderColor
- borderWidth
- bounds
- contents
- contentsRect
- cornerRadius
- doubleSided
- hidden
- masksToBounds
- opacity
- position
- sublayers
- sublayerTransform
- transform
- zPosition

When you animate your layer, you use the key path and use `From`, `To`, and `By` properties to set up the animation.

Because you want to animate a label from the top of the screen to the bottom, you first should create the label and place it on to view. To animate the label going from the top of the view to the bottom of the view, you want to translate the label on the Y-axis to 420 (which is near the bottom of the iPhone). When creating the `CABasicAnimation` object, you use the static method `FromKeyPath` passing in `transform.translation.y` as the key path you will use. Setting the `To` property to 420 allows you to transform the label 420 pixels on the Y-axis (move the label 420 pixels down on the device). Because the `From` property is expecting a `NSNumber`, you can use a `float` with the `NSNumber.FromFloat` method to get this for you.

All animations last an explicit amount of time, so you want to set the `Duration` property. For this example it will be 3 seconds. You probably don't want the label left at the bottom of the screen so you can set the `AutoReverses` property to `true` so that when the animation finishes, it returns back to the top.

Now that the animation has been created, you can apply it to your label that you created first. Every `UIView` object has a `Layer` property that allows you to animate any `UIView` object you want. For this example, you will use the method `AddAnimation` on the `Layer` property and pass in your newly created animation and a unique key for the animation. Adding the animation to the layer starts the animation straight away.

You might want to trigger an event when an animation starts or finishes. You can do this by creating your own `CAAnimationDelegate` class and using this as the delegate for the animation you created. You override both the `AnimationStarted` and `AnimationStopped` methods to update the label's text to reflect the animation status.

### LISTING 10-19: A simple animation

```
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var label = new UILabel (new RectangleF (0f, 20f, 320f, 40f));
    label.TextAlignment = UITextAlignment.Center;
    label.Text = "Example Label";
    this.View.AddSubview (label);

    var animation = CABasicAnimation.FromKeyPath ("transform.translation.y");
    animation.To = NSNumber.FromFloat (420f);
    animation.Duration = 3;
    animation.AutoReverses = true;
    animation.Delegate = new MyAnimationDelegate (label);
    label.Layer.AddAnimation (animation, "moveToBottomAndBack");
}

...

public class MyAnimationDelegate : CAAnimationDelegate
{
    public UILabel Label { get; set; }

    public MyAnimationDelegate (UILabel label)
    {
        Label = label;
    }

    public override void AnimationStarted (CAAnimation anim)
    {
        Console.WriteLine ("Animation Started");
        Label.Text = "Animation Started";
    }

    public override void AnimationStopped (CAAnimation anim, bool finished)
    {
        Console.WriteLine ("Animation stopped.");
        Label.Text = "Animation Stopped";
    }
}
```

### Using UIView Animations

Using the basic animation class is a good way of providing simple animations to properties on a UIView. However, creating an individual animation for each property you want to modify can be quite verbose. Using static methods on the UIView class, you can animate a group of controls and properties in one animation.
