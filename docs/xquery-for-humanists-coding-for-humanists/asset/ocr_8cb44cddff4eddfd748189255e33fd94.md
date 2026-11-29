```
};
let $date :=
  fn:format-date(fn:current-date(), "[M01]-[D01]-
[Y0001]")
let $time :=
  fn:format-time(fn:current-time(), "[h01]:[m01]:[s01]
[PN]")
let $epoch :=
  local:milliseconds-since-epoch(fn:current-dateTime())
return
  map {
    "time": $time,
    "date": $date,
    "milliseconds_since_epoch": $epoch
  }
```

This expression produces an XQuery map akin to the following. Of course, your values will show the actual time:

```
map {
  "time": "04:07:53 PM"
  "date": "08-30-2016"
  "milliseconds_since_epoch": 1472591273170
}
```

As close as this is to JSON, the map notation reminds us that we are still working with XQuery maps. How do we convert this to JSON? At first glance, you might think we should use the fn:serialize() function, which takes data and serializes it into a string of characters using one of many serialization options. Recall our discussion of serialization from chapters two and three: serialization rules affect the way data is displayed or transmitted. The fn:serialize() function can be useful for shoe-horning data into a particular string format. But in this case, we do not want simply to return a string; we need to tell our XQuery processor to