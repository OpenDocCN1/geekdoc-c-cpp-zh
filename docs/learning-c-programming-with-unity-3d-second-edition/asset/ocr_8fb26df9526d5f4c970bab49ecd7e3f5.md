The parts that come together to help build games in Unity are the C# language version and the .NET run time version. Both the language and .NET have different update schedules and version numbers. As of October 2018, NET was up to version 4.7.2, thus Unity supports version 4.x keeping up with the latest features. C# at the same time saw a release on May 2018, bringing it up to version 7.3 to match features supported in the latest .NET.

As confusing as this might seem, the engineers at Unity are now trying to keep their version of the Unity.NET run-time up to date. Before 2017, this wasn't the case. Unity was using the Mono Runtime, which was behind the official standard, so for several years Unity was stuck on .NET version 2 and many features of the programming language were left out. Thankfully, this is no longer the case.

The Mono compiler was first developed by Miguel de Icaza, Ravi Pratap, Martin Baulig, and Raja Harinath. The compiler had many other contributors that helped improve and standardize how the internal work. Many improvements are continuously added every year.

Unity uses its own .NET run time. The latest version of Unity is compatible with the latest features of the C# language. There are a few things to keep in mind when looking at compatibility across different platforms. Now that you're learning C#, you'll be able to use your new language skills to build apps for practically every modern platform, with caviots.

In an effort to maintain cross-platform compatibility, Unity 3D utilizes Mono 4.x, though this is a recent addition. It's this broad platform compatibility that enables Unity 3D to support practically every form of distribution, including browsers, phones, and the most common PC operating systems.

Another commonly used framework is Oracle Systems' Java. Java has taken on many different forms and supports many different devices, including Blue-ray players and other more specific embedded systems. Because of Apple's strict platform requirements, Java has been greatly barred from iOS. Because of this restriction, C# is a better choice for developing mobile games. If you intend to write programs specifically for iOS, you would need to learn Objective-C or Swift. These languages are exclusive to Apple products.

After you write code, a compiler interprets the code and converts it into machine-readable language. The compiler first parses or converts your human-readable code into a computer-readable format called an intermediate language.

When your code is parsed, it's scanned for errors and syntax. Once this passes, various optimizations are applied. Extraneous comments, unreachable code, and unused variables are omitted during this conversion. Finally, the intermediate language is generated, which is then converted into machine code specific to the central processing unit (CPU) and operating system.

In the case with Unity 3D, the C# compiler eventually builds a file that is compiled just before the game begins. This library works similar to the libraries that you include in your own C# code. Because the code written for Unity 3D is based on MonoBehaviour, Unity 3D is able to make its connections into your code.

You may have become used to the fact that one operating system cannot normally run an application built for another operating system. For instance, you can't natively run an application built for Android on your PC. Even more difficult is emulating another CPU architecture altogether. This is because the binary executable that is produced by a compiler needs to know what to convert your language into ahead of time.

# 7.4 Function Overloading

Overloading, in the programming sense, means use of the same function name with different parameter values. Functions, so far, have had a single purpose once they're written. This most directly relates to the parameters which we give them. For example, consider the following.

# 7.4.1 A Closer Look at Functions

Open the FunctionOverloading_Scene and find the script attached to the FunctionOverloading Game Object. If we consider the following code for a moment, it looks like we're trying to write a function that returns half the value of a number fed into the parameter.