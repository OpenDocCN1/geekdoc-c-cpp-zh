# Problem Outputs

```
double weight		/* weight of batch of washers */
```

# Program Variables

```
double hole_radius		/* radius of hole */
double edge_radius		/* radius of outer edge */
double rim_area		/* area of rim */
double unit_weight	/* weight of 1 washer */
```

# Relevant Formulas

area of a circle = π × radius²
radius of a circle = diameter / 2
rim area = area of outer circle - area of hole
unit weight = rim area × thickness × density

# DESIGN

We list the algorithm next, followed by the refinement of steps 3 and 4.

# INITIAL ALGORITHM

+   1. Get the washer's inner diameter, outer diameter, and thickness.
+   2. Get the material density and quantity of washers manufactured.
+   3. Compute the rim area.
+   4. Compute the weight of one flat washer.
+   5. Compute the weight of the batch of washers.
+   6. Display the weight of the batch of washers.

# Step 3 Refinement

```
3.1 Compute hole_radius and edge_radius.
3.2 rim_area is PI * edge_radius * edge_radius - PI * hole_radius *
hole_radius
```

# Step 4 Refinement

```
4.1 unit_weight is rim_area * thickness * density
```

# IMPLEMENTATION

To write this program, edit the data requirements to write the variable declarations
and use the initial algorithm with refinements as a starting point for the executable
statements. Figure 3.5 shows the C program.