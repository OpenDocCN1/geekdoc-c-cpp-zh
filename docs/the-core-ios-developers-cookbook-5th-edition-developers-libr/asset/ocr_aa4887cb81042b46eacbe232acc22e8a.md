```
}
// Iterate through multiple conformance
if ((conforms isKindOfClass: [NSArray class]))
{
    for (NSString *eachUTI in (NSArray *) conforms)
    (results addObjectsFromArray:conformanceArray(eachUTI)];
    return uniqueArray(results);
}

// Just return the one-item array
return results;
}
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/ iOS-7-Cookbook and go to the folder for Chapter 11.

# Recipe: Accessing the System Pasteboard

Pasteboards, also known as clipboards on some systems, provide a central OS feature for sharing data across applications. Users can copy data to the pasteboard in one application, switch tasks, and then paste that data into another application. Cut/copy/paste features are similar to those found in most other operating systems. Users can also copy and paste within a single application, when switching between text fields or views, and developers can establish private pasteboards for app-specific data that other apps would not understand.

The UIPasteboard class offers access to a shared device pasteboard and its contents. This snippet returns the general system pasteboard, which is appropriate for most general copy/paste use:

UIPasteboard *pb = [UIPasteboard generalPasteboard];

The system-provided general pasteboard and the find pasteboards are shared across all applications on the device. In addition to the shared system pasteboards, iOS offers both application-specific and custom-named pasteboards that can be used across applications from the same organization with a common team ID in the application portal. Create app-specific pasteboards using pasteboardWithUniqueName, which returns an application pasteboard object that persists until the application quits.

Create shared pasteboards using pasteboardWithName:create:, which returns a pasteboard with the specified name. The create parameter specifies whether the system should create the pasteboard if it does not yet exist. This kind of pasteboard can persist beyond a single application run; set the persistent property to YES after creation. Use removePasteboardWithName: to destroy a pasteboard and free up the resources it uses.