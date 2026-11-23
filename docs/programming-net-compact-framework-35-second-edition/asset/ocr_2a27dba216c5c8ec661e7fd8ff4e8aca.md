```
C> NETCFScUtil.exe http://10.0.0.10:8731/SmartMeter/Usage
```

If you get error messages, check for a correct address. Also make sure the service is up and running (running in the WCF Service Host, wcf-SvcHost.exe, is sufficient). If the target service is not running, you cannot generate the client proxy code using this method.

There is another way to generate the client proxy code. Copy the WCF service library (e.g., SmartMeter.dll) into the same directory as the NETCFScvUtil.exe example metadata utility. Run the service metadata utility using the name of the service library as the parameter, as shown here:

```
C> NETCFScUtil.exe SmartMeter.dll
```

This operation outputs a set of files. One file has an extension of .wsdl, and the other files have an extension of .xsd. You use wildcards to specify both sets of files in a single call to this utility:

```
C> NETCFScUtil.exe *.wsdl *.xsd
```

Whichever approach you take, the result is two or more C# source files. With the first approach, the following three files are generated:

+   - CFClientBase.cs
+   - Provider.cs
+   - Usage.cs

Whereas the second approach produces the following two source files

+   - CFClientBase.cs
+   - schemas.microsoft.com.2003.10.Serialization.Arrays.cs

Move these files into the directory that contains your Windows Mobile source code. Add all of the generated source files to your Visual Studio project (with the Project | Add Existing Item menu item).

Of these two approaches, we prefer the first. That is, we prefer calling into the running service. One reason we prefer the first approach is that the resulting source files have friendlier names. The second reason is that when you call into the running service, the resulting code has a constructor that makes it simpler to create a WCF client.