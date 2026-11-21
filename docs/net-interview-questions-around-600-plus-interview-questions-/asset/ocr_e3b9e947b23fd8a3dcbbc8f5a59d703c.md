| Assembly Name | Version |
| :--- | :--- |
| Accessibility | 1.0.5000.0 |
| Accessibility | 2.0.3600.0 |
| ADODB | 7.0.3300.0 |
| AspHost | 2.0.3600.0 |
| AspNetMMCExt | 2.0.3600.0 |
| ClassLibraryVersion | 2.0.3600.0 |
| ClassLibraryVersion | 1.1.1832.2619 |
| ClassLibraryVersion | 1.0.1832.2172 |
| CodeProvider | 8.0.1200.0 |

# Figure 1.16 : Two version of “ClassLibraryVersion” dll.

Now that we have created the environment of two version of the same DLL in GAC its time to look at how client can make a choice between these versions. We need to generate “publicKeyToken” in order to move ahead. Below is a sample print screen which shows how we can use “sn.exe” to generate the public key token. Note the “-T” parameter.

```
C:\> and Settings\Administrator\>sn -T "C:\SourceCode\Versioning\Win
harp\ClassLibraryVersion\Bin\Debug\ClassLibraryVersion.dll"
Microsoft .NET Framework Strong Name Utility Version 2.0.40607.16
Copyright (c) Microsoft Corporation. All rights reserved.
Token is b035ca4774706cc72
```

# Figure 1.17 : Get the PublicKeyToken

Now let’s look at the client which will consume this DLL. I have just added windows form and a button to the same. In the button click we will try to call the version function and display the data. So below is the code in the first step we create the object of “ClassLibraryVersion.Class1” and in the second step we call the “Version” function to display the data.

```
private void button1_Click(object sender, EventArgs e)
{
ClassLibraryVersion.Class1 objclass1 = new ClassLibraryVersion.Class1
MessageBox.Show(objclass1.Version());
}
```

Call the Version Function to display data

Create object of the class

# Figure 1.18 : Client code calling the GAC class.