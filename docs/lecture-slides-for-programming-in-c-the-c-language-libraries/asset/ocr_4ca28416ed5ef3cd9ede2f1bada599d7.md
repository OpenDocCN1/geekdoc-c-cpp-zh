```
1 // list node with user data
2 struct Widget {
3 // ...
4     list_hook hook; // public
5 // ...
6 };
7
8 // type of list of Widget objects
9 using Widget_list = list<Widget, &Widget::hook>;
```