# LISTING 10-4 (continued)

```
android:resource="@xml/accessory_filter" />
</activity>
</application>
</manifest>
```

In the BaseActivity class, there are two other differences to between 2.3.4 and 3.1 devices, because the android.hardware.usb package is written in such a way that it must instantiate UsbManager and UsbAccessory objects differently from how you do it if you are using the library.

If you're using a 2.3.4 Android phone, you should obtain a reference to UsbManager and UsbAccessory in the following way:

```
import com.android.future.usb.UsbAccessory;
import com.android.future.usb.UsbManager;
UsbManager manager = UsbManager.getInstance(this);
UsbAccessory accessory = UsbManager.getAccessory(intent);
```

If you're using a 3.1+ Android phone or tablet, you should obtain a reference to UsbManager and UsbAccessory in the following way:

```
import com.android.hardware.usb.UsbAccessory;
import com.android.hardware.usb.UsbManager;
UsbManager manager = (UsbManager) getSystemService(Context.USB_SERVICE);
UsbAccessory accessory = (UsbAccessory)
intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
```

The full code follows in Listing 10-5 but here are some highlights that may need some elaboration for all AOA projects.

# Communication between Arduino and Android

If you are wondering what the protocol is that allows the Arduino to speak to the Android device, and vice versa, you may be interested to know that it simply uses an instance of an Android FileInputStream when reading sensor data from a connected Arduino device (and FileOutputStream when writing commands to the Arduino device). This is very similar to using native OS protocols to read and write from a system file or buffer where, instead of a file, it's a microcontroller!

Because these code statements are not in the same method, the following are some statements to keep an eye out for in BaseActivity.java:

+   In the openAccessory() method:

```
mFileDescriptor = mUsbManager.openAccessory(accessory);
// ...
FileDescriptor fd = mFileDescriptor.getFileDescriptor();
mInputStream = new FileInputStream(fd);
```

+   And in the run() method:

```
ret = mInputStream.read(buffer);
```