Depending on your environment, you may need to modify the post-build event to ensure that the correct path to sn.exe is specified.

The first line skips verification for the compiled application. However, Visual Studio uses an additional vshost file to bootstrap the application when it executes. This also needs to be registered to skip verification when launching a debugging session.

# APPLICATION MONITORING AND MANAGEMENT

The version of Dotfuscator that ships with Visual Studio 2017 has a lot of functionality for adding run-time monitoring and management functionality to your applications. As with obfuscation, these capabilities are injected into your application as a post-build step, which means you typically don't need to modify your source code in any way to take advantage of them.

The application monitoring and management capabilities include

+   > Tamper Defense: Exits your application and optionally notifies you if it has been modified in an unauthorized manner.

+   > Application Expiry: Configure an expiration date for your application, after which it will no longer run.

+   > Application Usage Tracking: Instrument your code to track usage, including specific features within your application.

Only the Tamper Defense functionality is discussed in this book (in the “Tamper Defense” section later in this chapter). A different technique for tracking application feature usage is discussed in the “Application Instrumentation and Analytics” section, also later in this chapter.

Although you can use the Honor Instrumentation Attributes check box to turn on and off the injection of the instrumentation code (visible in Figure 34-4), the default behavior is to have instrumentation enabled.

Specifying the functionality to be injected into your application is accomplished by adding Dotfuscator attributes — either as a custom attribute within your source code or through the Dotfuscator UI.

# Tamper Defense