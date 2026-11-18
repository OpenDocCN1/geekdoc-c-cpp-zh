```
.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: stretch;
}
.flexItem:first-of-type {
  align-self: auto || flex-start || flex-end || center || baseline
       || stretch;
}
```

align-self: auto;

![](bbox=[0.164, 0.322, 0.867, 0.372])

align-self: flex-start;

![](bbox=[0.164, 0.422, 0.867, 0.472])

align-self: flex-end;

![](bbox=[0.164, 0.522, 0.867, 0.572])

align-self: center;

![](bbox=[0.164, 0.622, 0.867, 0.672])

align-self: baseline;

![](bbox=[0.164, 0.722, 0.867, 0.772])

align-self: stretch;

![](bbox=[0.164, 0.822, 0.867, 0.872])

Figure 10.6. Different values of the flex item's align-self property