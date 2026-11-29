# Chapter 34

# unique_ptr<T,D> (§iso.20.7.1.2)

cp is the contained pointer

```
unique_ptr up {}
```

Default constructor: cp=nullptr; contexpr; noexcept

```
unique_ptr up {p}
```

cp=p; use the default deleter; explicit; noexcept

```
unique_ptr up {p,del}
```

cp=p; del is the deleter; noexcept

```
unique_ptr up {up2}
```

Move constructor: cp.p=up2.p; up2.p=nullptr; noexcept

```
up.~unique_ptr()
```

Destructor: if cp!=nullptr invoke cp's deleter

```
up=up2
```

Move assignment: up.reset(up2.cp); up2.cp=nullptr;

up gets up2's deleter; up's old object (if any) is deleted; noexcept

```
up=nullptr up.reset(nullptr); that is, delete up's old object, if any bool b {up};
```

Conversion to bool: up.cp!=nullptr; explicit

```
x=*up x=up.cp; for contained non-arrays only
```

```
x=up->m x=up.cp->m; for contained non-arrays only
```