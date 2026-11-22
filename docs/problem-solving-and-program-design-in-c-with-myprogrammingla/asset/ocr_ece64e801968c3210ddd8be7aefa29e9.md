allocated for each consists of storage space for five distinct values. The variable blank_planet is pictured as it appears after initialization.

![](bbox=[0.39, 0.17, 0.73, 0.34])

A user-defined type like planet_t can be used to declare both simple and array variables and to declare components in other structure types. A structure containing components that are data structures (arrays or structs) is sometimes called a hierarchical structure. The following definition of a structure type includes a component that is an array of planets.

hierarchical structure a structure containing components that are structures

```
typedef struct {
 double diameter;
 planet_t planets[9];
 char galaxy[STRSIZ];
} solar_sys_t;
```

# Structure Type Definition

```
typedef struct {
 type, id_list;
 type, id_list;
 ...
 type, id_list;
} struct_type;
```

```
typedef struct { /* complex number structure */
 double real_pt,
 imag_pt;
} complex_t;
```

(continued)