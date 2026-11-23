
for uniquely identifying an iPhone, assigned name, device model, operating system name, operating system version, and its physical device characteristics. These physical device characteristics include the device orientation, battery state, and the proximity sensor. Other pieces of the iPhone provide support, such as the networking stack that lets a program test whether an address is reachable, and the accelerometer, which lets a program know if a device is being shaken.

## RESPONDING TO ACCELERATION

The accelerometer is one of the most interesting features of the iPhone. The UrbanSpoon.com iPhone app, one of the original native applications for the iPhone, is a great example of using acceleration to return random restaurant data. With that app, you just shake your iPhone and the app finds a good restaurant nearby for you. The accelerometer is commonly used along with user interface elements, such as the UIPicker, to randomly retrieve data. By programming the iPhone to respond to acceleration events, you can refresh the data displayed to the user whenever they shake the iPhone.

## Accelerometer

In general, an accelerometer measures the proper acceleration of the device relative to freefall. The accelerometer in the iPhone provides changes in the XYZ axis which allows for a program to detect the orientation of the device and the movement of the device. Because the changes are provided in the XYZ axis, the acceleration can be calculated in a vector.

The MonoTouch framework makes it easy to access the accelerometer via the MonoTouch.UIKit namespace, which exposes the UIAccelerometer.SharedAccelerometer member. Instances of the class are accessed as a static, read-only member of the UIAccelerometer class.

## Using the XYZ Coordinate System

Understanding how the data is returned from the accelerometer is important. Multiple coordinate systems can be used. In the end, Apple has implemented the XYZ coordinate system for providing acceleration information. Figure 9-1 shows the iPhone within the coordinate system.

Assuming that the user is along the Z-axis, if the iPhone is moved toward or away from the user, acceleration occurs along the Z-axis. If the iPhone is moved left or right, acceleration occurs along the X-axis. If the iPhone is moved up or down, acceleration occurs along the Y-axis. The acceleration values can be determined along each axis. With each value known along an axis and the help of some math, the total magnitude of acceleration can be calculated as well as the direction of that acceleration at any given time.

![](img/8b5a616556444d23bb432b7d662a9d57_221_0.png)

## Coding with the Accelerometer

The accelerometer allows a program to read when the iPhone is moving and return data about the movement of the device. The iPhone OS and MonoTouch provide a software solution to integrating with the Accelerometer and handling acceleration events. The SharedAccelerometer is a shared C# object that provides access to the acceleration hardware on the device. Listing 9-1 shows how to handle acceleration events and to display that information to the user.

```
LISTING 9-1: Reading the accelerometer

// The name AppDelegate is referenced in the MainWindow.xib file.
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is invoked when the application has loaded its
    // UI and is ready to run.
    public override bool FinishedLaunching (UIApplication app, NSDictionary options)
    {
        // If you have defined a view, add it here:
        // window.AddSubview (navigationController.View);
        window.MakeKeyAndVisible ();

        //Accelerometer does not work in the Simulator.
        UIAccelerometer.SharedAccelerometer.UpdateInterval = 1 / 10;
        dataLabel.Text = String.Empty;
        UIAccelerometer.SharedAccelerometer.Acceleration += delegate(object sender,
            UIAccelerometerEventArgs e) {
            UIAcceleration acc = e.Acceleration;
            double thresholdValue = 2.0;
            double Velocity = Math.Sqrt(Math.Pow(acc.X, 2) +
                Math.Pow(acc.Y, 2) +
                Math.Pow(acc.Z, 2));
            string statusText = System.Environment.NewLine;
            if (Velocity > thresholdValue) {
                dataLabel.Text = "Velocity: " +
                Velocity.ToString() + strReturn +
                "* X: " + acc.X.ToString() + strReturn +
                "* Y: " + acc.Y.ToString() + strReturn +
                "* Z: " + acc.Z.ToString();
            }
        });
        return true;
    }
}
```

- The accelerometer returns changes in the X, Y, and Z directions. It is up to the developer to perform the math calculations to return the magnitude of the acceleration as well as the direction. The magnitude of the acceleration is calculated by adding the squares of the acceleration in the X, Y, and Z directions and then taking the square root of the sum.
- The Accelerometer is not available in the iPhone simulator. It can only be tested on an actual device.
- In this example, all that a user would have to do is shake the device and a result is displayed in the X, Y, Z directions along with the magnitude of the acceleration.
- Setting the UpdateInterval directly affects the device. The more times that acceleration events are handled, the more the battery on the device is drained.
- The UpdateInterval can only be within the hardware resolution of the device. If there are more requested updates per second than the hardware supports, the maximum number of hardware updates is performed. No error occurs if the UpdateInterval is too quick for the hardware that the application is running on.
- Unless the iPhone is perfectly motionless, it is most likely undergoing some amount of acceleration. The acceleration measured may or may not be significant. It is a good idea to put some type of threshold value so that the acceleration is only used when it is actually needed.
- Acceleration is not the same as velocity. Technically, acceleration is the rate of change of velocity over a unit of time, so they are related. The accelerometer measures acceleration, and from the acceleration it is possible to determine velocity. (That discussion of mathematics is beyond this book.) Thanks to some basic calculus, it is fairly easy to take the acceleration values along with its initial location and to then figure out the location of the iPhone as it moves around, even if no wireless connection is available.

## Using Acceleration for UI Input

As mentioned previously, the accelerometer can be used for user input. The UrbanSpoon app, which has a database of area restaurants, uses accelerometer to perform a random search for restaurants in an area. When the iPhone is shaken, a random restaurant type is displayed. The user can then change the values and perform a search.

Listing 9-2 displays a UIPicker with the values rotating. These images are loaded and displayed in a UIImagePicker. In this example, nine images are displayed, and these images are loaded in through an array of UIImages.

```
LISTING 9-2: Using acceleration to create the UrbanSpoon UI effect

//setting the Animation duration smaller makes the animation tend
//to run quicker.
imageViewPicker.AnimationDuration = .1;
imageViewPicker.Hidden = true;
//Load the images into the UIImageView []
UIImagePickerAnimationImages = new UIImage[] {
    UIImage.FromFile ("images/blur01.png"),
    UIImage.FromFile ("images/blur02.png"),
    UIImage.FromFile ("images/blur03.png"),
    UIImage.FromFile ("images/blur04.png"),
    UIImage.FromFile ("images/blur05.png"),
    UIImage.FromFile ("images/blur06.png"),
    UIImage.FromFile ("images/blur07.png"),
    UIImage.FromFile ("images/blur08.png"),
    UIImage.FromFile ("images/blur09.png")
};
UIAccelerometer.SharedAccelerometer.UpdateInterval = 1/10;
UIAccelerometer.SharedAccelerometer.Acceleration +=
```
