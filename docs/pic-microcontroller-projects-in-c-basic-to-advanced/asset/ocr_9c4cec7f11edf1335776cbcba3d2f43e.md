![](bbox=[0.3, 0.08, 0.72, 0.54])

Figure 5.7: Circuit Diagram of the Project.

```
BEGIN
  Configure PORTC pins as digital output
  DO FOREVER
    DO 3 times
      Turn ON LED
      Wait 200 ms
      Turn OFF LED
      Wait 200 ms
    ENDDO
    Wait 2 s
  ENDDO
END
```

Figure 5.8: PDL of the Project.