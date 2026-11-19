| Hardware Property Option | Description | Default Value |
| :--- | :--- | :--- |
| D-pad support<br>hw.dpad | Directional pad exists on the device | Yes |
| GSM modem support<br>hw.gsmModem | GSM modem exists on the device | Yes |
| Camera support<br>hw.camera | Camera exists on the device | No |
| Camera pixels (horizontal)<br>hw.camera.maxHorizontalPixels | Maximum horizontal camera pixels | 640 |
| Camera pixels (vertical)<br>hw.camera.maxVerticalPixels | Maximum vertical camera pixels | 480 |
| GPS support<br>hw.gps | GPS exists on the device | Yes |
| Battery support<br>hw.battery | Device can run on a battery | Yes |
| Accelerometer support<br>hw.accelerometer | Accelerometer exists on the device | Yes |
| Audio recording support<br>hw.audioInput | Device can record audio | Yes |
| Audio playback support<br>hw.audioOutput | Device can play audio | Yes |
| SD card support<br>hw.sdCard | Device supports removable SD card | Yes |
| Cache partition support<br>disk.cachePartition | Device supports cache partition | Yes |
| Cache partition size<br>disk.cachePartition.size | Device cache partition size in megabytes | 66MB |
| Abstracted LCD density<br>hw.lcd.density | Generalized screen density | 160 |

# Launching the Emulator with a Specific AVD

After you have configured the AVD you want to use, you are ready to launch the emulator. Although there are a number of ways to do this, here are four methods you will likely use on a regular basis:

+   - From within Android Studio, you can configure the application's Run/Debug configurations to use a specific AVD.
+   - From within Android Studio, you can configure the application's Run/Debug configurations to enable the developer to choose an AVD manually upon launch from a chooser dialog.