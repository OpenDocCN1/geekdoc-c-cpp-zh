
## Adding and Removing ACLs from a File

It is also possible to manipulate the ACLs of a resource using the same objects that were used in earlier examples. The following code changes a previous code example in which a file’s ACL information was read. Here, the ACLs are read for a specified file, changed, and then read again.

```
try
{
    using (FileStream myFile = new FileStream(myFilePath,
        FileMode.Open, FileAccess.ReadWrite))
    {
        FileSecurity fileSec = myFile.GetAccessControl();

        Console.WriteLine("ACL list before modification:");

        foreach (FileSystemAccessRule fileRule in
            fileSec.GetAccessRules(true, true,
            typeof(System.Security.Principal.NTAccount)))
        {
            Console.WriteLine("{0} {1} {2} access for {3}", myFilePath,
                fileRule.AccessControlType,
                "provides: " + "denies",
                fileRule.FileSystemRights,
                fileRule.IdentityReference);
        }

        Console.WriteLine();
        Console.WriteLine("ACL list after modification:");

        FileSystemAccessRule newRule = new FileSystemAccessRule(
            new System.Security.Principal.NTAccount(@"PUSHKIN\\Tulja"),
            FileSystemRights.FullControl,
            AccessControlType.Allow);

        fileSec.AddAccessRule(newRule);
        File.SetAccessControl(myFilePath, fileSec);

        foreach (FileSystemAccessRule fileRule in
            fileSec.GetAccessRules(true, true,
            typeof(System.Security.Principal.NTAccount)))
        {
            Console.WriteLine("{0} {1} {2} access for {3}", myFilePath,
                fileRule.AccessControlType,
                "provides: " + "denies",
                fileRule.FileSystemRights,
                fileRule.IdentityReference);
        }
    }
}
```

In this case, a new access rule is added to the file’s ACL. This is done by using the FileSystemAccessRule object. The FileSystemAccessRule class is an abstraction access control entry (ACE) instance. The ACE defines the user account to use, the type of access to which user account applies, and whether this access is allowed or denied. In creating a new instance of this object, a new NTAccount is created and given Full Control to the file. Even though a new NTAccount is created, it must still reference an existing user. Then the AddAccessRule method of the FileSecurity class is used to assign the new rule. From there, the FileSecurity object reference is used to set the access control to the file in question using the SetAccessControl method of the File class.

Next, the file’s ACL is listed again. The following is an example of what the preceding code could produce:

```
Provide full file path: C:\Users\Bill\Sample.txt
Access before modification:
C:\Sample.txt provides FullControl access for NT AUTHORITY\SYSTEM
C:\Sample.txt provides FullControl access for BUILTIN\Administrators
C:\Sample.txt provides FullControl access for BUILTIN\Users
C:\Sample.txt provides FullControl access for PUSHKIN\Bill

ACL list after modification:
C:\Sample.txt provides FullControl access for PUSHKIN\Tuija
C:\Sample.txt provides FullControl access for NT AUTHORITY\SYSTEM
C:\Sample.txt provides FullControl access for BUILTIN\Administrators
C:\Sample.txt provides FullControl access for PUSHKIN\Bill
```

To remove a rule from the ACL list, not much needs to be done to the code. In the previous code example, you simply need to change the line

```
fileSec.AddAccessRule(newRule);
```

to the following to remove the rule that was just added:

```
fileSec.RemoveAccessRule(newRule);
```

## READING AND WRITING TO THE REGISTRY

In all versions of Windows since Windows 95, the registry has been the central repository for all configuration information relating to Windows setup, user preferences, and installed software and devices. Almost all commercial software these days uses the registry to store information about itself, and any COM component must place information about itself in the registry in order to be called by clients. The .NET Framework and its accompanying concept of zero-impact installation has slightly reduced the significance of the registry for applications in the sense that assemblies are entirely self-contained; no information about particular assemblies needs to be placed in the registry, even for shared assemblies. In addition, the .NET Framework uses the concept of isolated storage—applications can store information that is particular to each user in files; and it ensures that data is stored separately for each user registered on a machine.

The fact that applications can now be installed using the Windows Installer also frees developers from some of the direct manipulation of the registry that used to be involved in installing applications. However, despite this, the possibility exists that if you distribute any complete application, the application will use the registry to store information about its configuration. For instance, if you want your application to appear in the Add/Remove Programs dialog in the control panel, that involves appropriate registry entries. You may also need to use the registry for backward compatibility with legacy code.

As you would expect from a library as comprehensive as the .NET library, it includes classes that give you access to the registry. Two classes are concerned with the registry, and both are in the Microsoft.Win32 namespace: Registry and RegistryKey. Before examining these classes, the following section briefly reviews the registry’s structure itself.

## The Registry

The registry has a hierarchical structure much like that of the file system. The usual way to view or modify the contents of the registry is with one of two utilities: regedit or regedit32. Of these, regedit is standard with all versions of Windows since Windows 95. regedit32 is included with Windows NT and Windows 2000; it is less user-friendly than regedit but allows access to security information that regedit is unable to view. Windows Server 2003 merged regedit and regedit32 into a single new editor simply called regedit. The following example uses regedit from Windows 7, which you can launch by typing regedit in the Run dialog or at the command prompt.

Figure 24-16 shows the window that appears when you launch regedit for the first time.

regedit has a tree/list view-style user interface similar to Windows Explorer, which matches the hierarchical structure of the registry itself. However, you will see some key differences shortly.

![](img/9fdff676649c44eb6299d9627f96c2c3_757_0.png)

### FIGURE 24-16

In a file system, the topmost-level nodes can be thought of as being the partitions on your disks, C:\, D:\, and so on. In the registry, the equivalent to a partition is the _registry hive_. It is not possible to change the existing hives—they are fixed, and there are seven of them, although only five are actually visible through regedit:

- HKEY_CLASSES_ROOT (HKCR) contains details of types of files on the system (.txt, .doc, and so on) and which applications are able to open files of each type. It also contains registration information for all COM components (this latter area is usually the largest single area of the registry because Windows now includes a huge number of COM components).
- HKEY_CURRENT_USER (HKCU) contains details of user preferences for the user currently logged on to the machine locally. These settings include desktop settings, environment variables, network and printer connections, and other settings that define the operating environment of the user.
- HKEY_LOCAL_MACHINE (HKLM) is a huge hive that contains details of all software and hardware installed on the machine. These settings are not user-specific but for all users that log on to the machine. This hive also includes the HKCR hive; however, HKCR is actually not an independent hive in its own right but simply a convenient mapping onto the registry key HKEY_LOCAL_MACHINE\Classes.
- HKEY_USERS (HKUSR) contains details of user preferences for all users. As you might guess, it also contains the HKCU hive, which is simply a mapping onto one of the keys in HKEY_USERS.
- HKEY_CURRENT_CONFIG (HKCC) contains details of hardware on the machine.

The remaining two keys contain information that is temporary and changes frequently:

- HKEY_DYN_DATA is a general container for any volatile data that needs to be stored somewhere in the registry.
- HKEY_PERFORMANCE_DATA contains information concerning the performance of running applications.

Within the hives is a tree structure of registry keys. Each key is in many ways analogous to a folder or file on the file system. However, there is one very important difference: The file system distinguishes between files (which are there to contain data) and folders (which are primarily there to contain other files or folders), but in the registry there are only keys. A key may contain both data and other keys.

If a key contains data, it will be presented as a series of values. Each value has an associated name, data type, and data. In addition, a key can have a default value, which is unnamed.
