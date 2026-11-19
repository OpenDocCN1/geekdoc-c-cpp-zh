# Debugging Your Application on Hardware

You have mastered running applications in the emulator. Now let's put the application on real hardware. This section discusses how to install the application on a Nexus 4 device with Android 5.1.1. To learn how to install on a different device or different Android version, read http://d.android.com/tools/device.html.

Connect an Android device to your computer via USB and relaunch the application using the Debug option. You should now see a real Android device listed as an option in the Choose Device dialog (see Figure 3.24).

Choose the Android device and you'll see that the My First Android App application gets loaded onto the Android device and launched, just as before. Provided you have enabled the development debugging options on the device, you can debug the application here as well. To allow USB debugging, go to the Settings application, then choose Developer Options, and under Debugging, turn on USB debugging. A dialog prompt will appear (see Figure 3.25) requesting that USB debugging be allowed. Click OK to allow debugging.

Once the USB-connected Android device is recognized, you may be prompted with another dialog asking you to confirm the development computer's RSA key fingerprint. If so, select the option Always allow from this computer and click OK (see Figure 3.26).

![](bbox=[0.18, 0.46, 0.76, 0.87])

Figure 3.24 Choose Device dialog with a USB-connected Android device listed.