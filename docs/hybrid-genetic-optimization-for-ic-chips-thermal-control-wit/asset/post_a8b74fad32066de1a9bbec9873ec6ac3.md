
## CHAPTER 6 • Numerical and Experimental Investigations of Paraffin Wax-Based Mini-Channels for the Cooling of IC Chips 113

### 6.1 INTRODUCTION 113

### 6.2 EXPERIMENTAL SET-UP 114

### 6.3 RESULTS AND DISCUSSION 114

### 6.3.1 Temperature Variation of IC Chips without PCM-Based Mini-Channels 116

### 6.3.2 Temperature Variation of IC Chips for Case 1 with and without the PCM-Based Mini-Channels 117

### 6.3.3 Temperature Variation of IC Chips for Case 4 with and without the PCM-Based Mini-Channels 120

### 6.3.4 Temperature Variation of IC Chips for Cases with PCM-Based Mini-Channels 122

### 6.3.5 Convective Heat Transfer Coefficient Variation for Cases with PCM-Based Mini-Channels (PMCs) 124

### 6.3.6 Correlation 124

### 6.4 NUMERICAL SIMULATION OF PCM-BASED MINI-CHANNELS UNDER NATURAL CONVECTION 125

### 6.5 CONCLUSIONS 130

## CHAPTER 7 • Conclusions and Scope for Future Work 131

### 7.1 INTRODUCTION 131

### 7.2 MAJOR CONCLUSIONS OF THE PRESENT STUDY 133

### 7.3 SCOPE FOR FUTURE WORK 134

### REFERENCES 137

### APPENDIX A 147

### APPENDIX B 149

### APPENDIX C 151

### APPENDIX D 153

### INDEX 155

![](img/12a934dab12830808d1d8af52616faa3_10_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## About the Authors

Dr. Mathew V. K. holds a Ph.D. degree in Thermal Management Systems from Vellore Institute of Technology, Vellore, India and M. Tech. in Heat Power from the University of Pune, India. He is currently working as Research Coordinator at MIT-ADT University, Pune, India. He is proficient in experimental techniques and currently working in the field of heat transfer enhancement using active and passive cooling. His research interests include active and passive safety, crash energy management, battery thermal management system, computational fluid dynamics, heat transfer, numerical methods, and optimization using different algorithms (genetic algorithm, artificial neural network). Dr. Mathew is a Guest Editor in Frontiers in Mechanical Engineering for a research topic on “Performance Analysis on Heat Transfer Enhancement Techniques”.

Dr. Tapano Kumar Hotta is currently working as Associate Professor in the School of Mechanical Engineering, VIT Vellore, India. He holds a Ph.D. degree in Mechanical Engineering from IIT Madras in the area of electronic cooling. His area of research in a broad sense includes active and passive cooling of electronic devices, heat transfer enhancement, optimization of thermal systems, thermal energy storage, etc. Dr. Hotta has about 13 years of teaching-cum-research experience and has around 40 publications to his credit in journals and conferences of international repute. He has guided more than 30 undergraduates, a dozen postgraduates, and 2 doctorate students for their project work. He has also published 2 patents. Dr. Hotta is a Guest Editor in Frontiers in Mechanical Engineering for a research topic on “Performance Analysis on Heat Transfer Enhancement Techniques”. He is a member of the editorial board and reviewer for various international journals and conferences related to heat transfer. He has several awards to his credit; Silver Medal for being the topper in M-Tech Thermal Engineering, Research Award at VIT Vellore for the significant contribution to research, and Best Scientist Award (2021) in Mechanical Engineering from the IMRF foundation.

## Preface

The continuous miniaturization of the integrated circuit (IC) chips (heat sources) and the increase in the sleekness (design) of the electronic components have led to the monumental rise of the volumetric heat generation in the electronic components. The book focuses on the detailed optimization strategy carried out to enhance the performance (temperature control) of the IC chips oriented at different positions on a switched-mode power supply (SMPS) board and cooled using air under various heat transfer modes. Seven asymmetric prototyping IC chips mounted at different positions on an SMPS board are considered in the present study that is supplied with non-uniform heat fluxes.

The book has seven chapters. A brief description of the contents of each chapter is mentioned next.

### Chapter 1

Chapter 1 gives the introduction to electronic cooling, and the various techniques available for the cooling of the electronic components. The significance of the phase change material in the electronic cooling application along with the role of optimization in the heat transfer systems is also highlighted in this chapter.

### Chapter 2

Chapter 2 discusses the state of the art pertinent to the studies related to the cooling of the IC chips. The chapter identifies the scope for development towards the optimization studies related to the IC chip's cooling.

### Chapter 3

Chapter 3 discusses the design and selection of both the IC chips and the SMPS board. This chapter also presents the details about the different types of equipment and the methodology used for conducting the experiments under the various heat transfer modes using both air and PCM.

### Chapter 4

Chapter 4 proposes a methodology to decide the optimal configuration of seven asymmetric IC chips oriented at different positions on an SMPS board cooled under the mixed convection heat transfer mode using a numerical data-driven combined artificial neural network (ANN) and genetic algorithm (GA) technique.

### Chapter 5

Chapter 5 highlights the experimental and numerical investigations carried out under the forced convection heat transfer mode to study the substrate board orientation effect on the cooling of the IC chips. An experimental data-driven combined ANN-GA-based technique is employed to determine their optimal configuration.

### Chapter 6

Chapter 6 presents the experimental and numerical investigations of the Paraffin wax-based mini-channels placed adjacent to the IC chips. The experiments are carried out by filling paraffin wax inside the mini-channels for four different volumetric heat generation values.

### Chapter 7

Chapter 7 summarizes all the chapters of the book and presents the key conclusions of the present study. The scope for future research is also highlighted in this chapter.

## Acknowledgement

I owe a debt of gratitude for the credible blessings of the almighty Lord Jesus Christ for giving me an opportunity to write the book in domain of Thermal Management.

I dedicate this book to my parents, Shri Vijay Kumar and Smt. Shobha V.K., to make their dream come true and all their hardships to make me capable of conducting the research work. I also thank Dr. Anand Kalkarni for believing in me in writing this book.

The word “thank you” won’t suffice to Dr. Archana Chandak who had made this research work conversion to a book from impossible to possible and dream come true. Her steadfast determination, for believing in me long after I lost belief in myself, and for sharing my wish to reach the goal of completing this task and always motivating me to keep a balance between research work and personal commitments. She has stood by me through all my travails, my absences, and my fits of pique and impatience. She gave me support and help, discussed ideas, and prevented several wrong turns.

I specially thank my son, Christiano, for understanding my workload and supporting me during my entire tenure and for all his sacrifices at such a tender age.

Mathew V. K.

Tapano Kumar Hotta is thankful for the support of his workplace Vellore Institute of Technology, Vellore, for extending help in all the possible ways towards the smooth execution of this book.

Tapano Kumar Hotta

![](img/12a934dab12830808d1d8af52616faa3_16_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Nomenclature

- **A**: IC chip area, m²
- **C**: specific heat, J/kgK
- **D**: ratio of the centroid of the IC chip with maximum temperature to the centroid of the channel or channel combination
- **Dh**: channel hydraulic diameter, m
- **Fo**: Fourier number, \(\alpha t/L_c^2\)
- **g**: acceleration due to gravity, 9.81 m/s²
- **Gr**: Grashof number, \(g\beta(T_{max} - T_c)H^3/\nu^2\)
- **H**: enclosure height, m
- **h**: convective heat transfer coefficient, W/m²K
- **k**: thermal conductivity, W/m K
- **lc**: IC chip length, m
- **l**: working area dimension of the substrate board, m
- **Lc**: characteristic length of the IC chip, 4A/Pc, m
- **m**: mass of the PCM, kg
- **Nu**: Nusselt number, hL/kf
- **P**: pressure, Pa
- **Pc**: perimeter of the IC chip, m
- **Pe**: non-dimensional parameter, Dh/D
- **Q**: heat stored by the PCM, J
- **q**: heat flux, W/m²
- **Re**: Reynolds number, V L/ν
- **Ri**: Richardson number, Gr/Re²
- **T**: temperature, K
- **t**: time, sec
- **t**: thickness of the IC chip, m
- **u, v, w**: velocity component along x-, y-, and z-directions, respectively, m/s
