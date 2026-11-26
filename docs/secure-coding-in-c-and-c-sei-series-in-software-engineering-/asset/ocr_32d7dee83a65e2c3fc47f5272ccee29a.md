```
01 char dest[BUFFER_SIZE];
02 char *src = /* valid pointer */;
03 size_t src_end = __builtin_object_size(src, 0);
04 if (src_end == (size_t) -1 && /* don't know if src is too big */
05     strlen(src) < BUFFER_SIZE) {
06     strcpy(dest, src);
07 } else if (src_end <= BUFFER_SIZE) {
08     strcpy(dest, src);
09 } else {
10     /* src would overflow dest */
11 }
```