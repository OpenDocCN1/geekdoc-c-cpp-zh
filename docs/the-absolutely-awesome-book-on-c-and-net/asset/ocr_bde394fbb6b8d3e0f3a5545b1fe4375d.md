the corresponding version of the CLR, forcing them to run on the updated .NET framework version.

Since Windows 8, .NET frameworks 1.0 and 1.1 are not supported any more. The operating system comes pre-installed with the version of .NET framework available at the time of release. Newer versions are installed as part of Windows Update. The pre-installed version is based on CLR 4. NET framework 3.5 (the latest version running on CLR 2.0) can be optionally installed as a Windows feature.

Applications built for .NET framework 4 or newer will run on the pre-installed CLR 4 based .NET framework version. They might still fail to run properly if they use an API from a newer version of the .NET framework that is not yet installed on the target computer.

Applications built for versions of .NET framework based on CLR 2.0, will by default try to run on .NET framework 3.5. If it is not installed on the target computer, the application will fail to run and prompt the user to install it. NET framework 3.5. This behavior can be changed by adding a supportedRuntime entry to the application configuration file (named MyApplication.exe.config, where MyApplication.exe is the affected executable filename):

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<startup>
<supportedRuntime version="v2.0.50727" />
<supportedRuntime version="v4.0" />
</startup>
</configuration>
```

By specifying multiple runtimes, they will attempt to be used in the order given. If .NET framework 3.5 is installed on the machine (v2.0.50727 indicates CLR 2.0), the application will use it. Otherwise it will run on the latest .NET framework version installed. Alternatively, to force the application to run using the latest version of .NET framework even if .NET framework 3.5 is also installed side-by-side, list only runtime v4.0 in the configuration file. If the application has no issues with the latest version of .NET framework, this will allow it to take advantage of optimizations in CLR 4 without recompiling it.

To help with the development of applications for the .NET framework version of choice,