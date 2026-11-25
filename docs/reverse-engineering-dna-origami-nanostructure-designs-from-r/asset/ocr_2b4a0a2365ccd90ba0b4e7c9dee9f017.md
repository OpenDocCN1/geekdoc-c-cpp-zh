# 5. Conclusion

In this study, we proposed a first algorithmic solution to the inverse problem of converting raw staple and scaffold sequence lists back to a guide schematic for an origami nanostructure. We demonstrated good performance of our pipeline on a test set of 36 origamis from the literature.

Reverse engineering is not an exact science and success in rebuilding original source data critically depends on how much information is lost in the conversion process to final artefact. In the case of origami nanostructure design, we were able to partially recover two main stages of information loss to an adequate extent as to rebuild an approximate origami guide schematic in most cases. By integrating further information such as ambiguity of functions, symmetries in the global origami design, and other considerations, human general intelligence is then able to make the final bridge back to an editable source schematic in an origami CAD design tool of choice.

In general, our work hopes to make the exchange of origami nanostructure designs more transparent and reliable, if raw sequence lists continue to be the de facto exchange format. Also, from the creation of contact maps from origami sequences mined from publications, our work can contribute to future data-driven approaches in the nucleic acid nanotechnology field.

# Funding

This work was supported by a Royal Society International Exchanges grant IE\\R1\\180080 to B.S-E and J.U.E, UKRI grant EP/N031962/1 to N.K, Horizon 2020 project “AI-enabled RNA nanotechnology Delivery SysTem for INflammation transfer into cells” under grant agreement 899849 to N.K.A and J.U, and a Royal Academy of Engineering Chair in Emerging Technologies to N.K.

# CRediT authorship contribution statement

Ben Shirt-Ediss: Conceptualization, Software, Validation, Funding acquisition, Writing - original draft, Writing - review & editing. Jordan Connolly: Validation, Juan Elezgaray: Funding acquisition, Writing - review & editing. Emanuela Torelli: Funding acquisition, Writing - review & editing. Silvia Adriana Navarro: Writing - review & editing. Jaume Bacardit: Resources, Writing - review & editing. Natalia Krasnogor: Supervision, Funding acquisition, Writing - review & editing.

# Declaration of Competing Interest

The authors declare that they have no known competing financial interests or personal relationships that could have appeared to influence the work reported in this paper.

# Data availability

Python source code (MIT licence) and documentation is located at https://renovo.readthedocs.io. The code includes a Python JupyterLab notebook for reverse engineering origami schematics from sequence lists. A permanent snapshot of the source code is located at DOI 10.5281/zenodo.8156299.

# Appendix A. Supporting information

Supplementary data associated with this article can be found in the online version at doi:10.1016/j.csbj.2023.07.011.

# References

+   [1] Sey D, Fan C, Gothelf KV, H. J, Lin C, Liu L, Liu N, Nijmehjs MAD, Saezz B, Simmel FC, Yan H, Zhang P. DNA origami. Nat Rev Methods Primr 2021;1:13.
+   [2] Hong F, Zhang F, Liu Y, Yan H. DNA origami: scaffolds for creating higher order structures. Chem Rev 2017;117(12):7253–80.
+   [3] Raveendran M, Lee A, Sharma R, Wahls A, Curtis P. Rational design of DNA nanostructures for single molecule biophysics. Nat Commun 2020;11:4384.
+   [4] Rothemund PWK. Folding DNA to create nanoscale shapes and patterns. Nature 2006;440(7082):297–302.
+   [5] Biacchesi A, Jacquemet S, Sacca B. Self-assembled artificial DNA nanocarriers and their bioligications. Small 2022;2202253.
+   [6] Stulz E, Bayley H. DNA nanopores: a new era in chemical V, Vykruta VS, Hamilton JR, Stahl C, Lopez DM, Sandovalspinosa CR, Deyra AE, Lew J, Poirer MG, Marson A, Castro CE, Doudna JA. CRISPR-Cas9-mediated nuclear transport and repair of DNA in human cells. Nat Nanotechnol 2019;14:656–68.
+   [7] Chandrasekaran AR, Anderson N, Rizer M, Halverson K, Wang Q. Beyond the fold: DNA origami as a modular platform for nanotechnology. Biotechnol Adv 2019;37:107399.
+   [8] Hung AM, Michel CM, Bozano LD, Osterbur LW, Wallraff GM, Chiu JN. Large area spatially ordered arrays of gold nanoparticles directed by lithographically confined DNA origami. Nat Nanotechnol 2010;5(2):121–6.
+   [9] Thubagere AJ, Li J, Johnson RF, Chen Z, Doroudi S, Lee YY, Izatt G, Wittman S, Srinivas N, Woods D, Winfree E, Qian L. A cargo-sorting DNA robot. Science 2017;357:635.
+   [10] 367. http://doi.org/10.1126/science.aam6658.
+   [11] Ke Y, Douglas T, Liu M, Shih W, Wang J. DNA origami: one way to store them all. Molecules 2021;27:63.
+   [12] Poppleton E, Marshall A, Des S, Joseph J, Sulc P. Nanoscale: a repository for DNA nanodevice designs. Nucleic Acids Res 2022;50:26–32.
+   [13] Rothemund SM, Marky LA, Kallenbach NR, Seeman NC. An RNA chimera with SHM-Wi. Rapid prototyping of 3D DNA-origami shapes with CaDNAno. Nucleic Acids Res 2009;37:5001–6.
+   [14] Castro CE, Kilian KA, Cartwright JL, Douglas T, Douglas SM, Gutu KM, Smith DM. The art of designing DNA nanostructures with CAD software. Molecules 2021;22:2687.
+   [15] Keleci T, Barisic I. In silico modelling of DNA nanostructures. Comput Struct Biotechnol J 2023;21:3615–26.
+   [16] Doty D, Lee, Siebert T. Scadnano: A browser-based, scribable tool for designing DNA nanostructures. In: Geary C, Patitz MJ, eds. 26th International Conference on DNA Computing and Molecular Programming (DNA 26). Leibniz International Proceedings in Informatics (LIPIcs), vol. 174. Dagstuhl, Germany: Schloss Dagstuhl-Leibniz-Zentrum für Informatik; 2020. p. 9:1–9:17.
+   [17] Levy N, Schalan N, ElNashar A 3D modeling software for DNA nanostructures. In: 2017 IEEE international conference on bioinformatics and biomedicine (BIBM) and Molecular Programming (DNA 27). Leibniz International Proceedings in Informatics (LIPIcs), Vol. 205. Dagstuhl, Germany: Schloss Dagstuhl - Leibniz-Zentrum fuer Informatik; 2021. p. 1–17.
+   [18] Balabutsa B, Arias DS, Cagan J, Taylor RE. Generating DNA origami nanostructures through shape annealing. Appl Sci 2021;11:21950.
+   [19] Dunn DE, Rademacher F, Ouldridge TE, Kwiatkowska M, Turrall M, Bath J. Automated design of DNA origami structures using multi-objective optimization. Nat Commun 2017;8:1–11.
+   [20] Jia H, Liedl T, Linko V, Pojman G. A label-free light-scattering method to resolve assembly and disassembly of DNA nanostructures. Biophys J 2022;121:4890–9.
+   [21] Rothemund PWK, Papadakis N, Rothemund PWK. Algorithmic self-assembly of DNA rectangles. Eur J Oper Res 1999;119:557–81.
+   [22] Torelli E, Koyfman J, Shirt-Ediss B, Palatinschi V, Voitkovska K, Krasnogor N. ACS Synth Biol 2020;9:1682–92.
+   [23] Torelli E, Koyfman JW, Gu JY, Simmel T, Upliana T, Voitkovska K, Krasnogor N. Nothermal folding of a flat-up into bio-orthogonal RNA origami. ACS Synth Biol 2022;11:1454–66.
+   [24] Parsons MF, Alif M, Li J, Shepherd TR, Ratanaraj S, Zhang P, Pullens KM, Choi W, Rovinski S, Bathe M. DNA-roscaffolded wireframe origami. Nat Commun 2022;13:749.
+   [25] Wang H, Hyeon K, So, Tran H, Cao, Mao C. RNA-DNA hybrid origami: folding of a long RNA single strand into complex nanostructures using short DNA helper strands. Angew Chem Int Ed Engl 2014;53:12028–32.
+   [26] Rothmund PWK. Folding DNA to create nanoscale shapes and patterns. Nature 2006;440:297–302.
+   [27] Woe, Rothemund PWK. Programmable molecular recognition based on the geometry of DNA nanostructures. Nat Chem 2011;3:620–7.
+   [28] Castro CE, Kilkfner F, Kim D-N, Shiao E, Wauer T, Wortmann P, Bathe M, Dietz H. A primer to scaffolded DNA origami. Nat Methods 2011;8:221–9.
+   [29] Benson E, Mohammed A, Gardel DJ, Gothelf KV, Shih WM. DNA origami nanotechnology: from self-assembly to structure, dynamics, and applications. Nat Methods 2015;12:671–81.
+   [30] Pan K, Kim D-N, Zhang F, Aldaye FA, Yin P, Hayes BF, Bathe M. Lattice-free prediction of 3D DNA origami nanostructure design. Nucleic Acids Res 2012;40:12113–25.
+   [31] Malo A, Aldaye FA, Sleiman HF. A multi-reaction model for predicting the folding kinetics of DNA systems. Nucleic Acids Res 2020;48:8515–26.
+   [32] Sanger A, Ouldridge TE, Henrich O, Rovigatti U, Sulc P. A primer on the DNA model of DNA: when to use it, how to simulate it and how to interpret the results. Nat Comput Sci 2021;1:83–95.
+   [33] Poppleton E, Marshall A, Des S, Joseph J, Sulc P. Nanoscale: a repository for DNA nanodevice designs. Nucleic Acids Res 2022;50:26–32.
+   [34] Zhang Y, Seeman NC. Construction of a DNA-truncated DNA double crossover molecule and analysis of large DNA and RNA nanostructures through interactive visualization, editing and molecular simulation. Nucleic Acids Res 2020;48:672.