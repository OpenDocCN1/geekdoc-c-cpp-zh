

## CREDITS

| Role | Name |
|------|------|
| **EXECUTIVE EDITOR** | 罗伯特·埃利奥特 |
| **PROJECT EDITOR** | 布莱恩·赫尔曼 |
| **TECHNICAL EDITOR** | 吉姆·斯蒂尔 |
| **PRODUCTION EDITOR** | 克里斯汀·穆格诺洛 |
| **COPY EDITOR** | 金伯利·A·科弗 |
| **EDITORIAL MANAGER** | 玛丽·贝丝·韦克菲尔德 |
| **FREELANCER EDITORIAL MANAGER** | 罗斯玛丽·格雷厄姆 |
| **ASSOCIATE DIRECTOR OF MARKETING** | 大卫·梅休 |
| **MARKETING MANAGER** | 阿什莉·祖彻 |
| **BUSINESS MANAGER** | 艾米·奈斯 |
| **PRODUCTION MANAGER** | 蒂姆·泰特 |
| **VICE PRESIDENT AND EXECUTIVE GROUP PUBLISHER** | 理查德·斯瓦德利 |
| **VICE PRESIDENT AND EXECUTIVE PUBLISHER** | 尼尔·埃德 |
| **ASSOCIATE PUBLISHER** | 吉姆·米纳特尔 |
| **PROJECT COORDINATOR, COVER** | 凯蒂·克罗克 |
| **PROOFREADER** | 乔什·蔡斯，Word One New York |
| **INDEXER** | 罗伯特·斯旺森 |
| **COVER DESIGNER** | 瑞安·斯尼德 |
| **COVER IMAGE** | © Antonis Papantonion / iStockPhoto |

## ACKNOWLEDGMENTS

**WE WOULD LIKE TO THANK** David Hutchinson, Pearl Chen, and Jon Webb for providing content and guidance throughout the process of authoring this book. Their expertise in physics, AOA, NFC, and image processing allowed us to describe some exciting ways to use Android in a level of detail we would have otherwise been unable to achieve.

We would like to thank our editors for inspiring us to write the book and their hard work in making us sound more human-like and less like little green robots.

Finally, we could not have written this book without the help of people in the Android developer community who share and help us all work towards a common goal. We hope this book and its code help to repay the favor.

## CONTENTS

- INTRODUCTION xxvii

## PART I: LOCATION SERVICES

### CHAPTER 1: INTRODUCING THE ANDROID LOCATION SERVICE 3

- Methods Used to Determine Location 3
- GPS Provider 4
- How It Works 4
- GPS Improvements 5
- Limitations 6
- Controlling GPS 7
- Network Provider 8
- Using Wireless Network Access Points 8
- Using Cell IDs 9
- Summary 10

### CHAPTER 2: DETERMINING A DEVICE'S CURRENT LOCATION 11

- Know Your Tools 12
- LocationManager 12
- LocationProvider 13
- Location 13
- Criteria 13
- LocationListener 15
- Setting up the Android Manifest 15
- Determining the Appropriate Location Provider 15
- GPS Location Provider 16
- Network Location Provider 16
- Passive Location Provider 16
- Accuracy versus Battery Life 17
- Receiving Location Updates 18
- Receiving Location Updates with a LocationListener 18
- Receiving Location Updates with a Broadcast Intent 18
- Implementing the Example App 18
- Implementing LocationListener 18
- onLocationChanged() 19
- onProviderDisabled() and onProviderEnabled() 19
- onStatusChanged() 20
- Obtaining a Handle to LocationManager 20
- Requesting Location Updates 23
- Cleaning up After Yourself 25
- Launching the Location Settings Activity 25
- Summary 26

### CHAPTER 3: TRACKING DEVICE MOVEMENT 27

- Collecting Location Data 28
- Receiving Location Updates with a Broadcast Receiver 28
- Extending BroadcastReceiver 29
- Registering the BroadcastReceiver with Android 30
- Requesting Location Updates with a PendingIntent 32
- One Intent, Multiple Receivers 33
- Why Not Use a Service? 34
- Viewing the Tracking Data 35
- Google Map Library Components 36
- MapView 37
- OverlayItem 37
- ItemizedOverlay 38
- MapActivity 40
- Filtering Location Data 40
- Continuous Location Tracking and Battery Life 43
- Reducing Location Update Frequency 43
- Limiting Location Providers 44
- Summary 44

### CHAPTER 4: PROXIMITY ALERTS 45

- App Structure 45
- Geocoding 46
- android.location.Geocoder 46
- Reading the Geocoded Response 48
- Setting a Proximity Alert 50
- Responding to a Proximity Alert 53
- Proximity Alert Limitations 55
- Battery Life 55
- Permissions 56
- More Efficient Proximity Alert 56
- ProximityAlertService 56
- Summary 61

## PART II: INFERRING INFORMATION FROM PHYSICAL SENSORS

### CHAPTER 5: OVERVIEW OF PHYSICAL SENSORS 65

### Definitions 66

- Android Sensor API 68
- SensorManager 68
- Sensor 68
- Sensor Rates 69
- Sensor Range and Resolution 70
- SensorEventListener 71
- SensorEvent 71
- Sensor List 71
- SensorList 72
- The Manifest File 72
- SensorListActivity 73
- SensorSelectorFragment 74
- SensorDisplayFragment 76

### Sensing the Environment 84

- Sensor.TYPE_LIGHT 84
- Sensor.TYPE_PROXIMITY 85
- Sensor.TYPE_PRESSURE 86
- Absolute Altitude 87
- Relative Altitude 87
- Mean Sea-Level Pressure (MSLP) 87
- Where to Find MSLP 88
- Sensor Units 88
- Sensor Range 88
- Common Use Cases 88
- Sensor.TYPE_RELATIVE_HUMIDITY 89
- Sensor.TYPE_AMBIENT_TEMPERATURE 89
- Sensor.TYPE_TEMPERATURE 89

### Sensing Device Orientation and Movement 90

- Coordinate Systems 90
- Global Coordinate System 91
- Device Coordinate System 91
- Angles 91
- Sensor.TYPE_ACCELEROMETER, TYPE_GRAVITY, and TYPE_LINEAR_ACCELERATION 92
- Sensor Units and Resolution 93
- Sensor.TYPE_GYROSCOPE 94
- Sensor Units 94
- Sensor Range 94
- Sensor.TYPE_MAGNETIC_FIELD 94
- Sensor Units, Range, and Resolution 95
- Sensor.TYPE_ROTATION_VECTOR 97
- SensorManager.getOrientation() 98
- SensorManager.getInclination() 101
- Sensor Fusion Schemes 101
- Summary 102

### CHAPTER 6: ERRORS AND SENSOR SIGNAL PROCESSING 103

### Definitions 104

- Accuracy and Precision 104
- Types of Errors 105
- Human Error, Systematic Error, and Random Error 105
- Noise 105
- Drift 105
- Zero Offset (or "Offset," or "Bias") 105
- Time Delays and Dropped Data 105
- Integration Error 106
- Techniques to Address Error 107
- Re-zeroing 107
- Filters 107
- Sensor Fusion 107

### Filters 107

- Low-Pass 107
- Weighted Smoothing 108
- Simple Moving Average (SMA) 108
- Choosing the Smoothing Parameter 111
- Averaging: Smoothness vs. Response Time 111
- Simple Moving Median (SMM) 111
- High-Pass 111
- Inverse Low-Pass Filter 112
- Bandpass 113
- Introducing Kalman Filters 114
- A Better Determination of Orientation by Using Sensor Fusion 115
- Sensor Fusion: Simple vs. Proprietary 115
- Proprietary Sensor Fusion 116
- Simple Sensor Fusion: The Balance Filter 117
- Summary 119

### CHAPTER 7: DETERMINING DEVICE ORIENTATION 121

- Previewing the Example App 121
- Determining Device Orientation 122
- Gravity Sensor 123
- Accelerometer and Magnetometer 123
- Gravity Sensor and Magnetometer 124
- Rotation Vector 124
- Implementation Details 125
- Processing Gravity Sensor Data 130
- Processing Accelerometer and Magnetic Field Data 130
- Processing Rotation Vector Data 132
- Notifying the User of Orientation Changes 135
- NorthFinder 143
- Summary 146

### CHAPTER 8: DETECTING MOVEMENT 147

- Acceleration Data 148
- Accelerometer Data 148
- Linear Acceleration Sensor Data 150
- Data While Device Is in Motion 150
- Total Acceleration 153
- Implementation 153
- DetermineMovementActivity 153
- AccelerationEventListener 156
- Summary 159

### CHAPTER 9: SENSING THE ENVIRONMENT 161

- Barometer vs. GPS for Altitude Data 162
- Example App Overview 162
- Implementation Details 163
- GPS-Based Altitude 169
- Barometric Pressure—Based Altitude 170
- Relative Altitude 177
- Summary 187

### CHAPTER 10: ANDROID OPEN ACCESSORY 189

- A Short History of AOA 189
- USB Host Versus USB Accessory 190
- Electrical Power Requirements 190
- Supported Android Devices 190
- The Android Development Kit (ADK) 191
- Hardware Components 194
- Software Components 195
- AOA Sensors versus Native Device Sensors 196
- AOA Beyond Sensors 196
- AOA Limitations 196
- AOA and Sensing Temperature 197
- Implementation 198
- Requirements 198
- Getting Started with the Arduino Software 198
- Arduino Sketch 199
- Android Code 205
- Communication between Arduino and Android 208
- Taking an Android Accessory to the Consumer Market 215
- Summary 216

## PART III: SENSING THE AUGMENTED, PATTERN-RICH EXTERNAL WORLD.

### CHAPTER 11: NEAR FIELD COMMUNICATION (NFC) 219

- What Is RFID? 220
- What Is NFC? 222
- The NDEF Data Format 223
- How and Where to Buy NFC Tags 224
- NDEF-compatible NFC Tags 224
- Storage Size versus Price versus Security Trade-off 224
- Write Protection 226
- Form Factor 226
- Retailers 227
- General Advantages and Disadvantages of NFC 227
- Low Power and Proximity Based 228
- Small, Short Data Bursts 228
- Singular Scanning 229
- Security 229
- Card Emulation 229

