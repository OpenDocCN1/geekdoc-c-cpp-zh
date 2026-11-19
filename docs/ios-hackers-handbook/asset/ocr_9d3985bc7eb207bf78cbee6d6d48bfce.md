verifies the application has the proper entitlement and is performed only for anonymous mappings, that is, for ones with the MAP_ANON flag set.

So any iOS process (which hasn't previously created a RWX region) can make the following call:

```
char *x = (char *) mmap(0, any_size, PROT_READ | PROT_WRITE |
PROT_EXEC, MAP_JIT | MAP_PRIVATE | MAP_FILE, some_valid_fd, 0);
```

And a readable, writable, and executable region of arbitrary size will be returned to the process. Oops.

# Altering iOS Shellcode

At this point an attacker who attacks an app knows he can either reuse an existing JIT region (that is, if he is attacking MobileSafari), or he can create one himself using ROP (if he is attacking other apps besides MobileSafari, or in the case of AppStore Malware, which would take advantage of this flaw). He can then copy in shellcode and execute it. This shellcode can do whatever the author wants, of course. But if writing ROP payloads is hard, writing large shellcode payloads is easy, but annoying. It would be even better if you could execute higher-level code written in C or even Objective C. It turns out that once you have access to write shellcode, you've essentially broken the code signing on the device, because it is not too hard to be able to load unsigned libraries with it.

You could either write your own code linker or just try to reuse and abuse the existing one. Here's an example that uses the latter approach. The existing dynamic linker, dyld, allocates space for a library, loads it, links it, and runs it. You need to patch the dynamic linker to load the new code in the freshly allocated RWX region where the laws of code signing don't apply. You can't patch dyld in place, because it invalidates the dynamic code signature of that page. Instead, patch it by making a copy of dyld in the RWX region and then patching it there.

The first thing you need to do is find where dyld is loaded, which will vary due to the address space layout randomization (ASLR). You have two possible ways to accomplish this task. The first would be to find where the main is located. Due to the way ASLR works, the difference between where the main executable is currently located from where it would normally be located (0x10000) will be the same offset that any symbol will be from where you would expect it to be. So, in this case, dyld will be the same distance from where you would expect it to be (0x2fe00000) as main is from 0x10000. So if you know the address of any symbol in the main binary, you can calculate the location of dyld.

Another approach, and the one way we show you here, is to use some information from libdyld.dylib. It has a (non-exported) symbol called myDylSection that