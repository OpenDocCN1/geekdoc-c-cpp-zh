# Device-Specific Development

Each iOS device represents a meld of unique, shared, momentary, and persistent properties. These properties include the device's current physical orientation, its model name, its battery state, and its access to onboard hardware. This chapter looks at devices—from their build configuration to their active onboard sensors. It provides recipes that return a variety of information items about the unit in use. You'll read about testing for hardware prerequisites at runtime and specifying these prerequisites in the application's Info.plist file. You'll discover how to solicit sensor feedback via Core Motion and subscribe to notifications to create callbacks when sensor states change. You'll read about adding screen mirroring and second-screen output and about soliciting device-specific details for tracking. This chapter covers the hardware, file system, and sensors available on the iPhone, iPad, and iPod touch and helps you programmatically take advantage of these features.

# Accessing Basic Device Information

The UIDevice class exposes key device-specific properties, including the iPhone, iPad, or iPod touch model being used, the device name, and the OS name and version. It's a one-stop solution for pulling out certain system details. Each method is an instance method, which is called using the UIDevice singleton, via [UIDevice currentDevice].

The system information you can retrieve from UIDevice includes these items:

+   * **systemName**—This property returns the name of the operating system currently in use. For current generations of iOS devices, there is only one OS that runs on the platform: iPhone OS. Apple has not yet updated this name to match the general iOS rebranding.

+   * **systemVersion**—This property lists the firmware version currently installed on the unit: for example, 4.3, 5.1.1, 6.0, 7.0.2, and so on.