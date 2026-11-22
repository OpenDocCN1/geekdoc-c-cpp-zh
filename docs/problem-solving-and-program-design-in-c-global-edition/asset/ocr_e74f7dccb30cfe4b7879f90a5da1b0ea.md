INTERPRETATION: The identifier *struct_type* is the name of the structure type being defined. Each *id_list* is a list of one or more component names separated by commas; the data type of each component in *id_list* is specified by *type_. NOTE: *type_* can be any standard or previously specified user-defined data type.

# Manipulating Individual Components of a Structured Data Object

direct component selection operator a period placed between a structure type variable and a component name to create a reference to the component

We can reference a component of a structure by using the **direct component selection operator**, which is a period. The period is preceded by the name of a structure type variable and is followed by the name of a component.

**EXAMPLE 10.2** Figure 10.1 shows as an example the manipulation of the components of the variable *current_planet* listed at the beginning of Example 10.1. The statements in the figure store in the variable the data pictured earlier.

Once data are stored in a record, they can be manipulated in the same way as other data in memory. For example, the statement

# FIGURE 10.1 Assigning Values to Components of Variable current_planet

```
strcpy(current_planet.name, "Jupiter");
current_planet.diameter = 142800;
current_planet.moons = 16;
current_planet.orbit_time = 11.9;
current_planet.rotation_time = 9.925;
```

Variable current_planet, a structure of type planet_t

| .name | J u p i t e r \0 ? ? |
| :--- | :--- |
| .diameter | 142800.0 |
| .moons | 16 |
| .orbit_time | 11.9 |
| .rotation_time | 9.925 |