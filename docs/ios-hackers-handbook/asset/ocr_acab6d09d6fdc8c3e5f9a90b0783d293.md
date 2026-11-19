**NOTE** Special thanks to Jon Oberheide and Pavel Malik for helping with this.

The app was supposed to be a stock ticker program. Otherwise, besides calling dlopen/dlsym by way of function pointers rather than directly, he did not go out of his way to hide what the program did. There was a large portion of code that would never get executed during testing by Apple (because he did not put a library in the place the app called out to); that code did much pointer manipulation, mmapd a file with RWX permissions, and proceeded to load the library. See Figure 4.11.

![](bbox=[0.16, 0.28, 0.73, 0.65])

Figure 4.11: The InstaStock program contains code that can load arbitrary unsigned code in the App Store.

He even submitted it under his own name! After a weeklong review of the app, it was approved by Apple and made available in the App Store. Clearly, the App Store review process is not too thorough from a security perspective.

# Summary

In this chapter you learned about the importance of code signing on iOS, and how it makes attacks harder, and greatly limits malware on the platform. This was followed by a walkthrough of the code, both from the XNU kernel as well