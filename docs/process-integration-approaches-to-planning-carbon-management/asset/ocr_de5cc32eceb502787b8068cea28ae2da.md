```
$F_{RE,i} \ge 0 \quad \forall j$ (5.6)
$F_{i,j} \ge 0 \quad \forall i \forall j$ (5.7)
```

where variable \( F_{i,j} \) is the allocation of energy from source \( i \) to demand \( j \), variable \( F_{EX_i} \) is the excess energy from source \( i \), parameter \( F_{R_i} \) is the amount of energy available from source \( i \), parameter \( F_{D_j} \) is the energy requirement of demand \( j \), parameter \( C_{RE} \) is the carbon intensity of the renewable energy resource, parameter \( C_{S_i} \) is the carbon intensity of source \( i \), and parameter \( C_{D_j} \) is the carbon intensity limit of demand \( j \).

In this formulation, the energy and carbon load balances for the demands are given by Equations 5.2 and 5.3, respectively. Note that \( C_{RE} \) assumes a value of zero for a carbon-neutral resource. Note also that it can even take a negative value if negative emissions technologies (NETs, e.g., bioenergy with CCS) are used in the system (McLaren, 2012). The energy balance for the sources is given by Equation 5.4. All variables in the system are assumed to be non-negative (Equations 5.5–5.7). This formulation is a linear program (LP), where global solution is guaranteed, if solution exists.

Unlike pinch analysis approaches, the sources and demands may be included in the model in any arbitrary order, without having to consider specific sequences based on carbon intensity. The same LP model also applies to any sustainability index for the energy sources, e.g., land and water footprint.1

# Example 5.1 Superstructural Model for Classical Example (Tan and Foo, 2007)

The classical example (Tan and Foo, 2007) is revisited, with data given in Table 2.2. In this case, three energy sources may be utilized for three energy demands, which is supplemented by carbon-neutral (i.e., \( C_{RE} = 0 \)) and low-carbon fuel renewables (i.e., \( C_{RE} = 16.5 \) t/TJ). The objective is to minimize the renewables.

The problem is solved using MS Excel. The superstructure is set up in the main Excel sheet (Figure 5.2a), while the constraints are set up in Solver (Figure 5.2b). Note that the last two rows of the superstructure contain the total energy and CO2 load allocated from all the sources to fuels respectively.

For the carbon-neutral, the minimum renewable and minimum excess energy are determined as 813,333 and 413,333 TJ, respectively (see Figure 5.3), which are identical with those determined using the algebraic technique in Example 3.2.

Similarly, for the case with low-carbon renewables (\( C_{RE} = 16.5 \)), the minimum renewable and minimum excess energy are determined as 1,042,735 and 642,735 TJ (Figure 5.4, respectively. These are also identical to those reported in Example 3.2.