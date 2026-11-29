```
struct stat { /* ... */ };

int stat(char* name, struct stat* buf);
```

In that case, the plain name (stat) is the name of the non-struct, and the struct must be referred to with the prefix struct. Similarly, the keywords class, union (§8.3), and enum (§8.4) can be used as prefixes for disambiguation. However, it is best not to overload names to make such explicit disambiguation necessary.

# Structures, Unions, and Enumerations

# Chapter 8

# 8.2.3 Structures and Classes

A struct is simply a class where the members are public by default. So, a struct can have member functions (§2.3.2, Chapter 16). In particular, a struct can have constructors. For example: struct Points {

```
vector<Point> elem;// must contain at least one Point

Points(Point p0) { elem.push_back(p0);}

Points(Point p0, Point p1) { elem.push_back(p0); elem.push_back(p1);
}

// ...
};

Points x0;

// error : no default constructor

Points x1{ {100,200} };
```