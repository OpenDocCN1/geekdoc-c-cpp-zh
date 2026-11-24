```
NSString *path, *tempdir, *extension, *homedir, *fullpath;
NSString *upath = @"~stevekocham/progs/../ch16/.path.m";
NSArray *components;
FM = [NSFileManager defaultManager];
// Get the temporary working directory
tempdir = NSTemporaryDirectory ();
NSLog (@"Temporary Directory is %@", tempdir);
// Extract the base directory from current directory
path = [fm currentDirectoryPath];
NSLog (@"Base dir is %@", [path lastPathComponent]);
// Create a full path to the file fName in current directory
fullpath = [path stringByAppendingPathComponent: fName];
NSLog (@"Fullpath to %@ is %@", fName, fullpath);
// Get the file name extension
extension = [fullpath pathExtension];
NSLog (@"extension for %@ is %@", fullpath, extension);
// Get user's home directory
homedir = NSHomeDirectory ();
NSLog (@"Your home directory is %@", homedir);
// Divide a path into its components
components = [homedir pathComponents];
for ( path in components )
    NSLog (@"%@", path);
// "Standardize" a path
NSLog (@"%@ => %@", upath, [upath stringByStandardizingPath] );
[pool drain];
return 0;
}
```

# Program 16.5 Output

```
Temporary Directory is /var/folders/HT/HtyGlySNiFTu6bNrMuQ0QE+++TI/-Tmp-/
Base dir is examples
fullpath to path.m is /Users/stevekocham/progs/examples/path.m
extension for /Users/stevekocham/progs/examples/path.m is m
Your home directory is /Users/stevekocham
/
```