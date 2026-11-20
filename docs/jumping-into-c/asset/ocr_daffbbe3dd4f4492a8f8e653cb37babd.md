By default XCode provides a small sample program that you can start with. Let's compile and then run this sample program. All you need to do is click the “Run” button on the toolbar! The output will be displayed in the area that I’ve highlighted in green in this screenshot:

![](bbox=[0.12, 0.16, 0.88, 0.54])

And there you go—you've run your first program!

From here on out, whenever you have a sample program you want to run, you can either use the project we just created, or you can create a new project for it. In either case, when you want to add your own code, you can start by modifying the sample program that XCode creates in main.cpp.

# Troubleshooting

[This section uses screenshots from Xcode 3. I have noted where Xcode 3 and Xcode 4 are different.]

It's possible that your program will fail to compile for some reason, usually because of a compiler error (for example, perhaps a typo in the sample program or a real error in your own program). If this happens, then the compiler will display one or more compile error messages.

XCode displays compiler error messages directly along the source code, at the line where the error occurred. In the below example, I modified the original program so that instead of std::cout, it has simply c.