```
[amrood]$cancel laserp-575
request "laserp-575" cancelled
[amrood]$
```

To cancel whatever request is currently printing, regardless of its ID, simply enter cancel and the printer name:

```
[amrood]$cancel laserp
request "laserp-573" cancelled
[amrood]$
```

The lprm command will cancel the active job if it belongs to you. Otherwise, you can give job numbers as arguments, or use a dash (-) to remove all of your jobs:

```
[amrood]$lprm 575
dfA575diamond dequeued
cfA575diamond dequeued
[amrood]$
```

The lprm command tells you the actual filenames removed from the printer queue.