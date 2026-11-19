```
off_t      base_offset,
               vm_address_t addr,
               vm_size_t size)
{
    ...
    /*
     * Let policy module check whether the blob's signature
     * is accepted.
     */
#if CONFIG_MACF
    error = mac_vnode_check_signature(vp, blob->csb_sha1,
                                      (void*)addr, size);
    if (error)
        goto out;
#endif
```

Finally, AMFI performs the actual code signing checks inside the hooking function `vnode_check_signature`. Figure 4.6 is a decompilation of that function.

```
signed int __fastcall amfi_vnode_check_signature(int vnode, int kauth, void *blob)
{
  int v4; // r5@1
  int v5; // r4@1
  ...
  int v100; // r0@1
  ...
  if ( allow_untrusted )
    return 1;
  return 0;
}
```

Figure 4.6: Decompilation of amfi_vnode_check_signature