So, you can try fuzzing the simulator, but it is different enough to be difficult and you shouldn’t entirely trust the results. Anyway, why fuzz the simulator, when you can fuzz the actual device?

# ## Fuzzing MobileSafari

You can fuzz MobileSafari in pretty much the same way as you fuzz Safari on a Mac OS X computer. The main differences are that the crash files show up in a slightly different place, there is no `open` binary, and MobileSafari cannot be started from the command line. Of course, due to hardware limitations, the fuzzing goes much slower as well.

# ## Selecting the Interface to Fuzz

You can find a variety of things on MobileSafari to choose for fuzzing. Although the attack surface is smaller than Mac OS X, it is still quite significant in size. One interesting idea is to choose a Microsoft Office file format because it is automatically parsed in iOS but not in Mac OS X. Perhaps this means that Apple has not audited it as heavily. This section demonstrates fuzzing on MobileSafari by using the `.ppt` PowerPoint format.

# ## Generating the Test Case

For test-case generation, you use the `fuzz_buffer` function used while fuzzing PDFs. One difference is that you’ll want to generate test cases on your desktop and send them to the iOS device, since the iOS device is a bit weak computationally. Therefore, this will again be a mutation-based approach to fuzzing. In just a bit, you’ll get to see a generation-based approach.

# ## Fuzzing and Monitoring MobileSafari

In iOS, crashes for processes that run as user `mobile` end up in `/private/var/mobile/Library/Logs/CrashReporter`. The last MobileSafari crash will be linked from the file `LatestCrash-MobileSafari.plist`.

To get something that works like the `open` binary on Mac OS X, you have to use a small helper program that causes MobileSafari to render a web page for you. You can borrow sbopencurl from `https://github.com/comex/sbsutils/blob/master/sbopencurl.c`.

> > NOTE Thanks @Gojohnnyboi for spotting this.

```
```c
#include <CoreFoundation/CoreFoundation.h>
#include <stdio.h>
#include <unistd.h>
```
```