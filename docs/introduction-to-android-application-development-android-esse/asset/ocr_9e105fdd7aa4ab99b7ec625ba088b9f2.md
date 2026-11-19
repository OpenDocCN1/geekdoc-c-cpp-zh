One hundred percent testing coverage is impossible, so QA must develop priorities thoughtfully. As we discussed in Chapter 18, “Learning the Development Workflow,” developing a device database can greatly reduce the confusion of mobile configuration management, help determine testing priorities, and keep track of physical hardware available for testing. Using AVD configurations, the emulator is also an effective tool for extending coverage to simulate devices and situations that would not be covered otherwise.

> **Tip**
> 
> If you have trouble configuring devices for real-life situations, you might want to look into the device “labs” available through some carriers. Instead of participating in launder programs, developers visit the carrier’s on-site lab where they can rent time on specific devices. Here, a developer can install an application and test it—not ideal for recurring testing but much better than not installing—and some labs are staffed with experts to help out with device-specific issues. In addition, there are various cloud-based device testing services you may utilize that allow you to deploy your application on hundreds of devices at once while performing automated testing. These cloud services have a cost associated with their use and could become very expensive very quickly.

# Determining Clean Starting State on a Device

There is currently no good way to “image” a device so that you can return to the same starting state again and again. The QA testing team needs to define what a “clean” device is for the purposes of test cases. This can involve a specific uninstall process, some manual cleanup, or sometimes a factory reset.

> **Tip**
> 
> Using the Android SDK tools, such as Android Device Monitor and ADB, developers and testers can have access to the Android file system, including application SQLLite databases. These tools can be used to monitor and manipulate data on the emulator. For example, testers might use the `sqlite3` command-line interface to “wipe” an application database or fill it with test data for specific test scenarios. For use on devices, you may need to “root” the devices first. Rooting a device is beyond the scope of this book, and we do not recommend doing so on test devices.

While we’re on the topic of “clean” states, there is another issue to consider: You may have heard that you can “root” most Android devices, allowing access to underlying device features not openly accessible through the public Android SDK. Certainly there are apps (and developers writing apps) that require this kind of access (some are even published on Google Play). Generally speaking, though, we feel that rooted devices do not make good testing and development devices for most teams. You want to develop and test on devices that resemble those in the hands of users; most users do not root their devices.

# Mimicking Real-World Activities

It is nearly impossible (and certainly not cost-effective for most companies) to set up a complete isolated environment for mobile application testing. It’s fairly common for