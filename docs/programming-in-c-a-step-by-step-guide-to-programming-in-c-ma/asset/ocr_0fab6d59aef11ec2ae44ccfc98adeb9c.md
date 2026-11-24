```
union {
int i;
float f;
double d;
} u;
printf("%d\n", sizeof(u));
u.i= 100;
printf("%d %f %f\n", u.i, u.f, u.d);
u.f=0.5;
printf("%d %f %f\n", u.i, u.f, u.d); u.d = 0.0166667;
printf("%d %f %f\n", u.i, u.f, u.d); }
```

# 10.10 Answers to Self Assessment Questions

+   1. structure
+   2. true
+   3. Array
+   4. false
+   5. Structure
+   6. dot(.)
+   7. true
+   8. argument.
+   9. True
+   10. struct