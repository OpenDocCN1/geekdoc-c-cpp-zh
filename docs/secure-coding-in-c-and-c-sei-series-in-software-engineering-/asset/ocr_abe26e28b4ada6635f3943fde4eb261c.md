```
01 int si1 = /* some value */;
02 int si2 = /* some value */;
03 int si_product = si1 * si2;
04 mov eax, dword ptr [si1]
05 imul eax, dword ptr [si2]
06 mov dword ptr [ui_product], eax
07
08 unsigned int ui1 = /* some value */;
09 unsigned int ui2 = /* some value */;
10 unsigned int ui_product = ui1 * ui2;
11 mov eax, dword ptr [ui1]
12 imul eax, dword ptr [ui2]
13 mov dword ptr [ui_product], eax
```