```
PROBE-DIG(L, R, s, ρ, r, mP, mD, ρD, p1, p2)
Input: L, R: the molecule atoms of the ligand and receptor.
s : The magnification factor of the ligand size
ρ : The surface atom ratio
r : The resolution of these grids
mP : Ligand magnification factor in PROBE phase
mD : Ligand magnification factor in DIG phase
ρD : How much percent of gridbox will use in DIG phase
p1 : The probe number for PROBE phase
p2 : The probe number for DIG phase
Output: pos : The resulting position (conformation) of the ligand
E : The resulting energy of the result
1 Let CP ← The lowest energy of the candidate surface covering box
positions list
2 Prepare for each b ∈ CP by the box sized mP using preparegpf.py and
preparedpf.py, and then start autogrid and autodock; the results are placed
within n .dlg files.
3 Let D be box list with the best ρD percent of the (CP, E) in PROBE phase.
4 Prepare for each b ∈ D by the box sized mD using preparegpf.py and
preparedpf.py, and then start autogrid and autodock
5 Obtain the best position pos with lowest energy E from results placed within k
.dlg files;
return (pos, E)
```

**Fig. 2.** The PROBE-DIG algorithm.

(highest) ρ portion of the neighbor number list G(d*, A). Let the set of surface (inside) atoms be S; it follow that ‘S ← GetSurface(R, ρ)’ [32].

# ## 2.3 PROBE-DIG algorithm

The rationals behind the PROBE-DIG algorithm shown in Figure 2 is to survey the surface of the receptor and evaluate the potentials of these possible candidate locations on the receptor. The first step is to setup the candidate locations on the receptor decided by the COVER-FRAME algorithm; these candidate locations are stored at the CP list.

The second step of PROBE-DIG is to measure these ligand docking positions by probing these positions with smaller sets of frame boxes parameterized by smaller mP. It follows that the step 3 of PROBE-DIG is to set up potentially promising ligand docking sites lies on top fewer portion parameterized by the ρD of CP list.

Finally, step 4 and 5, the algorithm further refines the results by using autogrid and autodock on smaller searching spaces parameterized by smaller mD with probe number set at P2. The DIG phase will prepare .gpf and .dpf for each box b ∈ D by preparegpf.py and preparedpf.py, and then start autogrid and autodock, and return the best (pos, E).