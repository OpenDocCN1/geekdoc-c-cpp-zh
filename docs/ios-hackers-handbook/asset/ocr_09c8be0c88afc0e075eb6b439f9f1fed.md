```
```c
boolean_t wired,
boolean_t change_wiring,
boolean_t no_cache,
boolean_t cs_bypass,
int *type_of_fault)
{
...
/* Validate code signature if necessary. */
if (VM_FAULT_NEED_CS_VALIDATION(pmap, m)) {
    vm_object_lock_assert_exclusive(m->object);
    if (m->cs_validated) {
        vm_cs_revalidates++;
    }
    vm_page_validate_cs(m);
}
...
if (m->cs_tainted ||
    ((!cs_enforcement_disable && !cs_bypass) &&
    ((m->cs_validated && (prot & VM_PROT_EXECUTE)) ||
    (page_immutable(m, prot) &&
    ((prot & VM_PROT_WRITE) || m->wpmapped)))))
{
...
reject_page = cs_invalid_page((addr64_t) vaddr);
...
if (reject_page) {
    /* reject the tainted page: abort the page fault */
    kr = KERN_CODESIGN_ERROR;
    cs_enter_tainted_rejected++;
}
```
```

The two macros referenced are defined here:

```
```c
/*
 * CODE SIGNING:
 * When soft faulting a page, we have to validate the page if:
 * 1. the page is being mapped in user space
 * 2. the page hasn't already been found to be "tainted"
 * 3. the page belongs to a code-signed object
 * 4. the page has not been validated yet or has been mapped
 *    for write.
 */
#define VM_FAULT_NEED_CS_VALIDATION(pmap, page) \
((pmap) != kernel_pmap /*1*/ && \
!(page)->cs_tainted /*2*/ && \
(page)->object->code_signed /*3*/ && \
(!(page)->cs_validated || /*4*/ (page)->wpmapped /*4*/))
```
```

and here:

```
```c
#define page_immutable(m, prot) ((m)->cs_validated)
```
```