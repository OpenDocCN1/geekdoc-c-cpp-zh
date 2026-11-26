```
1 Wtype __addvsi3(Wtype a, Wtype b) {
2   const Wtype w = a + b;
3   if (b >= 0 ? w < a : w > a)
4     abort ();
5   return w;
6 }
7 }
```