![](bbox=[0.15, 0.09, 0.85, 0.5])

The list for building projects is extensive. Android, iOS, Xbox and web browsers are all targets for Unity 3D. Selecting Android and pressing the Switching Platform button changes which directives are enabled.

Once switched the preprocessor logic changes which blocks of code are enabled. Simply adding #IF UNITY__ANDROID will not be enough to include code for that platform.

Running this code on an Android device will not work. Running the Android development tools and peeking at the log from the Console will show that GetCurrentDirectory() function doesn't do what we'd expect.

```
Debug.Log(filePath);

// \fileData.txt
// UnityEngine.DebugLogHandler:Internal_Log(LogType, String, Object)
// UnityEngine.DebugLogHandler:LogFormat(LogType, Object, String, Object[])
// UnityEngine.Logger:Log(LogType, Object)
// UnityEngine.Debug:Log(Object)
// PreprocessorDirectives: WriteToDevice()
// PreprocessorDirectives: Start()
```

The debug output from the device looks a bit like the above. The file path looks like "\fileData.txt and lacks any directory structure. To get the proper directory path we need to use a different approach. This is followed by the StreamWriter running into problems as well.

> UnauthorizedAccessException: Access to the path "\fileData.txt" is denied.
> at System.IO.FileStream..ctor (System.String path, System.IO.FileMode mode,