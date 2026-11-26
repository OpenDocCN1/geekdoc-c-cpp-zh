
![](img/4b15c73ed864041fd1601b6ff3807ae0_77_0.png)

Figure 2.6: Solar water heating tank, with heat flux $q_c$ from coil and $q_p$ to the PCM.

provides a conceptual view of the heat flux ($q$) in the tank. The full set of documents, code and test cases, for the SWHS example can be found at: https://github.com/smiths/swhs.git.

## 2.3.1 Software Requirements Specification (SRS)

Figure 2.2 shows the table of contents for the SRS for SWHS. Although the SRS document is long (25 pages), this is in keeping with the knowledge capture goal. Someone like a new undergraduate or graduate student with a physics and mathematics background (as given in SRS Section 3.1, User Characteristics) will have all that they need to understand the software. The documentation is not written only for experts on heat transfer, but also for people that are trying to become experts. The documentation alone will not make someone an expert, but the intention is that it will provide enough detail, and enough pointers to additional information, that it can serve as a valuable learning, and later a reference, resource.

The table of contents shows how the problem is systematically decomposed into more concrete models. Specifically, the presentation starts with the high level problem goals (Figure 2.7), then the SRS provides the appropriate theoretical models to achieve the goals. The theoretical models are then refined into what are termed instance models, which provide the equations needed to solve the original problem. During this refinement from goals to theory to mathematical models, the scientist applies different assumptions, builds

## 2.1.3 Goal Statements

Given the temperature of the coil, initial conditions for the temperature of the water and the PCM, and material properties, the goal statements are:

- GS1: predict the water temperature over time
- GS2: predict the PCM temperature over time
- GS3: predict the change in the energy of the water over time
- GS4: predict the change in the energy of the PCM over time

Figure 2.7: Goal statements for SWHS.

general definitions and creates data definitions. The template aids in documenting all the necessary information, since each section has to be considered. This facilitates achieving completeness by essentially providing a checklist. Besides requiring that section headings be filled in, the template also requires that every equation either has a supporting external reference, or a derivation. Furthermore, for the SRS to be complete and consistent every symbol, general definition, data definition, and assumption needs to be used at least once.

The goal statements for SWHS, given in Figure 2.7, specify the target of system. In keeping with the principle of abstraction, the goals are stated such that they describe many potential instances of the final program. As a consequence, the goals will be stable and reusable.

As mentioned in Section 2.1, scientists often need to experiment with their assumptions. For this reason, traceability information needs to be part of the assumptions, as shown in Figure 2.8. As the assumptions inevitably change, the analyst will know which portions of the documentation will potentially also need to change.

The abstract theoretical model for conservation of thermal energy is presented in Figure 2.9. As discussed in Section 2.1, this conservation equation applies for many physical problems. For instance, this same model is used in the thermal analysis of a nuclear reactor fuel pin [103]. This is possible since the equation is written without reference to a specific coordinate system.

T1 (Figure 2.9) can be simplified from an abstract theoretical model to a more problem specific General Definition (GD). Figure 2.10 shows one potential refinement (GD2), which can be derived using Assumptions A3-A6 (Figure 2.8). The specific details of the derivation are given in the full SRS on-line, but not reproduced here for space reasons. This restating of the conservation of energy is still abstract, since it applies for any control volume that satisfies the required assumptions. GD2 can in turn be further refined to specific (concrete) instanced models for predicting the temperature of the water and the PCM over time.

## 2.2.1 Assumptions

This section simplifies the original problem and helps in developing the theoretical model by filling in the missing information for the physical system. The numbers given in the square brackets refer to the theoretical model [T], general definition [GD], data definition [DD], instance model [IM], or likely change [LC], in which the respective assumption is used.

- A1: The only form of energy that is relevant for this problem is thermal energy. All other forms of energy, such as mechanical energy, are assumed to be negligible [T1].
- A2: All heat transfer coefficients are constant over time [GD1].
- A3: The water in the tank is fully mixed, so the temperature is the same throughout the entire tank [GD2, DD2].
- A4: The PCM has the same temperature throughout [GD2, DD2, LC1].
- A5: Density of the water and PCM have no spatial variation; that is, they are each constant over their entire volume [GD2].
- A6: Specific heat capacity of the water and PCM have no spatial variation; that is, they are each constant over their entire volume [GD2].

Figure 2.8: Sample assumptions for SWHS.

IM1 and IM2 provide the system of ODEs that needs to be solved to determine $T_w$ and $T_P$. If a reader would prefer a bottom up approach, as opposed to the default top down organization of the original SRS, they can start reading with the instance models and trace back to find any additional information that they require. IM2 is shown in Figure 2.11. Hyperlinks are included in the original documentation for easy navigation to the associated data definitions, assumptions and instance models.

To achieve a separation of concerns between the requirements and the design, the SRS is abstract, as discussed in Section 2.2. The governing ODEs are given, but not a solution algorithm. The focus is on “what” the software does, not “how” to do it. The numerical methods are left to the design document. This approach facilitates change, since a new numerical algorithm requires no changes to the SRS.

If an expert reviewer is asked to “sign off” on the documentation, he or she should find an explanation/justification for every symbol/equation/definition. This is why IM2 not only shows the equation for energy balance to find $T_P$, but also the derivation of the equation. (The derivation is not reproduced here for space reasons, but it can be found at https://github.com/smiths/swhs.git.)

Table 2.3 shows an excerpt for the table summarizing the input variables for SWHS. With the goal of knowledge capture in mind, this table includes constraints on the input values, along with data on typical values. When new users are learning software, they often do not have a feel for the range and magnitude of the inputs. This table is intended to help them. It also provides a starting point for later testing of the software. The uncertainty information

| Number | T1 |
| :--- | :--- |
| Label | Conservation of thermal energy |
| Equation | -∇ · q + g = ρC ∂T/∂t |
| Description | The above equation gives the conservation of energy for time varying heat transfer in a material of specific heat capacity C and density ρ, where q is the thermal flux vector, g is the volumetric heat generation, T is the temperature, t is time, and ∇ is the gradient operator. For this equation to apply, other forms of energy, such as mechanical energy, are assumed to be negligible in the system (A1). |
| Source | http://www.efunda.com/formulas/heat_transfer/conduction/overview_cond.cfm |
| Ref. By | GD2 |

Figure 2.9: Sample theoretical model.

is included to capture expert knowledge and to facilitate later uncertainty quantification analysis.

| Var | Physical Constraints | Software Constraints | Typical Value | Uncertainty |
| :--- | :--- | :--- | :--- | :--- |
| L | L > 0 | L_min ≤ L ≤ L_max | 1.5 m | 10% |
| D | D > 0 | D_min ≤ D ≤ D_max | 0.412 m | 10% |
| Vp | Vp > 0 (*) | Vp ≥ min(V_sink(D, L)) | 0.05 m³ | 10% |
| | Vp < V_sink(D, L) | | | |
| Ap | Ap > 0 (*) | Vp ≤ Ap ≤ 2/π Vp (#) | 1.2 m² | 10% |
| ρp | ρp > 0 | ρp^min < ρp < ρp^max | 1007 kg/m³ | 10% |
| T_mult | 0 < T_mult < Tc | | 44.2 °C | 10% |

## 2.3.2 Design Specification

The modular decomposition for SWHS is recorded in a Module Guide (MG), as discussed in Section 2.25. The table of contents of the MG for SWHS is similar to that shown in Figure 2.4, but with a few different modules. The specific modules for SWHS are shown in Figure 2.12, which summarizes the uses relation between the modules, where module A uses module B if a correct execution of B may be necessary to A to complete the task described in its specification. The relation is hierarchical, which means that subsets of the design can be independently implemented and tested. Some specific points about the MG are as follows:
