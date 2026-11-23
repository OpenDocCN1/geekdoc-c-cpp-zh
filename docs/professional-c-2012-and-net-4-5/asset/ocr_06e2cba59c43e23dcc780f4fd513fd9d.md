```
SharedDemo, Version=1.0.3300.0, Culture=neutral,
PublicKeyToken=9f46da331dae2512d, processorArchitecture=x86
Number of items = 2
```

Figure 19-14 shows the manifest of the client application for which the client references version 1.0.0.0 of the assembly SharedDemo.

![](bbox=[0.52, 0.12, 0.93, 0.27])

# FIGURE 19-14

Now, again, an application configuration file is needed. As before, the application that is redirected needs to be specified with the <assemblyIdentity> element. This element identifies the assembly using the name, culture, and public key token. For a redirect to a different version, the <bindingRedirect> element is used. The oldVersion attribute specifies what version of the assembly should be redirected to a new version. With oldVersion you can specify a range like the one shown, with all assemblies from version 1.0.0.0 to 1.0.3300.0 to be redirected. The new version is specified with the newVersion attribute (configuration file Client/App.config):

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <runtime>
        <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
            <dependentAssembly>
                <assemblyIdentity name="SharedDemo" culture="neutral"
                    publicKeyToken="f9646334dae2512d" />
                <bindingRedirect oldVersion="1.0.0.0-1.0.3300.0"
                    newVersion="1.0.3300.0" />
            </dependentAssembly>
        </assemblyBinding>
    </runtime>
</configuration>
```

# Publisher Policy Files

Using assemblies shared from the GAC enables you to use publisher policies to override versioning issues. Assume that you have an assembly used by come applications. What can be done if a critical bug is found in the shared assembly? You have seen that it is not necessary to rebuild all the applications that use this shared assembly, because you can use configuration files to redirect to the new version of this shared assembly. Now you don't have all the applications that use this shared assembly, but you want to get the bug fix to all of them. In that case, you can create publisher policy files to redirect all applications to the new version of the shared assembly.

> NOTE Publisher policy files apply only to shared assemblies installed in the GAC.

To set up publisher policies, you have to do the following:

+   - Create a publisher policy file.
+   - Create a publisher policy assembly.
+   - Add the publisher policy assembly to the GAC.

# Creating a Publisher Policy File

A publisher policy file is an XML file that redirects an existing version or version range to a new version. The syntax used here is the same as that used for application configuration files, so you can use the file