
currently logged-in user. regedit shows which key is being examined by displaying it with an open folder icon in the tree view.

![](img/70ec1e507fa16a933b9a183760a019c9_869_0.png)

## FIGURE 29-17

The HKCU\Control Panel\Appearance key has three named values set, although the default value does not contain any data. The column in the screenshot marked Type details the data type of each value. Registry entries can be formatted as one of three data types:

- REG_SZ (which roughly corresponds to a .NET string instance; the matching is not exact because the registry data types are not .NET data types)
- REG_DWORD (corresponds roughly to uint)
- REG_BINARY (array of bytes)

An application that stores data in the registry will do so by creating a number of registry keys, usually under the key HKEY_LOCAL_MACHINE\<CompanyName>. Note that it is not necessary for these keys to contain any data. Sometimes the very fact that a key exists provides the data that an application needs.

## The .NET Registry Classes

Access to the registry is available through two classes in the Microsoft.Win32 namespace: Registry and RegistryKey. A RegistryKey instance represents a registry key. This class implements methods to browse child keys, to create new keys, or to read or modify the values in the key — in other words, to do everything you would normally want to do with a registry key, including setting the security levels for the key. RegistryKey would be the class you use for much of your work with the registry. Registry, by contrast, is a class that allows for singular access to registry keys for simple operations. Another role of the Registry class is simply to provide you with RegistryKey instances that represent the top-level keys, the different hives, to enable you to navigate the registry. Registry provides these instances through static properties, and there are seven of them called, respectively, ClassesRoot, CurrentConfig, CurrentUser, DynData, LocalMachine, PerformanceData, and Users. It should be obvious which property corresponds to which hive.

So, for example, to obtain a RegistryKey instance that represents the HKLM key, you would write:

```
RegistryKey hklm = Registry.LocalMachine;
```

The process of obtaining a reference to a RegistryKey object is known as opening the key.

Although you might expect that the methods exposed by RegistryKey would be similar to those implemented by DirectoryInfo, given that the registry has a similar hierarchical structure to the file system, this actually isn’t the case. Often, the way that you access the registry is different from the way that you would use files and folders, and RegistryKey implements methods that reflect this. The most obvious difference is in how you open a registry key at a given location in the registry. The Registry class does not have any public constructor that you can use, nor does it have any methods that let you go directly to a key, given its name. Instead, you are expected to browse down to that key from the top of the relevant hive. If you want to instantiate a RegistryKey object, the only way is to start off with the appropriate static property of Registry, and work down from there. So, for example, if you want to read some data in the HKLM\Software\Microsoft key, you would get a reference to it like this:

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkmicrosoft = hklm.OpenSubKey("Microsoft");
```

A registry key accessed in this way will give you read-only access. If you want to write to the key (that includes writing to its values or creating or deleting direct children of it), you need to use another override to OpenSubKey(), which takes a second parameter, of type bool, that indicates whether you want read-write access to the key. For example, if you want to be able to modify the Microsoft key (and assuming that you are system administrator), you would write this:

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkmicrosoft = hklm.OpenSubKey("Microsoft", true);
```

Incidentally, because this key contains information used by Microsoft's applications, in most cases you probably shouldn't be modifying this particular key.

The OpenSubKey() method is the one call you make if you are expecting the key to be present. If the key isn't there, it returns a null reference. If you want to create a key, you should use the CreateSubKey() method (which automatically gives you read-write access to the key through the reference returned):

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.CreateSubKey("Software");
RegistryKey hkdme = hkSoftware.CreateSubKey("MyOwnSoftware");
```

The way that CreateSubKey() works is quite interesting. It creates the key if it does not already exist, but if it does exist, it quietly returns a RegistryKey instance that represents the existing key. The reason for the method behaving in this manner is to do with how you normally use the registry. The registry overall, contains long-term data such as configuration information for Windows and for various applications. It is not very common, therefore, that you find yourself in a situation where you need to explicitly create a key.

What is much more common is that your application needs to make sure that some data is present in the registry — in other words, create the relevant keys if they do not already exist, but do nothing if they do. CreateSubKey() fills that need perfectly. Unlike the situation with FileInfo.Open(), for example, there is no chance with CreateSubKey() of accidentally removing any data. If deleting registry keys is your intention, you will need to call the RegistryKey.DeleteSubKey() method. This makes sense given the importance of the registry to Windows. The last thing you want is to completely break Windows accidentally by deleting a couple of important keys while you are debugging your C# crash calls!

After you have located the registry key you want to read or modify, you can use the SetValue() or GetValue() methods to set or get at the data in it. Both of these methods take a string giving the name of the value as a parameter, and SetValue() requires an additional object reference containing details of the value. Because the parameter is defined as an object reference, it can actually be a reference to any class you want. SetValue() will decide from the type of class actually supplied whether to set the value as a REG_SZ, REG_DWORD or REG_BINARY value. For example:

```
RegistryKey hkdme = hkSoftware.CreateSubKey("MyOwnSoftware");
hkdme.SetValue("MyStringValue", "Hello World");
hkdme.SetValue("MyIntValue", 20);
```

This code sets the key with two values; MyStringValue will be of type REG_SZ, and MyIntValue will be of type REG_DWORD. These are the only two types you will consider here and use in the example presented later.

RegistryKey.GetValue() works in much the same way. It is defined to return an object reference, which means that it is free to actually return a string reference if it detects the value is of type REG_SZ, and an int if that value is of type REG_DWORD:

```
string stringValue = (string)hkMyKey.GetValue("MyStringValue");
int intValue = (int)hkMyKey.GetValue("MyIntValue");
```

Finally, after you have finished reading or modifying the data, close the key:

```
hkMyKey.Close();
```

RegistryKey implements a large number of methods and properties. The following table lists the most useful properties.

| PROPERTY | DESCRIPTION |
|---|---|
| Name | Name of the key (read-only) |
| SubKeyCount | The number of children of this key |
| ValueCount | How many values the key contains |

The following table lists the most useful methods.

| METHOD | PURPOSE |
|---|---|
| Close() | Closes the key. |
| CreateSubKey() | Creates a subkey of a given name (or opens it if it already exists). |
| DeleteSubKey() | Deletes a given subkey. |
| DeleteSubKeyTree() | Recursively deletes a subkey and all its children. |
| DeleteValue() | Removes a named value from a key. |
| GetAccessControl() | Removes the ACL for a specified registry key. This method was added in .NET Framework 2.0. |
| GetSubKeyNames() | Returns an array of strings containing the names of the subkeys. |
| GetValue() | Returns a named value. |
| GetValueKind() | Returns a named value whose registry data type is to be retrieved. This method was added in .NET Framework 2.0. |
| GetValueNames() | Returns an array of strings containing the names of all the values of the key. |
| OpenSubKey() | Returns a reference to a RegistryKey instance that represents a given subkey. |
| SetAccessControl() | Allows you to apply an ACL to a specified registry key. |
| SetValue() | Sets a named value. |

## READING AND WRITING TO ISOLATED STORAGE

In addition to being able to read and write to and from the registry, another option is reading and writing values to and from what is called isolated storage. If you are having issues writing to the registry or to disk in general, then isolated storage is where you should turn. You can use isolated storage to store application state or user settings quite easily.

Think of isolated storage as a virtual disk where you can save items that can be shared only by the application that created them, or with other application instances. There are two types of access types for isolated storage. The first is user and assembly.

When accessing isolated storage by user and assembly, there is a single storage location on the machine, which is accessible via multiple application instances. Access is guaranteed through the user identity and the application (or assembly) identity. Figure 29-18 shows this.
