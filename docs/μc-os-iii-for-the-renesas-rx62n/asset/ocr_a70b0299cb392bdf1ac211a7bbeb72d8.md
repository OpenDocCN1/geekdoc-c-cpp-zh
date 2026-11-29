The pseudo-code avoids deadlocks by first acquiring all resources as shown in Listing 13-17.

```
void T1 (void *p_arg)
{
 while (DEF_ON) {
 Wait for event to occur;
 Acquire M1;
 Acquire M2;
 Access R1;
 Access R2;
 }
}

void T2 (void *p_arg)
{
 while (DEF_ON) {
 Wait for event to occur;
 Acquire M1;
 Acquire M2;
 Access R1;
 Access R2;
 }
}
```

Listing 13-17 Deadlock avoidance – acquire all first and in the same order