```
string zi {ost.str()};
switch (zi.siz e()) {
case 5:
zip = {zi[0], zi[1], zi[2], zi[3], zi[4]};
break;
case 4:
// star ts with '0'
zip = {'0', zi[0], zi[1], zi[2], zi[3]};
break;
default:
error("unexpected ZIP code format");
}
// ... check that the code makes sense ...
}
```

# 8.2.4 Structures and Arrays

Naturally, we can have arrays of **structs** and **structs** containing arrays. For example: struct Point {

```
int x,y
ptg10564057
};
Point points[3] {{1,2},{3,4},{5,6}};
```