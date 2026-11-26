```
01 errno_t strcpy_s(
02   char * restrict s1,
03   rsize_t s1max,
04   const char * restrict s2
05   )
06   {
07   errno_t rc = -1;
08   const char *msg;
09   rsize_t s2len = strnlen_s(s2, s1max);
10   // Verify runtime constraints
11   if ((nullptr msg(msg, s1) && s2 not NULL
12   maxsize msg(msg, s1max) && s1max <= RSIZE_MAX
13   zero msg(msg, s1max) && s1max != 0
14   a_gt_b_msg(msg, s2len, s1max - 1) &&
15   overlap_msg(msg,s1,s1max,s2,s2len) // s1 s2 no overlap
16   )
17   while (*s1++ = *s2++);
18   rc = 0;
19   }
20   // Runtime constraints violated, make dest string empty
21   if ((s1 != NULL) && (s1max > 0) && lte_rsizmax(s1max)) {
22   s1[0] = NULLCHAR;
23   }
24   // Now call the handler
25   _rtc_fail(__func__, msg, NULL);
26   }
27   return(rc);
28   }
29   }
```