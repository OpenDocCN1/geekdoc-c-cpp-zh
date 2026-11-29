```
fct(lm.begin(),lm.end());
fct(ly.begin(),ly.end());
ptg10564057
}
```

Instead, we need to write a function template with a dependence on the allocator argument: void fct(List<int,My_allocator>::Iterator b, List<int,My_allocator>::Iterator e)

```
{
auto p = find(b,e,17);
// ...
}
```

However, that breaks our user():

```
void user(List<int,My_allocator>& lm, List<int,Your_allocator>& ly)
{
fct(lm.begin(),lm.end());
fct(ly.begin(),ly.end()); // error : fct takes List<int,My_allocator>::Iterators
}
```

# 682 Templates

# Chapter 23

We could make fct a template and generate separate specializations for each allocator. However, that would generate a new specialization for every use of Iterator, so this could lead to significant code bloat [Tsafrir,2009].