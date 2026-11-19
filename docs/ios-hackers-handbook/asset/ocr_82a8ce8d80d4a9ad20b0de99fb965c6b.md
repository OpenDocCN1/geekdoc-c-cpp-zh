The following code shows how to set the NSFileProtectionKey on an existing file. It assumes that the file path is in the variable filePath.

```
// Create NSProtectionComplete attribute
NSDictionary *protectionComplete =
[NSDictionary dictionaryWithObject:NSFileProtectionComplete
forKey:NSFileProtectionKey];

// Set attribute on file at <filePath>
[[NSFileManager defaultManager] setAttributes:protectionComplete
ofItemAtPath:filePath error:nil];
```

The classes of the protection items in the keychain are similarly indicated by specifying the protection class to the SecItemAdd or SecItemUpdate functions. In addition, the application may specify whether the keychain item can be migrated onto other devices. If one of the “ThisDeviceOnly” protection classes are used, the keychain item will be encrypted with a key derived from the device key. This ensures that only the device that created the keychain item can decrypt it. By default, all keychain items are created with a protection class of kSecAttrAccessibleAlways, indicating that they can be decrypted at any time and migrated onto other devices. Table 3.2 shows the available keychain item protection classes.

# Table 3.2: Keychain Item Protection Classes

| PROTECTION CLASS | DESCRIPTION |
| :--- | :--- |
| kSecAttrAccessible WhenUnlocked | The keychain item is protected and can be accessed only when the device is unlocked. |
| kSecAttrAccessible AfterFirstUnlock | The keychain item is protected until the device is booted and the user enters a passcode for the first time. |
| kSecAttrAccessible Always | The keychain item is not protected and can be accessed at any time. |
| kSecAttrAccessible WhenUnlocked ThisDeviceOnly | The keychain item is protected and can be accessed only when the device is unlocked. It cannot be migrated onto another device. |
| kSecAttrAccessible AfterFirstUnlock ThisDeviceOnly | The keychain item is protected until the device is booted and the user enters a passcode for the first time. It cannot be migrated onto another device. |
| kSecAttrAccessible AlwaysThisDeviceOnly | The keychain item is not protected and can be accessed at any time. It cannot be migrated onto another device. |