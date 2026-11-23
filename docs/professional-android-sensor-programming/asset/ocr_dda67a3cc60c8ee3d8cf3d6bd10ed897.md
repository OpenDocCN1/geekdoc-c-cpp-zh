This book describes how to program apps that process information from the following sensor types:

+   - **Location sensors:** Determine a device's location using a variety of sensors including GPS.
+   - **Physical sensors:** Detect device-specific properties such as orientation, acceleration, and rotation and environmental properties such as light, magnetic field, and barometric pressure.
+   - **NFC scanner:** Detects near field communication (NFC) tags and shares data with other NFC-enabled Android devices.
+   - **Camera:** Collects visual images.
+   - **Microphone:** Records audio.
+   - **Speech recognition:** Converts audio to text using a combination of recorded audio from the microphone and recognition algorithms.
+   - **External sensors:** Any sensor connected using the Android Open Accessory (AOA) mechanism.

# ## Selecting Sensing Tasks

Understanding how the sensors work helps you know which of your app's tasks can benefit from sensor-related input. It also helps you interpret the sensors' performance under various conditions and know their limitations. For example:

+   - **Location:** Knowing how various location sensors work, as described in Chapter 1, may lead you expect poor accuracy while a device is indoors.
+   - **Physical sensors:** Knowing information about what the physical sensors measure, as discussed in Chapter 5, can help you understand what inferences an app can reasonably make with the sensor output.

# ## Using API Boilerplate

In any app, acquiring sensor data requires similar code. Each kind of data requires different boilerplate. In many cases, is not trivial to initialize the API and acquire the data. This book provides code examples and libraries to help make it easier to implement. Some examples of the difficulties involved in using the APIs include:

+   - **Camera:** Before an app can analyze an image, it must acquire the image from the camera. However, using a device's camera requires handling device rotation, hardware constraints, and using the Camera and View objects properly. Chapters 12 and 13 describe abstract classes that handle these details.
+   - **NFC:** Using NFC involves understanding the various steps needed to read and write NFC tags and what data to put in them. Chapter 11 explains a complete code example that is easy to adapt.

# ## Collecting Sensor Data

Once an app can initialize and acquire sensor data, it then needs utilize the APIs to collect the data while the app is running. Data can be collected in different ways depending on how an app uses it. This book describes different ways to collect data for various tasks. Some examples include: