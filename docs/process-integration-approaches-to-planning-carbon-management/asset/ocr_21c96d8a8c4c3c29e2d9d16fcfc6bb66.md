\(\epsilon_k = \begin{cases} 0 & k = 1 \\ \epsilon_{k-1} + \delta_{k-1} \Delta C_{k-1} & k \ge 2 \end{cases}\)

In Equation 3.9, the constraint indicates that the residual energy entering the first (\(\delta_0\)) and leaving the last levels (\(\delta_{n-1}\)) should take non-negative values.

\(\delta_{k-1} \ge 0 \quad k=1,n\)

To ensure feasible load cascade, the constraint in Equation 3.10 indicates that all residual loads must take non-negative values, except the residual load at level 1 (which has been set to zero following Equation 3.8).

\(\epsilon_l \ge 0 \quad k \ge 2\)

The optimization objective may be set to minimize renewable energy for the system (\(F_{RE}\)), given as in Equation 3.11.

minimize \(F_{RE}\)

Alternatively, the optimization objective may also be set to minimize the overall cost for the entire system involving renewable energy \(r\), given as in Equation 3.12.

minimize \(\Sigma_h F_{RE_h} C_{RE_h}\)

where \(F_{RE_h}\) and \(C_{RE_h}\) are the amount of renewable energy and its unit cost, respectively.

With Equations 3.7-3.12, the ATM will determine the amount of renewable energy needed for the system, along with other variables, i.e., residual energy (\(\delta_k\)) and residual load at all levels (\(\epsilon_l\)). Note that the intensity level (\(C_k\)) as well as energy demands (\(F_{D_j}\)) and sources (\(F_{S_j}\)) are parameters. Hence, the ATM formulation is a linear program (LP), which may be solved to obtain a global solution (if one exists) using a commercial optimization software. The following examples show the implementation of ATM in MS Excel Solver and LINGO.

# Example 3.3 ATM with Spreadsheet for Classical Example

Example 3.2 (Tan and Foo, 2007) is revisited here to demonstrate how the ATM is implemented using MS Excel Solver. A basic structure of ATM is first set up for the example, given as in Table 3.4. Note that the first four columns are essentially the same as those in the algebraic targeting technique (e.g., see Table 3.2). The residual energy (for energy cascade) and