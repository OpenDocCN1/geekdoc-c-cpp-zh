comes from an unknown publisher. However, it is not strictly necessary if you want to create a deployment package purely for evaluation and test purposes.

As with any other type of .NET application, the easiest way to publish an MAUI app is via an IDE. You can do it via the CLI too, but the process will be more involved. To publish your application from Visual Studio, all you have to do is select your main application project in Solution Explorer, right-click on it, and click Publish. You will then be prompted to select the distribution method, as shown in figure 4.10:

![](bbox=[0.31, 0.3, 0.68, 0.54])

Figure 4.10: Selecting distribution mode while publishing a MAUI Windows app

Then, you will be presented with the option of selecting a package signing method, which you will need to perform to make your package production ready. Following this, you will be able to specify the CPU architecture for your package. And you can just follow all the steps to complete the package-generation process.

This covers the process of running and deploying MAUI applications on a Windows desktop. Next, we will have a look at how to build MAUI mobile apps for Android.

# Using MAUI to build mobile apps

You can build MAUI apps for Android by using any machine with any operating system, as long as it supports either the ability to connect a real Android device to it and run it in developer mode or use emulators. So, let us now learn how to set up our development environment so we can start building mobile applications on it.