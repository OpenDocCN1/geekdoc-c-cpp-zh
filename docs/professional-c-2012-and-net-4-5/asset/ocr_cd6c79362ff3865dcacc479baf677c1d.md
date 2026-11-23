The process of obtaining a reference to a RegistryKey object is known as opening the key.

Although you might expect that the methods exposed by RegistryKey would be similar to those implemented by DirectoryInfo, given that the registry has a similar hierarchical structure to the file system, this actually isn’t the case. Often, the way that you access the registry is different from the way that you would use files and folders, and RegistryKey implements methods that reflect this.

The most obvious difference is how you open a registry key at a given location in the registry. The Registry class does not have any public constructor that you can use, nor does it have any methods that provide direct access to a key, given its name. Instead, you are expected to browse down to that key from the top of the relevant hive. If you want to instantiate a RegistryKey object, the only way is to start off with appropriate static property of Registry, and work down from there. For example, to read some data in the HKLM/Software/Microsoft key, you would get a reference to it like this:

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkMicrosoft = hkSoftware.OpenSubKey("Microsoft");
```

A registry key accessed in this way gives you read-only access. If you want to write to the key (which includes writing to its values or creating or deleting direct children of it), you need to use another override to OpenSubKey, which takes a second parameter, of type bool, that indicates whether you want read-write access to the key. For example, in order to be able to modify the Microsoft key (and assuming that you are a system administrator with permission to do this), you would write this:

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkMicrosoft = hkSoftware.OpenSubKey("Microsoft", true);
```

Incidentally, because this key contains information used by Microsoft’s applications, in most cases you probably shouldn’t be modifying this particular key.

The OpenSubKey method is the one you call if you are expecting the key to be present. If the key isn’t there, it returns a null reference. If you want to create a key, you should use the CreateSubKey method (which automatically gives you read-write access to the key through the reference returned):

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkMicrosoft = hkSoftware.CreateSubKey("MyOwnSoftware");
```

The way that CreateSubKey works is quite interesting. It creates the key if it does not already exist; but if it does exist, it quietly returns a RegistryKey instance that represents the existing key. The reason why the method behaves in this manner is related to how you normally use the registry. The registry, overall, contains long-term data such as configuration information for Windows and various applications. It is not very common, therefore, to find yourself in a situation where you need to explicitly create a key.

What is much more common for your application to ensure that some data is present in the registry—in other words, create the relevant key if they do not already exist, but do nothing when they do. CreateSubKey fills that need perfectly. Unlike the situation with FileInfo.Open, for example, there is no chance that CreateSubKey will accidentally remove any data. If deleting registry keys is your intention, you need to call the RegistryKey.DeleteSubKey method. This makes sense given the importance of the registry to Windows. The last thing you want is to completely break Windows accidentally by deleting a couple of important keys while you are debugging your C# retail calls!

After you have located the registry key you want to read or modify, you can use the SetValue or GetValue methods to set or get the data in it. Both methods take a string, giving the name of the value as a parameter, and SetValue requires an additional object reference containing details about the value. Because the parameter is defined as an object reference, it can actually be a reference to any class you want. SetValue