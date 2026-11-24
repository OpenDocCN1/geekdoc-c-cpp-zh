```
aa := 0 'Taper down to silence
ga := 0
v.go(100)
v.go(500) 'Pause
```

```
PRI setformants(s1, s2, s3, s4)
f1 := s1 * 100 / 1953
f2 := s2 * 100 / 1953
f3 := s3 * 100 / 1953
f4 := s4 * 100 / 1953
```

```
PRI rnd(low, high)
return low + ||(?cnt // (high - low + 1))
```

Recording the audio output of this program into our spectrograph, we get the data shown in Fig. 12-5.

![](bbox=[0.08, 0.5, 0.88, 0.9])

Figure 12-5 A spectrograph of the vowels synthesized by Example1.spin.