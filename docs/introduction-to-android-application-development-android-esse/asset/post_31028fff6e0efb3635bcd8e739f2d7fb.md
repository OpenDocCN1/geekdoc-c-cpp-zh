
![](img/931f28a06e14c31e8292242490ebd567_606_0.png)

Figure C.2 Using the Device Monitor Threads pane.

- 3. Click the green cylinder button (🔘) to display the heap information for that application. The statistics appear in the Heap pane. This data updates after every GC. You can also cause GC operations from the Heap pane using the button Cause GC.

- 4. On the heap pane, you can choose a specific type of object. The resulting graph in use displays at the bottom of the Heap pane, as shown in Figure C.3.

## Tip

When using the Allocation Tracker and Heap monitor, keep in mind that not all the memory your app uses will be accounted for in this view. This tool shows the allocations within the Dalvik VM. Some calls allocate memory on the native heap. For example, many image manipulation calls in the SDK will result in memory allocated natively and will not show up in this view.

## Prompting Garbage Collection

You can use Device Monitor to force GC to run by following these steps:

- 1. On the emulator or device, verify that the application you want to run GC for is running.

![](img/931f28a06e14c31e8292242490ebd567_607_0.png)

Figure C.3 Using the Device Monitor Heap pane.

- 2. In Device Monitor, find that application's package name in the Devices pane and highlight it.

- 3. Click the garbage can button ([icon]) to cause GC to run for the application. The results can be viewed in the Heap pane.

## Creating and Using an HPROF File

HPROF files can be used to inspect the heap and for profiling and performance purposes. You can use Device Monitor to create an HPROF file for your application by following these steps:

- 1. On the emulator or device, verify that the application you want the HPROF data for is running.

- 2. In Device Monitor, find that application's package name in the Devices pane and highlight it.

- 3. Click the HPROF button ([icon]) to create an HPROF dump to be generated for the application. The files will be generated in the captures/ directory, which is located inside the root directory of your application.

![](img/931f28a06e14c31e8292242490ebd567_608_0.png)

Figure C.4 Using the Memory Analyzer stand-alone tool to inspect converted HPROF profiling information.

Once you have Android-generated HPROF data, you can convert it to a standard HPROF file format using the Android SDK tool called hprof-conv. You can use whichever profiling tool you prefer to examine the information.

For example, in Figure C.4, you can see the converted HPROF dump response in the stand-alone tool called Memory Analyzer (mat).

> **Note**
>
> You can generate HPROF files in Android using several other methods. For example, you can do it programmatically using the Debug class. The monkey tool also has options for generating HPROF files as it runs. You can also generate HPROF files using Android Studio.

## Using the Allocation Tracker

You can use Device Monitor to monitor memory allocated by a specific Android application. The memory allocation statistics are updated on demand by the developer. Follow these steps to track memory allocations:

- 1. On the emulator or device, verify that the application you want to monitor is running.

![](img/931f28a06e14c31e8292242490ebd567_609_0.png)

Figure C.5 Using the Device Monitor Allocation Tracker pane.

- 3. Switch to the Allocation Tracker pane on the right pane.

- 4. Click the Start Tracking button to start tracking memory allocations and the Get Allocations button to get the allocations at a given time.

- 5. To stop tracking allocations, click the Stop Tracking button.

For example, in Figure C.5, we see the Allocation Tracker pane contents for an application running on the emulator.

The Android documentation has a brief tutorial on how to capture a heap dump with Device Monitor, including instructions on how to view the heap dump using the Memory Analyzer tool here: http://d.android.com/tools/debugging/debugging-memory.html#HeapDump. In addition, the Android developer website has a write-up on memory analysis at http://android-developers.blogspot.com/2011/03/memory-analysis-for-android.html.

## Viewing Network Statistics

You can use Device Monitor to analyze the network usage of your applications. This tool is useful for providing information about when your application performs network data transfers. The Android class TrafficStats is used to add network statistics analysis code to your application. To distinguish among different types of data transfers in your application, you simply apply a TrafficStats tag in your code before executing the transfer. Knowing network statistics should help you make better decisions about how to optimize your network data transfer code. In Figure C.6, we see the Network Statistics pane contents for a hardware device.

![](img/931f28a06e14c31e8292242490ebd567_610_0.png)

Figure C.6 Using the Device Monitor Network Statistics pane.

## Working with the File Explorer

You can use Device Monitor to browse and interact with the Android file system on an emulator or device (although it's somewhat limited on devices without root access). You can access application files, directories, and databases, as well as pull and push files to the Android system, provided you have the appropriate permissions.

For example, in Figure C.7, we see the File Explorer pane contents for the emulator.

## Browsing the File System of an Emulator or Device

To browse the Android file system, follow these steps:

- 1. In Device Monitor, choose the emulator or device you want to browse in the Devices pane.
- 2. Switch to the File Explorer pane. You see a directory hierarchy.
- 3. Browse to a directory or file location.

Table C.1 shows some important areas of the Android file system. Although the exact directories may vary from device to device, the directories listed are the most common.

Keep in mind that directory listings in the File Explorer might take a moment to update when contents change.

![](img/931f28a06e14c31e8292242490ebd567_611_0.png)

Figure C.7 Using the Device Monitor File Explorer pane.

## Table C.1 Important Directories in the Android File System

| Directory | Purpose |
|---|---|
| /data/app/ | Where Android APK files are stored. |
| /data/data/<packagename>/ | Application top-level directory; for example: /data/data/com.introtoandroid.myfirstandroidapp/. |
| /data/data/<packagename>/shared_prefs/ | Application shared preferences directory. Named preferences are stored as XML files. |
| /data/data/<packagename>/files/ | Application file directory. |
| /data/data/<packagename>/cache/ | Application cache directory. |
| /data/data/<packagename>/databases | Application database directory; for example: /data/data/com.introtoandroid.pettracker/databases/test.db. |
| /mnt/sdcard/ | External storage (SD card). |
| /mnt/sdcard/download/ | Where browser images are saved. |

**Note**
Some device directories, such as the /data directory, might not be accessible from the Device Monitor File Explorer.

## Copying Files from the Emulator or Device

You can use the File Explorer to copy files or directories from an emulator or a device file system to your computer by following these steps:

- 1. Using the File Explorer, browse to the file or directory to copy and highlight it.
- 2. From the top-right corner of the File Explorer, click the disk button with the arrow ([icon]) to pull the file from the device. Alternatively, you can pull down the drop-down menu next to the buttons and choose Full File.
- 3. Type in the path where you want to save the file or directory on your computer and click Save.

## Copying Files to the Emulator or Device

You can use the File Explorer to copy files to an emulator or a device file system from your computer by following these steps:

- 1. Using the File Explorer, browse to the file or directory to copy and highlight it.
- 2. From the top-right corner of the File Explorer, click the phone button with the arrow ([icon]) to push a file to the device. Alternatively, you can pull down the drop-down menu next to the buttons and choose Push File.
- 3. Select the file or directory on your computer and click open.

**Tip**
The File Explorer also supports some drag-and-drop operations. This is the only way to push directories to the Android file system; however, copying directories to the Android file system is not recommended because there's no delete option for them. You need to delete directories programmatically if you have the permissions to do so. Alternatively, the adb shell can be used with rmdir, but you still need permissions. That said, you can drag a file or directory from your computer to the File Explorer and drop it in the location you want.

## Deleting Files on the Emulator or Device

You can use the File Explorer to delete files (one at a time, and not directories) on the emulator or device file system. Follow these steps:

- 1. Using the File Explorer, browse to the file you want to delete and highlight it.
- 2. In the top-right corner of the File Explorer, click the red minus button ([icon]) to delete the file.
