![](bbox=[0.14, 0.1, 0.8, 0.52])

FIGURE 8-19: App Hub registration

Finally, you choose your publishing options (as soon as approved, as soon as approved but hidden, manual publish). You then submit your application for certification.

# OTHER USEFUL WINDOWS PHONE THINGS

This section covers persisting data locally, the different types of notifications you can use to interact with your users, the usage of the sensors of the device, and using external resources to improve the quality of your application.

# Offline Storage

Windows Phone 7 has the System.IO.IsolatedStorage namespace to handle persisting data between application runs. Isolated storage is application-specific storage on the device filesystem.

The simplest means of implementing an isolated storage solution in Windows Phone is to leverage your PhoneApplicationService's state-based events. Launching and Activated handle application load and resume from tombstone, respectively. Closing and Deactivated handle application exit and tombstone, respectively. Making sure that your application loads your isolated storage instance on Launch and Activate, and saves on Close and Deactivate, gives you tremendous capability with little effort.