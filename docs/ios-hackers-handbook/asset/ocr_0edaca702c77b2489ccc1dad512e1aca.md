The first thing this code does is see whether the page needs to be validated for code signing. It will be validated if it has not previously been validated, is going to be writable, belongs to a code signed object, and is being mapped into user space. So, basically, it is validated any interesting time. The actual validation takes place in vm_page_validate_cs, which maps the page in question into kernel space for examination and then calls vm_page_validate_cs_mapped, which then makes a call to vnode_pager_get_object_cs_blobs:

```
vnode_pager_get_object_cs_blobs (...) {
  ...
    validated = cs_validate_page (blobs,
                                  offset + object->paging_offset
                                  (const void *)kaddr,
                                  &tainted);
page->cs_validated = validated;
if (validated) {
  page->cs_tainted = tainted;
}
```

cs_validate_page does the actual comparison between the stored hash and the computed hash, and records whether it is validated and/or tainted. Here, validated means it has an associated code signing hash, and tainted means the current computed hash does not match the stored hash:

```
cs_validate_page(
  void
  memory_object_offset_t page_offset,
  const void         *data,
  boolean_t          *tainted)
{
  ...
  for (blob = blobs;
       blob != NULL;
       blob = blob->csb_next) {
    ...
    embedded = (const CS_SuperBlob *) blob_addr;
    cd = findCodeDirectory(embedded, lower_bound,
                           upper_bound);
    if (cd != NULL) {
      if (cd->page_size != PAGE_SHIFT ||
          ...
          hash = hashes[cd, atof(offset),
                        lower_bound, upper_bound);
      if (hash != NULL) {
        bcopy(hash, expected_hash,
              sizeof (expected_hash));
        found_hash = TRUE;
      }
    }
  }
}
```