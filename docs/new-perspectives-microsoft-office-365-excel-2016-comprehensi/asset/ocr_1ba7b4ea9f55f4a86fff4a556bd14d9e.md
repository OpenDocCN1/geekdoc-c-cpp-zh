Irena wants to set the total number of mowers sold to exactly 12,000 so that she can compare the optimal product mix results to the results of the current product mix, which also is based on 12,000 mowers produced and sold. You will add an = constraint to Solver.

# To add the units sold constraint to Solver:

+   1. In the Solver Parameters dialog box, click the **Add** button. The Add Constraint dialog box opens with the insertion point in the Cell Reference box.
+   2. Click cell **C19** in the Product Mix worksheet to enter the absolute cell reference to the Optimal Units Produced and Sold value.
+   3. Click the **arrow** next to the Constraint type box (the center box), and then click **=** in the list to specify an equal to constraint.
+   4. In the Constraint box, type **12000**. This constraint limits cell C19 to be equal to 12,000. See Figure 10-37.

> **TIP** Constraints can be applied only to adjacent ranges. For a nonadjacent range, apply separate constraints to each part of the range.

# Figure 10-37 Add Constraint dialog box

![](bbox=[0.436, 0.392, 0.796, 0.492])

> constrains the total number of mowers produced and sold to exactly 12,000 units

+   5. Click the **OK** button. The Solver Parameters dialog box reappears with the constraint $C$19 = 12000 added to the Subject to the Constraints box.
+   6. Click the **Solve** button. The Solver Results dialog box opens, indicating that the solution that Solver found satisfies the objective and constraints. Solver's solution, shown in the Product Mix worksheet, is that the company should produce only CL190AW lawn mowers. See Figure 10-38.