specifying a particular GUI widget, the text, description, or index associated with the widget may be used to uniquely identify the widget.

The implementation of the touch event keywords first requires to locate the GUI widget triggered by the touch event and then calculate the X and Y coordinates of the touch. In the proposed test library, the coordinates would be the center point of the widget on the device screen. With this information, an event (i.e., a MotionEvent object) corresponding to the one specified in the touch event keyword can be created and sent to the Android system. This event will be delivered to the appropriate widget by the Android system so that the actions designed by the keyword will be performed.

# – Key Event Keywords

The key event keywords are used to specify the key press actions on the device, such as pressing the physical Back key, pressing the physical Menu key, and long pressing the physical Home key. The implementation of the key event keywords is first to obtain the key code of the key being pressed. Then, a corresponding key event (i.e., KeyEvent object) is created and sent to the Android system.

+   • Sensor Event Keywords

The sensor event keywords are designed to set and get the data related to Android sensor events, such as setting the GPS coordinates and getting the values of the light sensor. This enables the proposed test library to support the tests for the applications involving device motion, environment, or position. Currently, most of the supported sensor event keywords can only acquire the sensor data to verify if the values of sensors meet the user expectations. Moreover, the implementation of these sensor event keywords basically is through a RobotDroid Agent on the device. This Agent will listen to the sensor events of interest and retrieve the sensor data periodically.

+   • Utility Keywords

The utility keywords are designed to provide the utilities to facilitate the tests. This includes the configurations of the test environments, devices, and networks. The utilities regarding the setup and teardown of tests are also provided. Moreover, other utilities for installing, uninstalling, starting, and stopping the AUT are provided. The utility keywords are mainly implemented as Android system function calls using the Activity Manager and Package Manager of Android system. They will be executed on the device using shell commands through ADB (Android Debugging Bridge) [19].

+   • User-defined Keywords

The user-defined keywords allow users to define their keywords based on existing keywords. This increases the flexibility of the test library and enables the extension of keywords. Basically, a user-defined keyword is implemented as a function call to an existing test case defined with built-in and/or other user-defined keywords.