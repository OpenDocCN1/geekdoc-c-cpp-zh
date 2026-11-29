p points to the first character of s not used for the conversion; b is the base of the number [2:36] or 0, meaning use C-source-code-style numbers

+   x=atoi(s) x is a int represented by s

+   x=atol(s) x is a long represented by s

+   x=atoll(s) x is a long long represented by s

+   x=strtod(s,p)
+   x is a double represented by s

+   x=strtof(s,p)
+   x is a float represented by s

+   x=strtold(s,p)
+   x is a long double represented by s;

ptg|0564057

+   x=strtol(s,p,b)
+   x is a long represented by s

+   x=strtoll(s,p,b)
+   x is a long long represented by s

+   x=strtoul(s,p,b)
+   x is an unsigned long represented by s

+   x=strtoull(s,p,b)
+   x is an unsigned long long represented by s