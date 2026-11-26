# 4.1.3 Goal Statements

Given the temperature of the coil, initial conditions for the temperature of the water and the PCM, and material properties, the goal statements are:

+   - GS1: predict the water temperature over time
+   - GS2: predict the PCM temperature over time
+   - GS3: predict the change in the energy of the water over time
+   - GS4: predict the change in the energy of the PCM over time

# Figure 2.7: Goal statements for SWHS.

general definitions and creates data definitions. The template aids in documenting all the necessary information, since each section has to be considered. This facilitates achieving completeness by essentially providing a checklist. Besides requiring that section headings be filled in, the template also requires that every equation either has a supporting external reference, or a derivation. Furthermore, for the SRS to be complete and consistent every symbol, general definition, data definition, and assumption needs to be used at least once.

The goal statements for SWHS, given in Figure 2.7, specify the target of system. In keeping with the principle of abstraction, the goals are stated such that they describe many potential instances of the final program. As a consequence, the goals will be stable and reusable.

As mentioned in Section 2.1, scientists often need to experiment with their assumptions. For this reason, traceability information needs to be part of the assumptions, as shown in Figure 2.8. As the assumptions inevitably change, the analyst will know which portions of the documentation will potentially also need to change.

The abstract theoretical model for conservation of thermal energy is presented in Figure 2.9. As discussed in Section 2.1, this conservation equation applies for many physical problems. For instance, this same model is used in the thermal analysis of a nuclear reactor fuel pin [103]. This is possible since the equation is written without reference to a specific coordinate system.

T1 (Figure 2.9) can be simplified from an abstract theoretical model to a more problem specific General Definition (GD). Figure 2.10 shows one potential refinement (GD2), which can be derived using Assumptions A3-A6 (Figure 2.8). The specific details of the derivation are given in the full SRS on-line, but not reproduced here for space reasons. This restating of the conservation of energy is still abstract, since it applies for any control volume that satisfies the required assumptions. GD2 can in turn be further refined to specific (concrete) instanced models for predicting the temperature of the water and the PCM over time.