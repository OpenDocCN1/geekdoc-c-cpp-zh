Once this is complete, we will be able to add each heading as a member to the target and set a level of access control. Ensure that EKSession.h and EKObject.h are “public,” but exclude ExampleKit.h from the target’s membership.

# UMBRELLA HEADER

Similarly to the dynamic framework, we will expose our headers in the umbrella header to import them all at once. Proceed to ExampleKit.h and import them as follows:

```
#import <ExampleKit/EKObject.h>
#import <ExampleKit/EKSession.h>
```

Construct our “ExampleKit” target and ensure it builds without any issues.

# PACKAGING

Because we’re using a template intended for a static library, we’ll need to modify our target to generate a static framework. Our template does not provide the required directory structure and symbolic links, so we’ll need to modify our target’s build settings and write a script to do some hard work.

# MODIFY BUILD SETTINGS TO SUPPORT STATIC FRAMEWORKS

+   - Change the Public Headers Search Path option to include/$(PROJECT NAME).
+   - Change setting for Dead Code Stripping to NO.
+   - Change the Style of the Strip to Non-Global Symbols.

Rebuild our static target, then right-click on “libExampleKit.a” and choose “Show in Finder.” Our static library has been condensed into a single bundle and some headers. However, there is currently no unified framework.

# MODULE SUPPORT

The dynamic framework template automatically generates a module map at build time and installs it in the corresponding directory. Clang Modules