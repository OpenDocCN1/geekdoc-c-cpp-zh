using a key, you cannot test the assembly and install it in the GAC; however, you can use a temporary key for testing purposes, later replacing this key with the real company key.

The following steps are required to delay signing of assemblies:

+   1. Create a public/private key pair with the strong name utility sn. The generated file mykey.snk includes both the public and private keys.

```
sn -k mykey.snk
```

+   2. Extract the public key to make it available to developers. The option -p extracts the public key of the keyfile. The file mykeypub.snk holds only the public key.

```
sn -p mykey.snk mykeypub.snk
```

All developers in the company can use this keyfile mykeypub.snk and compile the assembly with the /delaysign+ option. This way, the signature is not added to the assembly, but it can be added afterward. In Visual Studio 2012, the delay signing option can be set with a check box in the Signing settings.

+   3. Turn off verification of the signature, because the assembly doesn't have a signature:

```
sn -Vr SharedDemo.dll
```

+   4. Before distribution the assembly can be re-signed with the sn utility. Use the -R option to re-sign previously signed or delayed signed assemblies. Re-signing of the assembly can be done by the person who creates the deployment package for the application and has access to the private key that is used for distribution.

```
sn -R MyAssembly.dll mykey.snk
```

> NOTE The signature verification should be turned off only during the development process. Never distribute an assembly without verification, as it would be possible for the assembly to be replaced with a malicious one.

> NOTE Re-signing of assemblies can be automated by defining the tasks in an MSBuild file. This is discussed in Chapter 17, “Visual Studio.”

# References

Assemblies in the GAC can have references associated with them. These references are responsible for the fact that a cached assembly cannot be deleted if it is still needed by an application. For example, if a shared assembly is installed by a Microsoft installer package (.msi file), it can only be deleted by uninstalling the application, not by deleting it directly from the GAC. Trying to delete the assembly from the GAC results in the following error message:

```
*Assembly <name> could not be uninstalled because it is required by other applications.*
```

You can set a reference to the assembly by using the gacutil utility with the option /r. The option /r requires a reference type, a reference ID, and a description. The type of the reference can be one of three options: UNINSTALL_KEY, FILEPATH, or OACACHE. UNINSTALL_KEY is used by MSI when a registry key is defined that is also needed for the uninstallation. A directory can be specified with FILEPATH. A useful