
vm_map_enter_mem_object_control(...int flags, ...
 vm_prot_t cur_protection,...
 ...
 result = vm_map_enter(..., flags, ...cur_protection,...);
 ...
```

And, finally, inside vm_map_enter you're back to the check you saw in the previous section:

```
kern_return_t
vm_map_enter(...int flags, ... vm_prot_t cur_protection,...)
...
#if CONFIG_EMBEDDED
if (cur_protection & VM_PROT_WRITE){
 if (!(cur_protection & VM_PROT_EXECUTE) &&
 !(flags & VM_FLAGS_MAP_JIT)){
 printf("*EMBEDDED: curprot cannot be
 write+executable, turning off exec\n",
 __PRETTY_FUNCTION__);
 cur_protection &= ~VM_PROT_EXECUTE;
 }
 }
#endif /* CONFIG_EMBEDDED */
```

This is the check that shows you cannot have memory that is writable and executable unless it also has the JIT flag set. So you can have an executable, writable section, only if you reach this code with the JIT flag set.

You've seen the code that is responsible for allowing only processes with the dynamic code signing entitlement to allocate writable and executable memory by using a special flag to mmap. Now take a peek at the code responsible for not allowing multiple uses of this flag. This prevents processes with this entitlement, for example MobileSafari, from being attacked and allowing attackers to call mmap with the MAP_JIT flag to allocate a new writable and executable region for their shellcode.

Checking for only a single region is also performed in the vm_map_enter function:

```
if ((flags & VM_FLAGS_MAP_JIT) && (map->jit_entry_exists)){
 result = KERN_INVALID_ARGUMENT;
 goto BailOut;
 }
...
if (flags & VM_FLAGS_MAP_JIT){
 if ((map->jit_entry_exists)){
 new_entry->used_for_jit = TRUE;
 map->jit_entry_exists = TRUE;
 }
 }
```

So, a flag in the virtual memory process map stores whether any region has ever been mapped with the VM_FLAGS_MAP_JIT flag set. If this flag is already set, the allocation fails if you try another such region. There is no way to clear this flag, for example, by deallocating the region. Therefore, attackers wanting to execute shellcode within MobileSafari cannot allocate their own memory region, but rather must find and reuse the existing allocated JIT region.

## Attacking Inside MobileSafari

Writing complex ROP payloads is, well, complex. It would be much easier to write a smaller ROP payload that would then execute shellcode. Before the introduction of dynamic code signing, it was not possible to inject and execute shellcode, and the entire payload had to be done using ROP. Now, if attackers could find the JIT area, they could write shellcode into the buffer and execute it.

Probably the simplest way to do this is to copy the actions of the following small function within a ROP payload:

**NOTE** Code in this chapter is available on this book's companion website at www.wiley.com/go/ioshackershandbook.

```
unsigned int find_rwx(){
    task_t task = mach_task_self();
    mach_vm_address_t address = 1;

    kern_return_t kret;
    vm_region_basic_info_data_64_t info;
    mach_vm_size_t size = 0;

    mach_port_t object_name;
    mach_msg_type_number_t count;

    while((unsigned int) address != 0){
        count = VM_REGION_BASIC_INFO_COUNT_64;
        kret = mach_vm_region (task, &address, &size,
            VM_REGION_BASIC_INFO_64,
            (vm_region_info_t) &info,
            &count, &object_name);

        if(info.protection == 7){
            return address;
        }
        address += size;
    }
    return 0;
}
```

This function looks through all allocated memory regions searching for one that has protection 0x7, i.e. RWX (readable, writable, and executable). This is the address where the payload should write its machine code and jump to it.

## Breaking Code Signing

For other apps — ones that do not contain the dynamic code signing entitlement — things are much harder. There is no generic way to do anything short of a full ROP payload. However, at the time of the writing of this book, it is possible for an application to create a region of writable and executable memory. This is due to a flaw in the way the kernel does the checking for the `MAP_JIT` flag in `mmap`.

This is a very serious bug because besides allowing for an attacker to provide shellcode payloads, it also allows apps from Apple’s App Store to run arbitrary code that was not approved by Apple. The app that uses this trick would just have to dynamically create a writable and executable region, download any code it wished, write it into the buffer, and then execute it. This completely bypasses the controls put in place by the App Store to prevent malware.

The bug is in the following line of code that was discussed earlier in this chapter (did you catch it then?).

```
if ((flags & MAP_JIT) && ((flags & MAP_FIXED) ||
    (flags & MAP_SHARED) || (flags & MAP_FILE))) {
    return EINVAL;
}
```

The problem is that `MAP_FILE` is defined to be zero. Therefore, the check for `flags & MAP_FILE` is meaningless because it always results in a zero and therefore doesn’t actually check anything. Looking at the disassembly shows this. (See Figure 4.10.)

![](img/a4b144ae360abaea350d56658929f29a_116_0.png)

**Figure 4.10:** Code that is supposed to enforce the JIT_FLAG is only set with the MAP_ANON flag.

It checks for the `JIT_FLAG`, and then it checks for `MAP_FIXED & MAP_SHARED`. That means that this check fails to prevent a call to `mmap` with the flags `MAP_JIT | MAP_PRIVATE | MAP_FILE` set. Then later, for some reason, the check that verifies the application has the proper entitlement and is performed only for anonymous mappings, that is, for ones with the MAP_ANON flag set.

So any iOS process (which hasn't previously created a RWX region) can make the following call:

```
char *x = (char *) mmap(0, any_size, PROT_READ | PROT_WRITE |
PROT_EXEC, MAP_JIT | MAP_PRIVATE | MAP_FILE, some_valid_fd, 0);
```

And a readable, writable, and executable region of arbitrary size will be returned to the process. Oops.

## Altering iOS Shellcode

At this point an attacker who attacks an app knows he can either reuse an existing JIT region (that is, if he is attacking MobileSafari), or he can create one himself using ROP (if he is attacking other apps besides MobileSafari, or in the case of AppStore Malware, which would take advantage of this flaw). He can then copy in shellcode and execute it. This shellcode can do whatever the author wants, of course. But if writing ROP payloads is hard, writing large shellcode payloads is easy, but annoying. It would be even better if you could execute higher-level code written in C or even Objective C. It turns out that once you have access to write shellcode, you've essentially broken the code signing on the device, because it is not too hard to be able to load unsigned libraries with it.

You could either write your own code linker or just try to reuse and abuse the existing one. Here's an example that uses the latter approach. The existing dynamic linker, dyld, allocates space for a library, loads it, links it, and runs it. You need to patch the dynamic linker to load the new code in the freshly allocated RWX region where the laws of code signing don't apply. You can't patch dyld in place, because it invalidates the dynamic code signature of that page. Instead, patch it by making a copy of dyld in the RWX region and then patching it there.

The first thing you need to do is find where dyld is loaded, which will vary due to the address space layout randomization (ASLR). You have two possible ways to accomplish this task. The first would be to find where the main is located. Due to the way ASLR works, the difference between where the main executable is currently located from where it would normally be located (0x10000) will be the same offset that any symbol will be from where you would expect it to be. So, in this case, dyld will be the same distance from where you would expect it to be (0x2fe00000) as main is from 0x10000. So if you know the address of any symbol in the main binary, you can calculate the location of dyld.

Another approach, and the one way we show you here, is to use some information from libdyld.dylib. It has a (non-exported) symbol called myDylSection that
